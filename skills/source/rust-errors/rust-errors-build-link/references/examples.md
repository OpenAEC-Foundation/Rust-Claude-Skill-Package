# Examples: Build and Link Error Diagnostics

Worked diagnostic sessions for each build-link error class. Each example shows
the error, the diagnosis steps, and the verified fix. Targets Rust 1.85+,
edition 2024.

## Example 1: Missing Linker on a Fresh Container

### Error

```
error: linker `cc` not found
  |
  = note: No such file or directory (os error 2)

error: could not compile `myapp` (bin "myapp") due to 1 previous error
```

### Diagnosis

The machine has `rustc` and `cargo` but no C toolchain. `rustc` produces object
files and shells out to `cc` for the final link step. `cc` does not exist.

### Fix

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install build-essential

# Fedora
sudo dnf install gcc

# macOS
xcode-select --install
```

Then `cargo build` succeeds. No `cargo clean` is needed; nothing in `target/`
was corrupt.

## Example 2: Undefined Reference to a C Function

### Error

```
error: linking with `cc` failed: exit status: 1
  = note: /usr/bin/ld: target/debug/deps/myapp.o: in function `myapp::main':
          myapp.rs:(.text+0x2a): undefined reference to `compute_checksum'
          collect2: error: ld returned 1 exit status
```

The crate declares an FFI function:

```rust
extern "C" {
    fn compute_checksum(data: *const u8, len: usize) -> u32;
}
```

### Diagnosis

`compute_checksum` lives in a C library (`libchecksum`) that the linker was
never told to link. The Rust object references the symbol; nothing provides it.

### Fix

Add a `build.rs` that emits the link directive:

```rust
// build.rs
fn main() {
    println!("cargo::rustc-link-search=native=/usr/local/lib");
    println!("cargo::rustc-link-lib=dylib=checksum");
    println!("cargo::rerun-if-changed=build.rs");
}
```

If `ld` instead reports `cannot find -lchecksum`, the library itself is not
installed. Install the development package (`libchecksum-dev` on Debian) so the
linkable `.so` and headers are present. That is a system-packaging fix, not a
Rust change.

## Example 3: Could Not Find Native Static Library

### Error

```
error: could not find native static library `sqlite3`, perhaps an -L flag is
missing?
```

### Diagnosis

A `-sys` crate (here `libsqlite3-sys`) wants to statically link `libsqlite3.a`
but no `-L` search path points at it. The crate could not auto-detect the
system install.

### Fix A: tell the crate where the library is

```bash
export SQLITE3_LIB_DIR=/usr/local/opt/sqlite/lib
export SQLITE3_INCLUDE_DIR=/usr/local/opt/sqlite/include
cargo build
```

### Fix B: a build.rs adds the path directly

```rust
// build.rs
fn main() {
    println!("cargo::rustc-link-search=native=/usr/local/opt/sqlite/lib");
    println!("cargo::rustc-link-lib=static=sqlite3");
}
```

### Fix C: use the bundled feature

Many `-sys` crates ship a `bundled` feature that compiles the C source from a
vendored copy, removing the system-library dependency entirely:

```toml
libsqlite3-sys = { version = "0.30", features = ["bundled"] }
```

## Example 4: Duplicate Symbol from Two Major Versions

### Error

```
error: symbol `SSL_CTX_new` is already defined
  = note: openssl-sys v0.9.x and openssl-sys v0.10.x both link `openssl`
```

### Diagnosis

```bash
$ cargo tree -d
openssl-sys v0.9.96
openssl-sys v0.10.64
└── (your direct dependency tree)

$ cargo tree -i openssl-sys@0.9.96
openssl-sys v0.9.96
└── legacy-tls-helper v1.2.0
    └── myapp v0.1.0
```

`legacy-tls-helper` pulls the old `openssl-sys`. Both versions own the `openssl`
native library (`links = "openssl"`), so the linker sees `SSL_CTX_new` twice.

### Fix

Update the lagging dependency so it pulls the modern `openssl-sys`:

```bash
cargo update -p legacy-tls-helper
```

If no compatible newer release exists, force the version tree-wide with a patch
in the workspace `Cargo.toml`:

```toml
[patch.crates-io]
openssl-sys = { version = "0.10" }
```

Do NOT run a bare `cargo update`, and do NOT pin `openssl-sys = "=0.10.64"`.

## Example 5: MSRV Mismatch

### Error

```
error: package `clap v4.5.20` cannot be built because it requires rustc 1.74
or newer, while the currently active rustc version is 1.70.0
```

### Diagnosis

The installed toolchain is 1.70. `clap 4.5.20` declares `rust-version = "1.74"`.
Cargo resolved to the newest `clap` and then could not build it.

### Fix A: update the toolchain (preferred)

```bash
rustup update stable
rustc --version    # confirm >= 1.74
```

### Fix B: pin clap to an MSRV-compatible release

```bash
cargo update -p clap --precise 4.4.18
```

### Fix C: let the MSRV-aware resolver pick (Rust 1.84+)

```toml
# Cargo.toml
[package]
rust-version = "1.70"

[workspace]
resolver = "3"
```

Cargo then prefers dependency versions whose MSRV is satisfied by 1.70, instead
of failing late.

## Example 6: Feature Unification Surprise

### Symptom

The project builds `serde` with the `derive` feature even though the manifest
declares `serde = { version = "1", default-features = false }`. Compile times
rose and `serde_derive` appears in the build.

### Diagnosis

```bash
$ cargo tree -f "{p} {f}"
myapp v0.1.0
├── serde v1.0.210 default,derive,std
│   └── serde_derive v1.0.210 (proc-macro)
└── config v0.14.0
    └── serde v1.0.210 derive,std
```

`config` enables `serde/derive`. Because of feature unification, that feature is
now on for every consumer of `serde` in the graph, including `myapp`. This is
designed behavior, not a bug: features are additive and unified across the build.

### Fix

You cannot disable `derive` while `config` requires it. The options are:

- Accept it. `derive` is additive and harmless beyond compile time.
- If the compile-time cost matters, check whether `config` exposes a feature to
  drop its `serde/derive` use, or replace `config` with a crate that does not
  enable it.

`cargo tree -e features` shows the exact feature edges if you need to trace
deeper.

## Example 7: When `cargo clean` Genuinely Helps

### Symptom

```
error: internal compiler error: incremental compilation cache is corrupt
```

This appears after the `target/` directory was copied between machines with
different toolchains, or after an interrupted build left a partial cache.

### Fix

```bash
cargo clean
cargo build
```

This is the one legitimate use of `cargo clean`: real cache corruption. It is
NOT a fix for any error in Examples 1 to 6.
