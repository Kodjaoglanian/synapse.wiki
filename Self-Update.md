# Self-Update

The `synapse update` subcommand downloads and installs the latest release from
GitHub, replacing the running binary in place.

## Command

```bash
synapse update
```

## Flow

```
1. Detect current version (CARGO_PKG_VERSION) and platform target triple
2. Query GitHub API: GET /repos/{REPO}/releases/latest
3. Compare latest tag vs current version → exit if up-to-date
4. Find the matching asset for the platform
5. Download the archive
6. Download synapse-checksums.txt and verify SHA-256
7. Extract to a unique temp directory
8. Find the synapse binary inside the extracted directory
9. Install: replace the current executable
10. Verify: run the new binary with --version
11. Clean up temp directory
```

## Platform detection

```rust
fn detect_target() -> Result<String> {
    match (env::consts::OS, env::consts::ARCH) {
        ("linux", "x86_64")  => "x86_64-unknown-linux-gnu",
        ("linux", "aarch64") => "aarch64-unknown-linux-gnu",
        ("macos", "x86_64")  => "x86_64-apple-darwin",
        ("macos", "aarch64") => "aarch64-apple-darwin",
        ("windows", "x86_64")=> "x86_64-pc-windows-msvc",
        _ => return Err(...),
    }
}
```

## Checksum verification

The release includes a `synapse-checksums.txt` file with per-asset SHA-256
hashes:

```
# synapse v0.2.6 — SHA256 checksums
# Verify with: sha256sum -c synapse-checksums.txt

abc123...  synapse-v0.2.6-x86_64-unknown-linux-gnu.tar.gz
def456...  synapse-v0.2.6-aarch64-unknown-linux-gnu.tar.gz
...
```

The updater downloads this file, finds the line matching the asset name, and
verifies the downloaded archive's SHA-256 digest:

```rust
let actual = format!("{:x}", Sha256::digest(data));
if actual != expected {
    return Err(anyhow!("checksum mismatch for {asset_name}"));
}
```

A test validates that the checksum parser selects the exact asset (not a
prefix match that could confuse `v0.2.3` with `v0.2.30`):

```rust
#[test]
fn selects_checksum_for_exact_asset() {
    let body = "abc  synapse-v0.2.3-linux.tar.gz\ndef  synapse-v0.2.30-linux.tar.gz\n";
    assert_eq!(checksum_for(body, "synapse-v0.2.3-linux.tar.gz"), Some("abc"));
    assert_eq!(checksum_for(body, "synapse-v0.2.3-linux.zip"), None);
}
```

## Archive extraction

- **`.tar.gz`** (Linux, macOS): uses the `tar` command.
- **`.zip`** (Windows): tries `unzip` first, falls back to PowerShell
  `Expand-Archive`.

## Binary installation

### Unix

1. Copy the new binary to `<current_exe>.new`.
2. Set permissions to `0o755`.
3. Atomically rename `<current_exe>.new` → `<current_exe>`.

If the binary is system-owned (e.g., installed to `/usr/local/bin`), the
rename fails with a permission error. The error message suggests:

```
cannot update '/usr/local/bin/synapse'; if it is system-owned,
run `sudo /usr/local/bin/synapse update`
```

### Windows

1. Rename the running executable to `synapse.exe.bak`.
2. Copy the new binary to the original path.
3. Remove the backup.

Windows can't overwrite a running executable directly, so the rename-then-copy
approach is necessary.

## Post-install verification

After installation, the updater runs the new binary with `--version` and
checks that the output contains the expected version string:

```rust
fn verify_install(expected: &str) -> Result<()> {
    let output = Command::new(&current_exe).arg("--version").output()?;
    let version = String::from_utf8_lossy(&output.stdout);
    if !version.split_whitespace().any(|part| part == expected) {
        return Err(anyhow!("installed binary verification failed"));
    }
    Ok(())
}
```

## GitHub API

The updater queries:

```
GET https://api.github.com/repos/Kodjaoglanian/synapse/releases/latest
```

with a `User-Agent: synapse-updater` header and a 15-second timeout. The
response JSON is parsed for `tag_name` and `assets[].browser_download_url`.
