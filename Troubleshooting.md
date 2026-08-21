# Troubleshooting

## Connection issues

### Peers don't connect (ICE fails)

**Symptoms**: The graph shows a peer in `Connecting` state that never
transitions to `Connected`, or shows `Failed`.

**Causes & fixes**:

1. **No STUN server reachable**: Check that `--stun` URLs are correct and
   reachable from your network. The default uses Google STUN, which may be
   blocked in some networks.

   ```bash
   synapse --stun stun:stun.example.com:3478 --signaling ...
   ```

2. **Symmetric NAT**: If both peers are behind symmetric NATs, direct ICE
   won't work. Use a TURN server:

   ```bash
   synapse --turn turn:turn.example.com:3478 --signaling ...
   ```

3. **Firewall blocking UDP**: WebRTC ICE requires UDP. Ensure your firewall
   allows outbound UDP to the STUN/TURN servers and inbound UDP on the
   negotiated ports.

4. **Stale ICE candidates**: If you reuse a room name from a previous session,
   old ICE candidates may still be on the signaling server. The reference
   Python server clears room data on new offers, but if you're using a custom
   server, ensure it clears or expires old candidates.

### Peers connect but no data flows

**Symptoms**: Peer shows `Connected` but `curl` through a tunnel hangs or
returns connection refused.

**Causes & fixes**:

1. **Remote service not running**: Verify the target service is actually
   listening on the remote peer's machine:

   ```bash
   # On Bob's machine
   curl http://127.0.0.1:9090/
   ```

2. **Wrong peer label in tunnel**: The `--tunnel` `PEER` field must match the
   remote peer's label exactly (case-sensitive). Check the TUI graph for the
   remote peer's label.

3. **Old version**: Tunnel data flow was fixed in v0.2.6. Ensure both peers
   are running v0.2.6+:

   ```bash
   synapse --version
   synapse update
   ```

## TUI issues

### TUI is garbled or terminal is broken after exit

**Symptoms**: Terminal doesn't restore properly after `synapse` exits or
crashes.

**Fix**: synapse installs a panic hook that restores the terminal before
printing the panic. If the terminal is still broken:

```bash
reset
```

### Peers not visible in graph

**Symptoms**: The graph panel is empty even though peers are connected.

**Causes & fixes**:

1. **Terminal too small**: The graph requires at least 8 rows for the middle
   panel. If the terminal is very small, the canvas is skipped and only the
   peer list is shown. Try resizing your terminal.

2. **Snapshot not refreshing**: This was fixed in v0.2.3 (the snapshot now
   uses `borrow_and_update()` instead of `has_changed()`). Update to the
   latest version.

3. **Local identity shows wrong name**: Fixed in v0.2.4. The header now shows
   `synapse · local: [your_name]` and the graph lists only remote peers.

### Peer label shows local name instead of remote

**Symptoms**: Alice sees "alice" instead of "bob" in the graph.

**Fix**: This was fixed in v0.2.4. The local identity is now separate from the
remote peer label. Update to v0.2.4+.

## Signaling issues

### Signaling dial/answer does nothing

**Symptoms**: Pressing `s` and submitting the form, or using `--dial-room` /
`--answer-room`, produces no visible effect.

**Causes & fixes**:

1. **No `--signaling` URL**: The signaling modal and flags require
   `--signaling`. Check that it's set:

   ```bash
   synapse --signaling http://127.0.0.1:8080 --dial-room alice:room1
   ```

2. **Signaling server not running**: Verify the server is up:

   ```bash
   curl http://127.0.0.1:8080/offer/test
   # Should return 404 (not connection refused)
   ```

3. **Room mismatch**: Both peers must use the same room name. Alice dials
   `alice:room1`, Bob answers `bob:room1` — the room is `room1` for both.

### ICE candidates not exchanged

**Symptoms**: SDP is exchanged but ICE never connects.

**Cause**: The signaling server must **append** ICE candidates (not overwrite).
The minimal server in `AGENTS.md` overwrites; use the included
`signaling_server.py` which appends for `/ice/` paths.

## Update issues

### `synapse update` fails with permission error

**Symptoms**:

```
cannot update '/usr/local/bin/synapse'; if it is system-owned,
run `sudo /usr/local/bin/synapse update`
```

**Fix**: The binary was installed system-wide. Run:

```bash
sudo synapse update
```

Or reinstall to your user directory:

```bash
curl -fsSL https://raw.githubusercontent.com/Kodjaoglanian/synapse/main/install.sh | sh
```

### Checksum mismatch during update

**Symptoms**: `checksum mismatch for synapse-v0.2.6-...tar.gz`

**Fix**: The download was corrupted. Retry:

```bash
synapse update
```

If it persists, download manually from the
[releases page](https://github.com/Kodjaoglanian/synapse/releases) and verify
with:

```bash
sha256sum -c synapse-checksums.txt
```

## Build issues

### `cargo build` fails with webrtc-rs errors

**Cause**: webrtc-rs 0.11 requires specific Rust version and system
dependencies.

**Fix**:

```bash
rustup update stable
cargo build --release
```

### Cross-compilation fails for aarch64

**Fix**: Install the cross-linker:

```bash
sudo apt-get install -y gcc-aarch64-linux-gnu
export CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_LINKER=aarch64-linux-gnu-gcc
cargo build --release --target aarch64-unknown-linux-gnu
```

## Debugging

### Headless mode for debugging

Run without the TUI to see raw network events:

```bash
synapse --headless --signaling http://127.0.0.1:8080 --dial-room alice:room1
```

Output:

```
[LOCAL] alice
[INFO ] listening 127.0.0.1:3000 for tunnel 'web'
[HS   ] ICE checking
[HS   ] ICE connected (direct)
[PEER ] connected 1
[STRM ] open 12345 on tunnel 1
[INFO ] stream 12345 open on tunnel 'web'
[STRM ] closed 12345
```

### Checking the data channel state

The `DataChannelReader` logs when the channel closes. If you see streams
opening but closing immediately, the data channel may not be opening properly.
This was addressed in v0.2.6 with `wait_data_channel_open()`.

### Verifying the signaling server

Test each endpoint manually:

```bash
# Post an offer
curl -X POST http://127.0.0.1:8080/offer/test -d '{"type":"offer","sdp":"..."}'

# Retrieve it
curl http://127.0.0.1:8080/offer/test

# Post an ICE candidate
curl -X POST http://127.0.0.1:8080/ice/test/a -d '{"candidate":"...","sdp_mid":"0"}'

# Retrieve candidates
curl http://127.0.0.1:8080/ice/test/b
```
