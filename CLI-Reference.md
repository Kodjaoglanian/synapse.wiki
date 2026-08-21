# CLI Reference

## Synopsis

```
synapse [OPTIONS]
synapse update
```

## Flags

| Flag | Value | Default | Env var | Description |
|------|-------|---------|---------|-------------|
| `--stun` | `<URLS>` | Google STUN servers | `SYNAPSE_STUN` | Comma-separated STUN server URLs (e.g., `stun:stun.l.google.com:19302`) |
| `--turn` | `<URLS>` | (none) | `SYNAPSE_TURN` | Comma-separated TURN server URLs |
| `--peer` | `LABEL:TOKEN` | — | — | Seed peer to dial on startup (repeatable) |
| `--tunnel` | `PORT:PEER:HOST:PORT:LABEL` | — | — | Local tunnel to open on startup (repeatable) |
| `--signaling` | `<URL>` | — | `SYNAPSE_SIGNALING` | HTTP signaling server base URL |
| `--dial-room` | `LOCAL_NAME:ROOM` | — | — | Dial via signaling as this local identity (repeatable; needs `--signaling`) |
| `--answer-room` | `LOCAL_NAME:ROOM` | — | — | Answer via signaling as this local identity (repeatable; needs `--signaling`) |
| `--headless` | — | — | — | Run without TUI, log to stdout |
| `--lang` | `en\|pt` | `en` | `SYNAPSE_LANG` | UI language: English or Português |
| `--version` | — | — | — | Print version and exit |
| `--help` | — | — | — | Print help and exit |

## Subcommands

| Subcommand | Description |
|------------|-------------|
| `update` | Check GitHub for a newer release, download, verify SHA-256, and replace the running binary in place |

## Tunnel format

```
--tunnel PORT:PEER:HOST:PORT:LABEL
```

| Component | Type | Description |
|-----------|------|-------------|
| `PORT` | u16 | Local TCP port to listen on |
| `PEER` | string | Label of the remote peer (resolved lazily after `hello` exchange) |
| `HOST` | string | Host to connect to on the remote peer's side |
| `PORT` | u16 | Port to connect to on the remote peer's side |
| `LABEL` | string | Human-readable tunnel name (shown in TUI) |

**Example**: `--tunnel 3000:bob:127.0.0.1:9090:web`

This listens on `127.0.0.1:3000` locally. When a connection arrives, traffic
is sent to peer `bob`, who connects to `127.0.0.1:9090` on his machine.

## Dial/answer room format

```
--dial-room LOCAL_NAME:ROOM
--answer-room LOCAL_NAME:ROOM
```

| Component | Description |
|-----------|-------------|
| `LOCAL_NAME` | Your local identity label (shown in header as `local: [name]`) |
| `ROOM` | Shared room name — both peers must use the same room |

**Example**:

```bash
# Alice (dialer/offerer)
synapse --signaling http://server:8080 --dial-room alice:room1

# Bob (answerer)
synapse --signaling http://server:8080 --answer-room bob:room1
```

## Default STUN servers

If `--stun` is not provided and `SYNAPSE_STUN` is unset:

```
stun:stun.l.google.com:19302
stun:stun1.l.google.com:19302
stun:stun2.l.google.com:19302
```

## Environment variables

| Variable | Equivalent flag |
|----------|----------------|
| `SYNAPSE_STUN` | `--stun` |
| `SYNAPSE_TURN` | `--turn` |
| `SYNAPSE_SIGNALING` | `--signaling` |
| `SYNAPSE_LANG` | `--lang` |

## Examples

### Basic TUI (no peers)

```bash
synapse
```

### Two peers via signaling

```bash
# Terminal 1: signaling server
python3 signaling_server.py 8080

# Terminal 2: Alice
synapse --signaling http://127.0.0.1:8080 --dial-room alice:room1

# Terminal 3: Bob
synapse --signaling http://127.0.0.1:8080 --answer-room bob:room1
```

### Tunnel with HTTP server

```bash
# Terminal 1: signaling server
python3 signaling_server.py 8083

# Terminal 2: Bob's HTTP server
python3 -m http.server 9090 --bind 127.0.0.1

# Terminal 3: Bob
synapse --signaling http://127.0.0.1:8083 --answer-room bob:tunnel-test

# Terminal 4: Alice with tunnel
synapse --signaling http://127.0.0.1:8083 \
  --dial-room alice:tunnel-test \
  --tunnel 3000:bob:127.0.0.1:9090:web

# Terminal 5: send traffic
curl http://127.0.0.1:3000/
```

### Multiple tunnels

```bash
synapse --signaling http://server:8080 \
  --dial-room alice:room1 \
  --tunnel 3000:bob:127.0.0.1:8080:web \
  --tunnel 2222:bob:127.0.0.1:22:ssh
```

### Headless mode

```bash
synapse --headless --signaling http://server:8080 --dial-room alice:room1
```

### Português

```bash
synapse --lang pt --signaling http://server:8080 --dial-room alice:room1
```

### Custom STUN/TURN

```bash
synapse \
  --stun stun:stun.example.com:3478 \
  --turn turn:turn.example.com:3478 \
  --signaling http://server:8080 \
  --dial-room alice:room1
```
