# synapse Wiki

Welcome to the **synapse** technical documentation wiki.

synapse is a decentralized peer-to-peer tunneling platform that exposes local
services to remote peers over WebRTC data channels — no central server, no
port forwarding, no configuration files. It ships with a high-end terminal UI
built with [Ratatui](https://ratatui.rs).

## Pages

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | High-level system design, module map, and async channel topology |
| [WebRTC Engine](WebRTC-Engine) | PeerConnection lifecycle, ICE agent, DataChannels, SDP exchange |
| [Tunnel Data Flow](Tunnel-Data-Flow) | How TCP traffic is bridged over WebRTC data channels |
| [Signaling Protocol](Signaling-Protocol) | REST-based signaling: SDP offer/answer + trickle ICE |
| [TUI Layout](TUI-Layout) | Responsive grid, panels, modals, keybindings, theme |
| [Metrics & Telemetry](Metrics-and-Telemetry) | Snapshot pipeline, throughput calculation, sparklines |
| [Self-Update](Self-Update) | In-place binary replacement from GitHub Releases |
| [Build & Release Pipeline](Build-and-Release-Pipeline) | CI, cross-compilation, release packaging, verification |
| [CLI Reference](CLI-Reference) | All flags, env vars, and subcommands |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |

## Quick links

- **Repository**: https://github.com/Kodjaoglanian/synapse
- **Releases**: https://github.com/Kodjaoglanian/synapse/releases
- **Changelog**: [CHANGELOG.md](https://github.com/Kodjaoglanian/synapse/blob/main/CHANGELOG.md)
- **Latest version**: v0.2.6

## Tech stack

| Layer | Technology |
|-------|-----------|
| WebRTC | [webrtc-rs](https://github.com/webrtc-rs/webrtc) 0.11 (pure Rust) |
| Async runtime | [Tokio](https://tokio.rs) |
| TUI | [Ratatui](https://ratatui.rs) 0.26 + [Crossterm](https://github.com/crossterm-rs/crossterm) 0.27 |
| CLI | [Clap](https://docs.rs/clap) 4 |
| HTTP client | [Reqwest](https://docs.rs/reqwest) (rustls, no OpenSSL) |
| Checksums | [sha2](https://docs.rs/sha2) 0.10 |
