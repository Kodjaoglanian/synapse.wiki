# Tunnel Data Flow

This page describes how TCP traffic is bridged over WebRTC data channels from
a local port to a remote peer's endpoint.

## Configuration

A tunnel is configured with:

```
--tunnel PORT:PEER:HOST:PORT:LABEL
```

| Field | Meaning |
|-------|---------|
| `PORT` | Local TCP port to listen on |
| `PEER` | Label of the remote peer (resolved lazily) |
| `HOST` | Remote host to connect to **on the peer's side** |
| `PORT` | Remote port to connect to **on the peer's side** |
| `LABEL` | Human-readable tunnel name shown in the TUI |

Example: `--tunnel 3000:bob:127.0.0.1:9090:web` means "listen on
`127.0.0.1:3000` locally, and when a connection arrives, send its traffic to
`bob`, who connects to `127.0.0.1:9090` on his machine."

## Lifecycle

### 1. Tunnel registration

When `EngineCmd::OpenTunnel(Tunnel)` is received:

- The tunnel is stored in `MeshState.tunnels` with `peer: 0` (unresolved).
- `peer_label` is preserved so the peer can be resolved by name later.
- `NetEvent::TunnelAdded` is emitted.
- `proxy::spawn_listener()` is called, which binds the `TcpListener`
  immediately and starts accepting connections.

### 2. Peer resolution (lazy)

The peer is resolved **by label** when the first TCP connection arrives:

```rust
let peer_id = mesh.peers.iter()
    .find(|(_, p)| p.label == tunnel.peer_label)
    .map(|(k, _)| *k)
    .ok_or("peer not connected yet")?;
```

If the peer isn't connected yet, the TCP connection is closed with a warning.
The listener stays alive and will retry on the next connection.

### 3. Per-connection data channel (v0.2.6+)

For each accepted TCP connection, a **new** data channel is created:

```rust
let label = format!("synapse-tun-{}", tunnel.id);
let protocol = encode_tunnel_endpoint(&tunnel.remote_host, &tunnel.remote_port)?;
// protocol = JSON: ["127.0.0.1", 9090]

let init = RTCDataChannelInit {
    protocol: Some(protocol),
    ..Default::default()
};
let dc = ctx.pc.create_data_channel(&label, Some(init)).await?;
```

This is a critical design decision: **each TCP connection gets its own data
channel** carrying its destination metadata, instead of reusing a stale
per-tunnel channel. This was the root cause of the v0.2.5 tunnel bug.

### 4. Waiting for the data channel to open

Before pumping bytes, the local side waits up to 10 seconds for the data
channel to reach the `Open` state:

```rust
async fn wait_data_channel_open(dc: &RTCDataChannel) -> Result<()> {
    tokio::time::timeout(Duration::from_secs(10), async {
        loop {
            if format!("{:?}", dc.ready_state()) == "Open" {
                break;
            }
            tokio::time::sleep(Duration::from_millis(25)).await;
        }
    }).await.context("data channel open timeout")?;
    Ok(())
}
```

### 5. Remote side: connecting to the target

When the responder receives an incoming data channel (`on_data_channel`):

1. The label is checked — if it starts with `synapse-tun-`, it's a tunnel
   channel.
2. The `protocol` field is decoded: `decode_tunnel_endpoint(protocol)` →
   `(host, port)`.
3. `proxy::spawn_remote_endpoint()` is called, which:
   - Connects a `TcpStream` to `(host, port)`.
   - Waits for the data channel to open.
   - Spawns two tasks: `dc → tcp` (download) and `tcp → dc` (upload).
   - Uses `tokio::select!` to abort the other task when either direction ends.
   - Closes the data channel and removes the stream from the mesh.

### 6. Bidirectional byte pump

Both sides run two concurrent tasks:

```
Local side (dialer):                    Remote side (responder):
┌──────────┐    tcp → dc    ┌────────┐  ┌────────┐    dc → tcp    ┌──────────┐
│ TcpStream│ ──────────────► │   DC   │ ──────────────► │ TcpStream│
│ (local)  │                 │ (WebRTC)│ │ (remote)  │
│          │ ◄────────────── │        │ ◄────────────── │          │
└──────────┘    dc → tcp    └────────┘  └────────┘    tcp → dc    └──────────┘
```

Each direction:

- Reads 16 KB chunks from the source.
- Writes them to the destination.
- Updates `StreamInfo.bytes_sent` / `bytes_recv` in the mesh.
- Sends `MetricsCmd::Bytes` and `MetricsCmd::Packets` to the metrics collector.
- Emits `NetEvent::StreamUpdated` so the TUI reflects progress in real time.

### 7. Stream close

When either direction ends (EOF or error):

- The other task is aborted.
- `dc.close()` is called.
- The stream is removed from `MeshState.streams`.
- `NetEvent::StreamClosed(id)` is emitted.

## DataChannelReader adapter

The `DataChannelReader` wraps an `RTCDataChannel` into an `AsyncRead` stream
using an internal `mpsc::channel(64)`:

```rust
struct DataChannelReader {
    dc: Arc<RTCDataChannel>,
    rx: mpsc::Receiver<Vec<u8>>,
}
```

On construction, `on_message` is registered to push incoming bytes into the
channel, and `on_close` pushes an empty vector (signals EOF). `poll_read`
delegates to `rx.poll_recv()`.

## DataChannelWriter adapter

The `DataChannelWriter` is a minimal `AsyncWrite` implementation. Since
`RTCDataChannel::send` is async-only and `poll_write` is synchronous, the
actual byte sending is done in the dedicated pump tasks (which call
`dc.send(&Bytes::copy_from_slice(&buf)).await` directly). The writer exists
primarily for `flush` / `shutdown` semantics.

## Endpoint metadata encoding

The destination `(host, port)` is encoded as a JSON tuple in the data channel's
`protocol` field:

```rust
fn encode_tunnel_endpoint(host: &str, port: u16) -> Result<String> {
    Ok(serde_json::to_string(&(host, port))?)
}
```

This is decoded on the remote side:

```rust
fn decode_tunnel_endpoint(protocol: &str) -> Result<(String, u16)> {
    Ok(serde_json::from_str(protocol)?)
}
```

A round-trip test validates this encoding:

```rust
#[test]
fn tunnel_endpoint_protocol_round_trips() {
    let encoded = encode_tunnel_endpoint("::1", 19090).unwrap();
    assert_eq!(decode_tunnel_endpoint(&encoded).unwrap(), ("::1".to_string(), 19090));
}
```
