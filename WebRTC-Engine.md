# WebRTC Engine

The WebRTC engine (`src/network/engine.rs`) is the heart of synapse. It manages
peer connection lifecycles, ICE negotiation, data channels, and the command
loop that drives everything.

## Engine command loop

The engine runs a single `tokio::spawn` task that owns an
`mpsc::UnboundedReceiver<EngineCmd>`. Every command is matched and dispatched:

```
EngineCmd::Dial { label, token }          → handle_dial()
EngineCmd::DialSignaling { label, room }  → signaling_dial()  (spawned task)
EngineCmd::AnswerSignaling { label, room }→ signaling_answer()(spawned task)
EngineCmd::RemoteSdp { peer, sdp }        → handle_remote_sdp()
EngineCmd::RemoteIce { peer, candidate }  → handle_remote_ice()
EngineCmd::OpenTunnel(Tunnel)             → handle_open_tunnel()
EngineCmd::CloseTunnel(id)                → handle_close_tunnel()
EngineCmd::ClosePeer(id)                  → handle_close_peer()
EngineCmd::QuickConnect { label, sdp, is_offer } → handle_quick_connect()
EngineCmd::Shutdown                       → break
```

Signaling-driven dials/answers spawn **separate tasks** so the command loop
isn't blocked during HTTP polling.

## PeerConnection creation

`create_pc_with_ice_hook()` builds an `RTCPeerConnection` with:

1. **RTCConfiguration** — ICE servers from `--stun` / `--turn` flags.
2. **ICE connection state handler** — maps ICE states to `PeerStatus` and
   classifies the link (`DirectFast` / `DirectModerate` / `DirectSlow` /
   `Relay`) based on RTT and whether the selected candidate pair is relayed.
3. **Peer connection state handler** — only updates for terminal states
   (Connected, Failed, Closed, Disconnected) to avoid downgrading from
   Connected back to Connecting on transient PC state changes.
4. **Local ICE candidate handler** — emits a `NetEvent::Log` and optionally
   invokes an `IceHook` (used by the signaling flow to publish candidates to
   the HTTP server).
5. **Incoming data channel handler** (`on_data_channel`) — fires on the
   responder side when the dialer opens a channel.

## Per-peer context

Each peer gets a `PeerCtx`:

```rust
struct PeerCtx {
    id: PeerId,
    label: String,
    pc: Arc<RTCPeerConnection>,
    ctrl: Option<Arc<RTCDataChannel>>,       // "synapse-ctrl"
    tunnels: HashMap<u32, Arc<RTCDataChannel>>, // "synapse-tun-<id>"
    last_ping: Option<Instant>,
}
```

All peer contexts live in `Arc<Mutex<HashMap<PeerId, PeerCtx>>>` shared by the
engine and proxy.

## Data channels

Two types of data channels are created per peer:

### Control channel (`synapse-ctrl`)

- Created by the **dialer** side.
- Carries `ping:<timestamp>` / `pong:<timestamp>` for RTT measurement.
- Carries `hello:<label>` for identity exchange (sent every 5th ping tick,
  ~every 10 s, because `on_open` is unreliable in webrtc-rs 0.11).
- Stored in `PeerCtx.ctrl` on both sides (dialer creates it, responder
  receives it via `on_data_channel`).

### Tunnel channels (`synapse-tun-<id>`)

- Created **per accepted TCP connection** (v0.2.6+), not per tunnel.
- The `RTCDataChannelInit.protocol` field carries the destination metadata as
  JSON: `["127.0.0.1", 9090]`.
- The responder side parses the protocol field, dials the remote TCP endpoint,
  and bridges bytes bidirectionally.
- See [Tunnel Data Flow](Tunnel-Data-Flow) for details.

## ICE candidate handling

### Local candidates

When `on_ice_candidate` fires:

1. The candidate is logged at `Handshake` level.
2. If an `IceHook` is installed (signaling flow), the hook serializes the
   candidate and POSTs it to the signaling server.

### Remote candidates

`EngineCmd::RemoteIce { peer, candidate }` feeds a candidate into the peer
connection via `pc.add_ice_candidate(candidate).await`.

## Link quality classification

`LinkKind::classify(rtt_ms, relayed)`:

| Condition | LinkKind | Graph edge color |
|-----------|----------|-----------------|
| Relayed (TURN) | `Relay` | Magenta/purple |
| RTT < 40 ms | `DirectFast` | Green |
| RTT < 120 ms | `DirectModerate` | Yellow |
| RTT ≥ 120 ms | `DirectSlow` | Yellow |

Relay detection is best-effort: `stats_relayed()` inspects the selected
candidate pair stats to see if the local candidate type is `relay`.

## NAT discovery

On engine startup, `spawn_nat_discovery()` performs a STUN Binding Request
(RFC 5389) over UDP to the first STUN server, parses the XOR-MAPPED-ADDRESS
attribute, and publishes the public IP via a `watch::Sender<Option<String>>`.
If STUN fails, it falls back to HTTP IP lookup APIs. The NAT type is
classified (Full Cone, Restricted, Port-Restricted, Symmetric) and published
via a separate `watch::Sender<String>`.

## webrtc-rs 0.11 quirks

- `RTCDataChannel::send()` takes `&bytes::Bytes` (not `&[u8]`).
- `RTCDataChannelState` is private — the ready state is compared via
  `format!("{:?}", dc.ready_state()) == "Open"` in `is_dc_open()` /
  `wait_data_channel_open()`.
- `on_open` does not fire reliably, so the `hello:<label>` exchange is done
  in the ping loop instead of relying on `on_open`.
