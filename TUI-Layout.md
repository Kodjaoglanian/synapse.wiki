# TUI Layout

## Responsive grid

The TUI adapts to terminal height with three modes:

| Height | Mode | Header | Bottom | Middle |
|--------|------|--------|--------|--------|
| ≥ 40 rows | Full | 10 rows (ASCII banner + stats) | 10 rows (sparklines + log) | Min 8 rows |
| 24–39 rows | Compact | 5 rows (stats only) | 7 rows (log only) | Min 8 rows |
| < 24 rows | Ultra compact | 4 rows (2-line header) | 4 rows (2-line log) | Min 8 rows |

```
┌──────────────────────── Header ────────────────────────┐
│  ASCII banner + global stats (IP/NAT/throughput/RTT)   │
├──────────────────────────┬─────────────────────────────┤
│   Graph (mesh canvas)    │   Tunnels & streams table   │
│   interactive nodes      │   inspector                 │
├──────────────────────────┴─────────────────────────────┤
│   Sparklines (up/down) + Event log                     │
└────────────────────────────────────────────────────────┘
```

The middle panel is always split 55% / 45% horizontally (graph / tunnels).

## Panels

### Header (`ui/header.rs`)

- ASCII art banner (full mode only).
- Global stats: public IP, NAT type, mode, throughput (up/down), average RTT,
  peer count (PEERS includes local + remote), packet count, loss %, total bytes.
- Shows `synapse · local: [local_label]` to identify the local identity.

### Graph (`ui/graph.rs`)

- Canvas-based mesh topology with animated traffic pulses.
- Local node rendered as `◉` with a pulsing halo.
- Remote peers rendered as `●` with status-colored halos.
- Edges colored by link quality:
  - Green = `DirectFast` (RTT < 40 ms)
  - Yellow = `DirectModerate` / `DirectSlow`
  - Magenta = `Relay` (TURN)
- Peer list below the canvas with status icons and labels.
- If the panel is too small for canvas + list, the canvas is skipped and only
  the peer list is shown (peers are always visible).

### Tunnels (`ui/tunnels.rs`)

- Table of active tunnels: label, local address, peer, remote endpoint, status.
- Sub-table of active streams per tunnel: stream ID, status, bytes sent/recv,
  duration.

### Sparklines (`ui/sparklines.rs`)

- Throughput sparklines (60-second window) for upload and download.
- Color-coded event log with rolling buffer (512 entries max).
- Log levels: Info (teal), Warn (yellow), Error (red), PacketDrop (orange),
  Handshake (green).

## Modals

All modals are centered popups with rounded borders.

| Modal | Trigger | Description |
|-------|---------|-------------|
| Help | `?` | Keybindings reference |
| Peer Detail | `Enter` (on selected peer) | Inspector: label, ID, status, link, RTT, public IP, NAT, bytes |
| Quick-Connect | `n` | Form: peer label, SDP type (offer/answer), SDP paste |
| Signaling Room | `s` | Form: local name, room name, role (dial/answer) |

Modal forms support:
- `Tab` / `Shift-Tab` to move between fields.
- `Enter` to submit (when on Submit button) or advance.
- `Esc` to cancel.
- `Backspace`, `Left`, `Right` for text editing.
- Cursor is rendered as an inverted-color character.

## Keybindings

| Key | Action |
|-----|--------|
| `Tab` / `Shift-Tab` | Switch panel (Graph → Tunnels → Log) |
| `j` / `k` / ↑ / ↓ | Navigate list in focused panel |
| `Enter` | Inspect selected node (Graph panel) |
| `n` | Quick-connect modal (paste raw SDP) |
| `s` | Signaling room connect modal |
| `d` | Disconnect selected peer |
| `?` | Help modal |
| `q` / `Ctrl-C` | Quit |
| `g` / `G` | Top / bottom of log (Log panel) |
| `x` | Close tunnel (Tunnels panel) |

## Theme

The theme (`ui/theme.rs`) is based on the **Tokyo Night** VSCode palette:

| Color | RGB | Usage |
|-------|-----|-------|
| BG | `#1a1b26` | Background |
| BG_ALT | `#24283b` | Borders (inactive) |
| FG | `#a9b1d6` | Foreground text |
| FG_DIM | `#585b70` | Dimmed text |
| BLUE | `#7aa2f7` | Titles, active borders |
| CYAN | `#bb9af7` | Panel titles |
| GREEN | `#9ece6a` | OK status, DirectFast |
| YELLOW | `#e0af68` | Warnings, moderate links |
| RED | `#f7768e` | Errors, failed peers |
| MAGENTA | `#c57adb` | Relay links |
| ORANGE | `#ff9e64` | Packet drops |
| TEAL | `#5fd6c1` | Info log lines |

Glyphs:

| Glyph | Meaning |
|-------|---------|
| `◉` | Local node |
| `●` | Remote peer node |
| `◇` | Relay node |
| `·` | Traffic pulse |
| `→` / `←` | Direction arrows |
| `█` `▀` `▄` | Sparkline bars |

## i18n

The UI supports English (`en`, default) and Português (`pt`) via `--lang` or
`SYNAPSE_LANG`. Strings are loaded at startup via `i18n::init(lang)` and
accessed via `i18n::t()` which returns a static reference to the active
translation table.

## Event loop

The unified event loop (`events.rs`) merges three sources:

1. **Keyboard events** — `crossterm::event::EventStream`.
2. **Tick** — 16 ms interval (~60 FPS) for animation + snapshot refresh.
3. **Network events** — `broadcast::Receiver<NetEvent>` forwarded as
   `AppEvent::Network` to wake the loop promptly.

```
AppEvent::Key(k)     → app.handle_key(k)
AppEvent::Tick       → app.tick_anim() + refresh_snapshot() + drain_network_events()
AppEvent::Network    → app.drain_network_events() + refresh_snapshot()
AppEvent::Quit       → break
```

The loop renders every frame via `terminal.draw(|f| ui::draw(f, &mut app))`.
