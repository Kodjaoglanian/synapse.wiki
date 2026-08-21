# Build & Release Pipeline

## CI workflow (`.github/workflows/ci.yml`)

Runs on every push to `main` and every pull request to `main`.

### Jobs

| Job | Runner | Timeout | Purpose |
|-----|--------|---------|---------|
| `lint` | ubuntu-22.04 | 10 min | `cargo fmt --check` + `cargo clippy` |
| `smoke-test` | ubuntu-22.04 | 10 min | Build release, run `--help`, `--version`, `--headless` |
| `check-lockfile` | ubuntu-22.04 | 5 min | Verify `Cargo.lock` is committed and up to date |

### Concurrency

```yaml
concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

PR runs cancel each other; `main` runs are never cancelled.

### Environment

```yaml
RUSTFLAGS: -D warnings
CARGO_INCREMENTAL: 0
```

Warnings are treated as errors.

### Lockfile check

```bash
cargo metadata --locked --no-deps --format-version 1 > /dev/null && git diff --exit-code Cargo.lock
```

This validates the lockfile without attempting to regenerate it (which
`cargo generate-lockfile --locked` would try to do and fail).

## Release workflow (`.github/workflows/release.yml`)

Triggered by `v*` tags (e.g., `v0.2.6`).

### Build matrix

| Target | OS | Archive | Strip |
|--------|----|---------|-------|
| `x86_64-unknown-linux-gnu` | ubuntu-22.04 | tar.gz | yes |
| `aarch64-unknown-linux-gnu` | ubuntu-22.04 | tar.gz | yes |
| `x86_64-apple-darwin` | macos-14 | tar.gz | yes |
| `aarch64-apple-darwin` | macos-14 | tar.gz | yes |
| `x86_64-pc-windows-msvc` | windows-2022 | zip | no |

All targets build in parallel (`fail-fast: false`).

### Cross-compilation

Linux ARM64 requires a cross-linker:

```bash
sudo apt-get install -y gcc-aarch64-linux-gnu
echo 'CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_LINKER=aarch64-linux-gnu-gcc' >> $GITHUB_ENV
```

### Build command

```bash
cargo build --release --locked --target ${{ matrix.target }}
```

`--locked` ensures the build uses the committed `Cargo.lock` exactly.

### Strip

Debug symbols are stripped on Unix via:

```yaml
CARGO_PROFILE_RELEASE_STRIP: ${{ matrix.strip }}
```

### Packaging

Each platform packages the binary + `README.md` + `LICENSE` + `CHANGELOG.md`
into an archive named `synapse-{version}-{target}.{ext}`. A per-asset
`.sha256` file is generated alongside.

### Release job

1. Downloads all build artifacts.
2. Flattens archives into `release-assets/`.
3. Generates a combined `synapse-checksums.txt`:
   ```
   # synapse v0.2.6 — SHA256 checksums
   # Verify with: sha256sum -c synapse-checksums.txt

   <hash>  synapse-v0.2.6-x86_64-unknown-linux-gnu.tar.gz
   ...
   ```
4. Generates release notes from `CHANGELOG.md` (extracts the section matching
   the version tag).
5. Creates the GitHub Release via `softprops/action-gh-release@v2` with:
   - Body: changelog section + download table + checksum instructions.
   - Files: all archives + checksums file.
   - `prerelease`: true if the tag contains `-rc`, `-beta`, or `-alpha`.

### Verify job

After the release is published, a verification job:

1. Downloads the Linux x86_64 archive and checksums file.
2. Verifies the SHA-256 checksum.
3. Extracts and runs `synapse --version`.
4. Prints `✓ Linux x86_64 binary verified`.

## Cargo profile

```toml
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
panic = "abort"
```

- `lto = "thin"` — good optimization without the build-time cost of fat LTO.
- `codegen-units = 1` — maximum optimization (single codegen unit).
- `panic = "abort"` — smaller binaries, no unwind tables.

## Build from source

```bash
# Prerequisites: Rust 1.70+ (rustup recommended)
git clone https://github.com/Kodjaoglanian/synapse.git
cd synapse
cargo build --release
# Binary: ./target/release/synapse
```

### Cross-compilation

```bash
rustup target add aarch64-unknown-linux-gnu
cargo build --release --target aarch64-unknown-linux-gnu
```

For Linux ARM64, install the cross-linker:

```bash
sudo apt-get install -y gcc-aarch64-linux-gnu
export CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_LINKER=aarch64-linux-gnu-gcc
```

## Install scripts

- **`install.sh`** (Linux, macOS): detects OS/arch, downloads the correct
  archive from GitHub Releases, extracts, and installs to
  `~/.local/bin/synapse` (or `/usr/local/bin` if run as root). Supports
  `--version v0.2.6` to pin a specific release.
- **`install.ps1`** (Windows): downloads the correct zip, extracts to
  `%LOCALAPPDATA%\Programs\synapse`, and adds to user PATH. Supports
  `-Version "v0.2.6"`.
