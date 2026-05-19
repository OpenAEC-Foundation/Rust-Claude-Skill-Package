# Cross-compile : methods reference

Complete reference for rustup target commands, `cargo build --target`, `.cargo/config.toml` per-target keys, the `cross` tool, and the full `cfg` predicate vocabulary.

---

## rustup target commands

Source : [rustup-cross-compilation][rustup-cross].

| Command | Effect |
|---------|--------|
| `rustup target list` | Lists every target rustup knows about. Installed targets are marked `(installed)`. |
| `rustup target list --installed` | Lists only targets whose std artifacts are present locally. |
| `rustup target add <triple> [<triple> ...]` | Downloads and installs precompiled `libstd` / `libcore` / `liballoc` for each target. NEVER installs linker / libc / SDK. |
| `rustup target add --toolchain <name> <triple>` | Installs target std for a non-default toolchain (e.g. `nightly`, `1.85.0`). |
| `rustup target remove <triple>` | Removes the target's std artifacts. |
| `rustc --print target-list` | Prints every triple the current `rustc` supports (broader than `rustup target list`, includes Tier 3). |
| `rustc -vV` | Prints `host: <triple>` for the current toolchain ; useful to derive the host triple in scripts. |

The std artifacts are installed under `$RUSTUP_HOME/toolchains/<toolchain>/lib/rustlib/<triple>/`.

---

## cargo build with `--target`

Source : [cargo-commands][cargo-build].

| Flag / behaviour | Detail |
|------------------|--------|
| `--target <triple>` | Build for `<triple>` instead of host. Output under `target/<triple>/<profile>/`. |
| `--target <t1> --target <t2>` | Build for multiple targets in one invocation. Independent `target/<triple>/` dirs. |
| `--release` | Use the `release` profile. Recommended for distribution builds. |
| `--bin <name>` / `--lib` / `--example <name>` | Limit build to one artifact. |
| `--features ...` / `--no-default-features` | Same semantics as host build ; features are evaluated per-target. |
| `--config 'build.target = "<triple>"'` | Set the default target via CLI override instead of `.cargo/config.toml`. |
| Env `CARGO_BUILD_TARGET=<triple>` | Same effect as `[build] target = "..."` in `.cargo/config.toml`. |

`cargo run --target <triple>` only works when a `runner` is configured (see below) or when the host can execute the target (e.g. same triple).

---

## `.cargo/config.toml` : per-target keys

Source : [cargo-config-target][cargo-config-target].

### `[target.<triple>]` table

```toml
[target.x86_64-unknown-linux-musl]
linker = "musl-gcc"                       # Path / name of the linker to invoke.
runner = ["qemu-x86_64", "-L", "/usr/x86_64-linux-musl"]
rustflags = ["-C", "target-feature=+crt-static"]
rustdocflags = ["--default-theme=ayu"]
```

| Key | Type | Default | Env-var override |
|-----|------|---------|------------------|
| `linker` | string (program path) | none | `CARGO_TARGET_<TRIPLE>_LINKER` |
| `runner` | string OR array of strings | none | `CARGO_TARGET_<TRIPLE>_RUNNER` |
| `rustflags` | string OR array of strings | none | `CARGO_TARGET_<TRIPLE>_RUSTFLAGS` |
| `rustdocflags` | string OR array of strings | none | `CARGO_TARGET_<TRIPLE>_RUSTDOCFLAGS` |

NOTE : env-var triple names are uppercased and dashes become underscores : `aarch64-apple-darwin` -> `AARCH64_APPLE_DARWIN`.

### `[target.<cfg-expression>]` conditional table

```toml
[target.'cfg(all(target_arch = "arm", target_os = "none"))']
linker = "arm-none-eabi-gcc"
runner = "qemu-system-arm"
```

When a triple matches BOTH a `[target.<triple>]` block AND a `[target.<cfg>]` block, the explicit triple wins.

### `[build]` table relevant to cross builds

```toml
[build]
target = "x86_64-unknown-linux-musl"          # default target for bare `cargo build`
rustflags = ["-C", "link-arg=-fuse-ld=lld"]   # applied to every build
target-dir = "target"                         # output root (env: CARGO_TARGET_DIR)
```

| Key | Purpose |
|-----|---------|
| `build.target` | Default `--target` if none on CLI. Accepts a string or array. |
| `build.rustflags` | Flags applied across all targets. Combine with per-target via merge rules. |
| `build.target-dir` | Output directory (env `CARGO_TARGET_DIR` / `CARGO_BUILD_TARGET_DIR`). |

### Config file lookup order

Cargo merges, deepest-directory-first :

1. `<project>/.cargo/config.toml`
2. ancestors of `<project>` up to filesystem root
3. `$CARGO_HOME/config.toml` (default `~/.cargo/config.toml`)

Scalar conflicts : deeper wins. Array conflicts : merged, higher-precedence entries appended last.

---

## `cross` tool

Source : [cross-rs][cross].

### Installation

```bash
cargo install cross --git https://github.com/cross-rs/cross
```

Requires Docker or Podman with a recent build. `cross` pulls a per-target image from `ghcr.io/cross-rs/`.

### Basic invocation

`cross` is a drop-in for `cargo` :

```bash
cross build  --target aarch64-unknown-linux-gnu --release
cross test   --target armv7-unknown-linux-gnueabihf
cross run    --target x86_64-pc-windows-gnu
```

### `Cross.toml`

Project-local configuration ([cross-config][cross-config]) :

```toml
# Cross.toml
[build]
default-target = "aarch64-unknown-linux-gnu"

[build.env]
passthrough = [                      # env vars forwarded into the container
    "RUST_LOG",
    "CARGO_NET_GIT_FETCH_WITH_CLI",
]
volumes = ["/home/user/.cache:/host-cache"]   # extra mounts

[target.aarch64-unknown-linux-gnu]
image = "ghcr.io/cross-rs/aarch64-unknown-linux-gnu:0.2.5"

[target.aarch64-unknown-linux-gnu.env]
passthrough = ["CC_aarch64_unknown_linux_gnu"]
```

### Limitations

| Target family | Works with `cross`? |
|---------------|---------------------|
| `*-unknown-linux-gnu` | yes |
| `*-unknown-linux-musl` | yes |
| `*-pc-windows-gnu` | yes |
| `*-pc-windows-msvc` | no (MSVC SDK is non-redistributable) |
| `*-apple-darwin` | no (Apple SDK is non-redistributable) |
| `*-apple-ios` | no |
| `wasm32-*` | yes, but `cargo` directly is simpler since no host toolchain is needed |
| `*-android*` | yes |
| Bare-metal (`*-none-*`) | partial ; community images for popular cores |

---

## cfg keys

Source : [reference-cfg][ref-cfg]. All keys are evaluated against the current target at compile time.

### Boolean keys (set or unset)

| Key | True when |
|-----|-----------|
| `unix` | `target_family = "unix"` |
| `windows` | `target_family = "windows"` |
| `test` | building under `cargo test` / `cargo bench` |
| `debug_assertions` | profile has `debug-assertions = true` (default in dev) |
| `proc_macro` | crate is a procedural macro |
| `doc` | building documentation via `rustdoc` |
| `doctest` | building doctests |
| `bootstrap` | building stage0 of rustc (internal) |

### Key-value keys

| Key | Possible values |
|-----|-----------------|
| `target_os` | `linux`, `macos`, `windows`, `android`, `ios`, `freebsd`, `dragonfly`, `netbsd`, `openbsd`, `solaris`, `illumos`, `haiku`, `redox`, `fuchsia`, `vxworks`, `wasi`, `emscripten`, `hermit`, `none` |
| `target_arch` | `x86_64`, `aarch64`, `arm`, `x86`, `mips`, `mips64`, `powerpc`, `powerpc64`, `riscv32`, `riscv64`, `s390x`, `sparc64`, `wasm32`, `wasm64`, `nvptx64`, `xtensa`, `loongarch64`, ... |
| `target_family` | `unix`, `windows`, `wasm` (one or more values per target) |
| `target_env` | `gnu`, `msvc`, `musl`, `sgx`, `uclibc`, `newlib`, empty string |
| `target_endian` | `little`, `big` |
| `target_pointer_width` | `"16"`, `"32"`, `"64"` (note : string, not integer) |
| `target_vendor` | `unknown`, `apple`, `pc`, `fortanix`, `nvidia`, ... |
| `target_abi` | `eabi`, `eabihf`, `softfloat`, ... ; empty on most targets |
| `target_feature` | enabled CPU/runtime features, quoted strings : `"sse2"`, `"avx2"`, `"neon"`, `"sve"`, `"crt-static"`, `"atomics"`, `"bulk-memory"`, `"simd128"`, ... |
| `target_has_atomic` | atomic widths : `"8"`, `"16"`, `"32"`, `"64"`, `"128"`, `"ptr"` |
| `panic` | `"unwind"`, `"abort"` |
| `feature` | the user's Cargo `[features]` enabled in this build |

### Boolean composition

```rust
#[cfg(all(unix, target_arch = "x86_64"))]
#[cfg(any(target_os = "linux", target_os = "macos"))]
#[cfg(not(target_os = "windows"))]
```

### `cfg_attr` syntax

```rust
#[cfg_attr(<predicate>, <attr1>, <attr2>, ...)]
```

When the predicate is true, the item is rewritten with `#[<attr1>] #[<attr2>] ...`. Otherwise no attribute is emitted. The attributes may be any valid item-level attributes (`repr`, `derive`, `inline`, `link`, `no_mangle`, etc.).

```rust
#[cfg_attr(target_os = "linux", link(name = "c"))]
#[cfg_attr(target_os = "macos", link(name = "System"))]
extern "C" {
    fn libc_entry();
}
```

### Runtime `cfg!(...)` macro

```rust
let arch = if cfg!(target_arch = "x86_64") { "x64" }
           else if cfg!(target_arch = "aarch64") { "arm64" }
           else { "other" };
```

`cfg!(...)` returns a `bool` constant resolved at compile time, but BOTH arms of any `if cfg!(...) { ... } else { ... }` must type-check on every target. For mutually exclusive bodies, use `#[cfg(...)]` on items.

### Custom cfgs via build script

```rust
// build.rs
fn main() {
    println!("cargo::rustc-cfg=my_custom_cfg");
    println!("cargo::rustc-check-cfg=cfg(my_custom_cfg)");
}
```

Then in source code : `#[cfg(my_custom_cfg)]`. Cargo 1.80+ requires the `cargo::rustc-check-cfg` declaration ; see [[rust-impl-build-scripts]].

---

## Environment variables for cross-compile

| Variable | Purpose |
|----------|---------|
| `CARGO_BUILD_TARGET` | Default `--target`. |
| `CARGO_TARGET_<TRIPLE>_LINKER` | Linker for one target. |
| `CARGO_TARGET_<TRIPLE>_RUNNER` | Runner for one target. |
| `CARGO_TARGET_<TRIPLE>_RUSTFLAGS` | Per-target rustflags. |
| `RUSTFLAGS` | Global rustflags (applies to every target, including host). |
| `CC_<triple>` / `CXX_<triple>` / `AR_<triple>` | Per-target C/C++/archiver used by `cc-rs` (`build.rs` C deps). |
| `PKG_CONFIG_PATH` | Override pkg-config search path for cross sysroot. |
| `PKG_CONFIG_ALLOW_CROSS=1` | Permit `pkg-config` to return cross-target metadata. |
| `RUSTUP_TOOLCHAIN` | Force a specific toolchain for the invocation. |

NEVER set both `[build] rustflags` in `.cargo/config.toml` AND env `RUSTFLAGS` ; the env var fully replaces the config value rather than merging.

---

[rustup-cross]: https://rust-lang.github.io/rustup/cross-compilation.html
[cargo-build]: https://doc.rust-lang.org/cargo/commands/cargo-build.html
[cargo-config-target]: https://doc.rust-lang.org/cargo/reference/config.html#target
[cross]: https://github.com/cross-rs/cross
[cross-config]: https://github.com/cross-rs/cross/wiki/Configuration
[ref-cfg]: https://doc.rust-lang.org/reference/conditional-compilation.html
