# Cross-compile : examples

End-to-end recipes : install steps, `.cargo/config.toml`, build commands, verification commands. All recipes target Rust 1.85+ edition 2024 and assume a Cargo project initialised with `cargo new`.

---

## Recipe 1 : static Linux binary (musl) from Linux host

Use when : the binary must run on any Linux distro without a glibc match, including `FROM scratch` Docker images.

```bash
# Debian / Ubuntu
sudo apt install musl-tools                    # provides musl-gcc
rustup target add x86_64-unknown-linux-musl
```

```toml
# .cargo/config.toml
[target.x86_64-unknown-linux-musl]
linker = "musl-gcc"

# Optional : force fully-static C-runtime linkage (default for musl, kept explicit).
rustflags = ["-C", "target-feature=+crt-static"]
```

```bash
cargo build --release --target x86_64-unknown-linux-musl
file   target/x86_64-unknown-linux-musl/release/myapp
# expected : ELF 64-bit LSB executable, x86-64, ... statically linked
ldd    target/x86_64-unknown-linux-musl/release/myapp
# expected : not a dynamic executable
```

---

## Recipe 2 : Windows .exe from Linux host (MinGW)

Use when : cross-building from Linux CI to ship a `.exe` without renting a Windows runner.

```bash
sudo apt install gcc-mingw-w64-x86-64
rustup target add x86_64-pc-windows-gnu
```

```toml
# .cargo/config.toml
[target.x86_64-pc-windows-gnu]
linker = "x86_64-w64-mingw32-gcc"
ar     = "x86_64-w64-mingw32-ar"
```

```bash
cargo build --release --target x86_64-pc-windows-gnu
file target/x86_64-pc-windows-gnu/release/myapp.exe
# expected : PE32+ executable (console) x86-64, for MS Windows
```

NOTE : the `*-msvc` toolchain requires the MSVC SDK ; cross-build with `cargo-xwin` or `cross` if `*-msvc` is mandatory.

---

## Recipe 3 : Windows .exe with `cargo-xwin` (msvc, from Linux)

Use when : the target binary must be `*-pc-windows-msvc` (matches Microsoft-built libs / signed builds).

```bash
cargo install cargo-xwin
rustup target add x86_64-pc-windows-msvc
cargo xwin build --release --target x86_64-pc-windows-msvc
```

`cargo-xwin` downloads MSVC SDK headers + import libs on-demand. NEVER commit them ; they live under `~/.cache/cargo-xwin/`.

---

## Recipe 4 : macOS ARM binary (Apple Silicon)

Use when : building for M1+ Macs.

```bash
# On a macOS host
rustup target add aarch64-apple-darwin
cargo build --release --target aarch64-apple-darwin
```

The host's Xcode CLT supplies the linker (`cc` / `ld`) and SDK. NO extra `.cargo/config.toml` needed unless cross-building from a different mac arch :

```toml
# Optional, only when building x86_64 mac from aarch64 mac (or vice versa)
[target.aarch64-apple-darwin]
rustflags = ["-C", "link-arg=-mmacosx-version-min=11.0"]
```

NEVER attempt `aarch64-apple-darwin` from a non-macOS host without `osxcross` ; Apple's SDK redistribution is restricted.

---

## Recipe 5 : universal-binary macOS app (lipo two slices)

```bash
rustup target add x86_64-apple-darwin
rustup target add aarch64-apple-darwin
cargo build --release --target x86_64-apple-darwin
cargo build --release --target aarch64-apple-darwin
lipo -create \
    target/x86_64-apple-darwin/release/myapp \
    target/aarch64-apple-darwin/release/myapp \
    -output myapp-universal
file myapp-universal
# expected : Mach-O universal binary with 2 architectures
```

---

## Recipe 6 : Linux ARM64 binary from x86_64 Linux host

```bash
sudo apt install gcc-aarch64-linux-gnu
rustup target add aarch64-unknown-linux-gnu
```

```toml
# .cargo/config.toml
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"

# Optional : run under qemu via `cargo run --target aarch64-unknown-linux-gnu`.
runner = ["qemu-aarch64", "-L", "/usr/aarch64-linux-gnu"]
```

```bash
cargo build --release --target aarch64-unknown-linux-gnu
```

---

## Recipe 7 : WebAssembly for `wasmtime` (WASI Preview 1)

```bash
rustup target add wasm32-wasip1
cargo build --release --target wasm32-wasip1
wasmtime target/wasm32-wasip1/release/myapp.wasm
```

NOTE : `wasm32-wasi` is the deprecated alias for `wasm32-wasip1` (renamed in Rust 1.81). Update existing `.cargo/config.toml` and CI references when the alias is removed.

---

## Recipe 8 : Browser WebAssembly with `wasm-bindgen`

```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli wasm-pack
wasm-pack build --release --target web
# Output : pkg/{myapp_bg.wasm, myapp.js, myapp.d.ts}
```

ALWAYS use `wasm-pack` (or `trunk`) for browser WASM ; `wasm-bindgen` requires post-link transforms that bare `cargo build` does not run.

---

## Recipe 9 : Cortex-M4 firmware (no_std)

```bash
rustup target add thumbv7em-none-eabihf
```

```toml
# .cargo/config.toml
[build]
target = "thumbv7em-none-eabihf"

[target.thumbv7em-none-eabihf]
runner = "probe-rs run --chip STM32F411RETx"
rustflags = [
    "-C", "link-arg=-Tlink.x",                # cortex-m-rt linker script
]
```

```toml
# Cargo.toml
[dependencies]
cortex-m       = "0.7"
cortex-m-rt    = "0.7"
panic-halt     = "1"
```

```bash
cargo build --release
# `cargo run` invokes the runner, flashing and starting the target.
cargo run --release
```

---

## Recipe 10 : `Cross.toml` for multi-target CI

```toml
# Cross.toml
[build]
default-target = "x86_64-unknown-linux-gnu"

[build.env]
passthrough = ["RUST_LOG", "GITHUB_TOKEN"]
volumes     = ["${HOME}/.cargo/registry:/root/.cargo/registry"]

[target.aarch64-unknown-linux-gnu]
image = "ghcr.io/cross-rs/aarch64-unknown-linux-gnu:0.2.5"

[target.armv7-unknown-linux-gnueabihf]
image = "ghcr.io/cross-rs/armv7-unknown-linux-gnueabihf:0.2.5"

[target.x86_64-pc-windows-gnu]
image = "ghcr.io/cross-rs/x86_64-pc-windows-gnu:0.2.5"
```

```bash
cross build --release --target aarch64-unknown-linux-gnu
cross build --release --target armv7-unknown-linux-gnueabihf
cross build --release --target x86_64-pc-windows-gnu
```

---

## Recipe 11 : GitHub Actions matrix for cross-builds

```yaml
# .github/workflows/release.yml
name: release
on:
  push:
    tags: ['v*']

jobs:
  build:
    name: ${{ matrix.target }}
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        include:
          - target: x86_64-unknown-linux-musl
            os: ubuntu-latest
            use-cross: true
          - target: aarch64-unknown-linux-musl
            os: ubuntu-latest
            use-cross: true
          - target: x86_64-pc-windows-msvc
            os: windows-latest
            use-cross: false
          - target: aarch64-apple-darwin
            os: macos-latest
            use-cross: false
          - target: x86_64-apple-darwin
            os: macos-latest
            use-cross: false
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: ${{ matrix.target }}
      - name: Install cross
        if: matrix.use-cross
        run: cargo install cross --git https://github.com/cross-rs/cross
      - name: Build
        run: |
          if [ "${{ matrix.use-cross }}" = "true" ]; then
            cross build --release --target ${{ matrix.target }}
          else
            cargo build --release --target ${{ matrix.target }}
          fi
        shell: bash
      - uses: actions/upload-artifact@v4
        with:
          name: myapp-${{ matrix.target }}
          path: target/${{ matrix.target }}/release/myapp*
```

---

## Recipe 12 : platform-conditional code with `cfg` and `cfg_attr`

```rust
// src/platform.rs

#[cfg(target_os = "linux")]
pub fn open_log() -> std::io::Result<std::fs::File> {
    std::fs::OpenOptions::new()
        .append(true)
        .create(true)
        .open("/var/log/myapp.log")
}

#[cfg(target_os = "macos")]
pub fn open_log() -> std::io::Result<std::fs::File> {
    let home = std::env::var("HOME").expect("HOME unset");
    std::fs::OpenOptions::new()
        .append(true)
        .create(true)
        .open(format!("{home}/Library/Logs/myapp.log"))
}

#[cfg(target_os = "windows")]
pub fn open_log() -> std::io::Result<std::fs::File> {
    let appdata = std::env::var("LOCALAPPDATA").expect("LOCALAPPDATA unset");
    std::fs::OpenOptions::new()
        .append(true)
        .create(true)
        .open(format!("{appdata}\\myapp\\myapp.log"))
}

/// Pack tightly on FFI-heavy platforms ; default Rust layout elsewhere.
#[cfg_attr(any(target_os = "linux", target_os = "macos"), repr(C, packed))]
#[cfg_attr(target_os = "windows", repr(C))]
pub struct Header {
    pub magic: u32,
    pub flags: u32,
}

/// Only export when building a cdylib for FFI consumers.
#[cfg_attr(feature = "ffi", unsafe(no_mangle))]
pub extern "C" fn entry_point() -> i32 { 0 }
```

NOTE : `no_mangle` / `export_name` / `link_section` require the `#[unsafe(...)]` wrapper in edition 2024 ([rust-2024-unsafe-attrs]). `cfg_attr` composes with that wrapper as shown.

---

## Recipe 13 : verify a built artifact

```bash
# Linux ELF
file target/x86_64-unknown-linux-musl/release/myapp
readelf -d target/x86_64-unknown-linux-musl/release/myapp | grep NEEDED   # any glibc?

# Windows PE
file target/x86_64-pc-windows-gnu/release/myapp.exe
x86_64-w64-mingw32-objdump -p target/x86_64-pc-windows-gnu/release/myapp.exe | head

# WebAssembly
wasm-objdump -h target/wasm32-wasip1/release/myapp.wasm

# macOS Mach-O
otool -L target/aarch64-apple-darwin/release/myapp
lipo -info target/aarch64-apple-darwin/release/myapp
```

---

[rust-2024-unsafe-attrs]: https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-attributes.html
