# Metrics & Telemetry

The metrics subsystem (`src/network/metrics.rs`) aggregates per-peer statistics
and publishes immutable snapshots to the UI at a fixed cadence.

## Collector

`spawn_collector(mesh: SharedMesh) -> MetricsHandle` spawns a background task
that:

1. Receives `MetricsCmd` messages from the engine and proxy via an unbounded
   `mpsc` channel.
2. On a 100 ms ticker, snapshots the mesh state, merges accumulated stats,
   computes throughput, and publishes a `MetricsSnapshot` via a `watch` channel.

```
Engine/Proxy ──MetricsCmd (mpsc)──► Collector ──MetricsSnapshot (watch @100ms)──► UI
                                      │
                                      ▼
                                  SharedMesh (read-only snapshot)
```

## Commands

```rust
enum MetricsCmd {
    ForcePublish,
    Bytes { peer: PeerId, sent: u64, recv: u64 },
    Rtt { peer: PeerId, rtt_ms: u32 },
    Packets { peer: PeerId, sent: u64, recv: u64, lost: u64 },
    Link { peer: PeerId, relayed: bool },
}
```

| Command | Source | Purpose |
|---------|--------|---------|
| `Bytes` | Proxy pump tasks | Record bytes transferred per peer |
| `Rtt` | Engine ping loop | Update RTT after pong received |
| `Packets` | Proxy + engine | Packet counters (sent/recv/lost) |
| `Link` | Engine ICE handler | Mark peer as relayed or direct |
| `ForcePublish` | (reserved) | Republish snapshot immediately |

## Snapshot

```rust
struct MetricsSnapshot {
    timestamp: Instant,
    peers: HashMap<PeerId, PeerState>,
    tunnels: HashMap<u32, Tunnel>,
    streams: HashMap<u64, StreamInfo>,
    total_up: u64,
    total_down: u64,
    up_rate_bps: u64,
    down_rate_bps: u64,
    avg_rtt_ms: u32,
    total_packets: u64,
    total_lost: u64,
    up_history: Vec<u64>,   // 60 samples (1/sec)
    down_history: Vec<u64>,
}
```

The snapshot is **immutable** and **cloned** into the `watch` channel. The UI
reads it via `borrow_and_update()` — no locking, no contention.

## Throughput calculation

Throughput uses a **2-second rate window** (not instantaneous):

```rust
const RATE_INTERVAL: Duration = Duration::from_secs(2);

if now.duration_since(last_rate_tick) >= RATE_INTERVAL {
    let elapsed = now.duration_since(last_rate_tick).as_secs_f64();
    up_rate   = ((total_sent - rate_base_sent) as f64 / elapsed) as u64;
    down_rate = ((total_recv - rate_base_recv) as f64 / elapsed) as u64;
    rate_base_sent = total_sent;
    rate_base_recv = total_recv;
    last_rate_tick = now;
}
```

This smooths out bursty traffic so the sparklines don't flicker between zero
and peak.

## Sparkline history

Every 1 second, the current `up_rate` and `down_rate` are pushed into
`up_history` / `down_history` vectors, capped at 60 samples (the
`SPARK_WINDOW_SECS` constant). The oldest sample is removed when the window
exceeds 60. The UI renders these as bar sparklines using `█`, `▀`, `▄`, and
space characters.

## Link classification

`LinkKind::classify(rtt_ms, relayed)` is computed on every snapshot for each
peer:

```rust
if relayed { LinkKind::Relay }
else if rtt_ms < 40 { LinkKind::DirectFast }
else if rtt_ms < 120 { LinkKind::DirectModerate }
else { LinkKind::DirectSlow }
```

This drives the edge color in the graph and the link label in the peer detail
modal.

## Formatters

Two helper functions format values for display:

```rust
fmt_bytes(b: u64) -> String  // "1.50 KB", "2.30 MB", "4.70 GB"
fmt_rate(bps: u64) -> String // "1.50 KB/s", "2.30 MB/s"
```

Both use binary units (1024-based).

## UI consumption

The UI never locks the mesh. On every tick (16 ms) and every network event:

```rust
pub fn refresh_snapshot(&mut self) {
    self.snapshot = self.network.metrics.snapshot_rx.borrow_and_update().clone();
}
```

`borrow_and_update()` marks the current value as seen (so `has_changed()`
works correctly) and returns a reference to the latest snapshot. The snapshot
is cloned into `App.snapshot` and used by all UI panels for rendering.

## Regression test

A test validates that the collector correctly aggregates bytes, packets, RTT,
and link classification:

```rust
#[tokio::test]
async fn publishes_per_peer_traffic_and_rtt() {
    // Insert a peer + tunnel + stream into the mesh.
    // Send Bytes, Packets, Rtt commands.
    // Wait for a snapshot with total_up == 128 && avg_rtt_ms == 12.
    // Assert peer.bytes_sent, peer.bytes_recv, peer.rtt_ms, peer.link.
    // Assert snapshot.total_down, total_packets, tunnels, streams.
}
```
