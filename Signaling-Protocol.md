# Signaling Protocol

synapse uses a simple **REST-based** signaling protocol. Any HTTP server that
stores a body under a key and returns it on GET works as a signaling server.
A reference Python server is included in the repository (`signaling_server.py`).

## Endpoints

```
POST {base}/offer/{room}       Store SDP offer (body = raw SDP string)
GET  {base}/offer/{room}       Retrieve SDP offer (200) or 404 if not posted
POST {base}/answer/{room}      Store SDP answer (body = raw SDP string)
GET  {base}/answer/{room}      Retrieve SDP answer (200) or 404 if not posted
POST {base}/ice/{room}/{side}  Append one ICE candidate (body = JSON)
GET  {base}/ice/{room}/{side}  Retrieve newline-delimited ICE candidates
```

`{side}` is `a` (offerer/dialer) or `b` (answerer/responder). Each peer reads
the **other** side's candidates:

- Side `a` POSTs to `/ice/{room}/a` and GETs `/ice/{room}/b`.
- Side `b` POSTs to `/ice/{room}/b` and GETs `/ice/{room}/a`.

All SDP bodies are raw JSON strings. ICE candidates are JSON objects:

```json
{
  "candidate": "candidate:842163049 1 udp 1677729535 ...",
  "sdp_mid": "0",
  "sdp_mline_index": 0,
  "username_fragment": "..."
}
```

## Dial flow (offerer / side `a`)

```
Alice (dialer)                          Signaling Server              Bob (answerer)
    │                                         │                            │
    │  POST /offer/{room}  (SDP offer)        │                            │
    │ ──────────────────────────────────────► │                            │
    │                                         │                            │
    │  on_ice_candidate → POST /ice/{room}/a  │                            │
    │ ──────────────────────────────────────► │                            │
    │                                         │                            │
    │  poll GET /answer/{room} (404 → retry)  │                            │
    │ ──────────────────────────────────────► │                            │
    │                                         │ ◄──── POST /offer (no)     │
    │                                         │                            │
    │                                         │ ◄── GET /offer/{room}      │
    │                                         │ ──► (200, SDP offer)       │
    │                                         │                            │
    │                                         │ ◄── POST /answer/{room}    │
    │                                         │    (SDP answer)            │
    │                                         │                            │
    │  GET /answer/{room} → 200 (SDP answer)  │                            │
    │ ◄────────────────────────────────────── │                            │
    │  setRemoteDescription(answer)           │                            │
    │                                         │                            │
    │  GET /ice/{room}/b → candidates         │                            │
    │ ◄────────────────────────────────────── │                            │
    │  addIceCandidate(...) for each          │                            │
    │                                         │                            │
    │              ICE connects                                           │
```

## Answer flow (side `b`)

The answerer polls `GET /offer/{room}` until the offer appears, sets it as the
remote description, creates an answer, POSTs it, then polls for the dialer's
ICE candidates.

## Trickle ICE

ICE candidates are exchanged incrementally (trickle ICE). Each local candidate
is POSTed as soon as it's gathered. Both sides poll the other's candidates in
a loop with a short delay, calling `add_ice_candidate()` for each new one.

The signaling server must **append** ICE candidates (not overwrite). The
reference Python server handles this correctly for the `/ice/` paths.

## Reference signaling server

A minimal Python server is included at `signaling_server.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
store = {}  # key -> bytes

class H(BaseHTTPRequestHandler):
    def do_GET(self):
        k = self.path.lstrip("/")
        body = store.get(k, None)
        if body is None:
            self.send_response(404); self.end_headers()
        else:
            self.send_response(200)
            self.send_header("content-type", "application/json")
            self.end_headers(); self.wfile.write(body)

    def do_POST(self):
        k = self.path.lstrip("/")
        n = int(self.headers.get("content-length", 0))
        data = self.rfile.read(n)
        if k.startswith("ice/"):
            # Append for ICE keys
            store[k] = store.get(k, b"") + data + b"\n"
        else:
            store[k] = data
        self.send_response(200); self.end_headers()

    def log_message(self, *a): pass

HTTPServer(("0.0.0.0", int(__import__("sys").argv[1])), H).serve_forever()
```

Run it with:

```bash
python3 signaling_server.py 8080
```

## Quick-connect (manual SDP exchange)

If no signaling server is available, peers can exchange SDP out-of-band (e.g.,
paste via chat). Press `n` in the TUI to open the Quick-Connect modal:

1. Enter a peer label.
2. Paste the remote peer's SDP blob.
3. Select offer or answer.
4. Press Enter to submit.

This sends `EngineCmd::QuickConnect { label, sdp, is_offer }` to the engine,
which creates a peer connection and applies the SDP directly.

## Signaling client implementation

The Rust client (`src/network/signaling.rs`) uses `reqwest` with a 10-second
timeout. All methods return `Result` with context-rich errors:

| Method | Description |
|--------|-------------|
| `post_offer(room, sdp)` | POST the SDP offer |
| `get_offer(room)` | GET the offer, returns `None` on 404 |
| `post_answer(room, sdp)` | POST the SDP answer |
| `get_answer(room)` | GET the answer, returns `None` on 404 |
| `post_ice(room, side, cand)` | POST one ICE candidate |
| `get_ice(room, side)` | GET all ICE candidates (newline-delimited JSON) |

`get_ice` parses each line as an `IceCandidate` JSON object. Malformed lines
are silently skipped (the server may emit partial/extra content).
