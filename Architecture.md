# Architecture

## Overview

synapse is built as a **decoupled two-layer** system: a network layer that
manages WebRTC peer connections, tunnels, and telemetry, and a presentation
layer that renders the terminal UI. The two layers communicate exclusively
through `tokio::sync` channels — no `ratatui` types leak into the network
module, and no network types are mutated directly by the UI.

```
┌─────────────────────────────────────────────────────────┐
│                      main.rs                            │
│   CLI parse (clap) → spawn network → run event loop     │
└──────────────┬──────────────────────┬───────────────────┘
               │                      │
       ┌───────▼────────┐    ┌───────▼────────┐
       │  Network Layer │    │  UI Layer      │
       │  (no ratatui)  │    │  (ratatui)     │
       └───────┬────────┘    └───────┬────────┘
               │                      │
               └────── channels ──────┘
                  mpsc · watch · broadcast
```

## Module map

```
src/
├── main.rs              CLI entrypoint (clap), terminal setup, panic hook
├── app.rs               Global state, focus, modal forms, input → actions
├── events.rs            Unified event loop (crossterm + tick + network)
├── i18n.rs              English / Português strings
├── update.rs            Self-update (GitHub Releases, SHA-256 verify)
├── network/
│   ├── mod.rs           Shared state (SharedMesh), NetEvent bus, NetworkConfig
│   ├── engine.rs        WebRTC peer connection, ICE, DataChannel, signaling
│   ├── proxy.rs         TCP bidirectional proxy (TcpListener ↔ DataChannel)
│   ├── metrics.rs       Telemetry aggregator (watch-channel snapshots @ 100ms)
│   └── signaling.rs     HTTP signaling client (SDP + trickle ICE exchange)
└── ui/
    ├── mod.rs           Master layout, modal overlays, text field rendering
    ├── theme.rs         Tokyo Night palette, Unicode glyphs, reusable styles
    ├── header.rs        ASCII art banner + live global stats
    ├── graph.rs         Canvas mesh graph with animated traffic pulses
    ├── tunnels.rs       Tunnels & streams inspector table
    └── sparklines.rs    Throughput sparklines + color-coded event log
```

## Async channel topology

Three Tokio synchronization primitives connect the layers:

| Channel | Type | Purpose |
|---------|------|---------|
| **Commands** | `mpsc::UnboundedSender<EngineCmd>` | UI → engine (dial, close peer, open tunnel, etc.) |
| **Snapshots** | `watch::Receiver<MetricsSnapshot>` | Metrics collector → UI (immutable mesh snapshot every 100 ms) |
| **Events** | `broadcast::Sender<NetEvent>` | Engine → UI + headless logger (peer added, stream opened, log lines, …) |

```
┌─────────┐   EngineCmd (mpsc)    ┌─────────┐
│   App   │ ────────────────────► │ Engine  │
│ (UI)    │                       │ (WebRTC)│
│         │   NetEvent (broadcast)│         │
│         │ ◄──────────────────── │         │
│         │                       │         │
│         │   MetricsSnapshot      │ Metrics │
│         │   (watch @ 100ms)      │Collector│
│         │ ◄──────────────────── │         │
└─────────┘                       └─────────┘
```

### Why unbounded mpsc for commands?

The UI must never block on sending a command. If the engine is busy handling
ICE, a bounded channel would back-pressure the render loop. Unbounded mpsc
trades memory for responsiveness — appropriate for a low-volume command stream.

### Why watch for snapshots?

`watch` always holds the **latest** value. The UI calls
`borrow_and_update()` on every tick (16 ms) and gets the most recent snapshot
without buffering stale ones. If the UI skips a few ticks, it automatically
catches up.

### Why broadcast for events?

Multiple consumers may want events: the TUI, the headless logger, and
potential future subscribers. `broadcast(256)` gives each receiver an
independent queue. `Lagged` errors (slow consumer) are handled gracefully by
skipping.

## Shared mesh state

`SharedMesh = Arc<Mutex<MeshState>>` is the only mutable state shared between
the engine and the metrics collector. It holds:

```rust
pub struct MeshState {
    pub peers: HashMap<PeerId, PeerState>,
    pub tunnels: HashMap<u32, Tunnel>,
    pub streams: HashMap<u64, StreamInfo>,
}
```

The engine writes to it (add/remove peers, tunnels, streams); the metrics
collector reads from it on every snapshot tick. The UI **never** locks the
mesh directly — it only reads the immutable `MetricsSnapshot` from the watch
channel.

## Startup sequence

1. `main()` parses CLI flags with Clap.
2. `i18n::init(lang)` loads the selected language.
3. If `synapse update` subcommand → `update::run()` and exit.
4. Build `NetworkConfig` from flags + env vars.
5. `tokio::runtime::Builder::new_multi_thread().enable_all().build()`.
6. `network::spawn(config)` → creates mesh, metrics collector, engine, NAT
   discovery task. Returns a `Network` handle.
7. Fire `EngineCmd::DialSignaling` / `AnswerSignaling` for each `--dial-room` /
   `--answer-room`.
8. If `--headless` or no TTY → `run_headless()` (print events to stdout).
   Otherwise → `run_tui()` (setup terminal, install panic hook, run event loop).

## Shutdown

- `q` / `Ctrl-C` → `AppAction::Quit` → event loop breaks.
- `EngineCmd::Shutdown` is sent → command loop breaks → all peer connections
  closed → `"engine stopped"` logged.
- `restore_terminal()` is always called (raw mode off, alternate screen left,
  cursor shown), even on panic (via the panic hook).
