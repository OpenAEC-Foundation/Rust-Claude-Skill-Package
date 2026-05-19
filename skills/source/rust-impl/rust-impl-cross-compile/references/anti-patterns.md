# Cross-compile : anti-patterns

Real failure modes when cross-compiling Rust. Each entry : the bad pattern, why it fails, the fix.

---

## 1. Building for `--target` without `rustup target add`

**Bad** :

```bash
$ cargo build --target x86_64-unknown-linux-musl
error[E0463]: can't find crate for `core`
  = note: the `x86_64-unknown-linux-musl` target may not be installed
  = help: consider downloading the target with `rustup target add x86_64-unknown-linux-musl`
```

**Why it fails** : `rustup target add` is the ONLY way to install precompiled `libcore`, `libstd`, `liballoc` for a non-host target ([rustup-cross]). `cargo` does not auto-install targets. Without those artifacts, `rustc` cannot satisfy the standard-library imports your crate (or its dependencies) need.

**Fix** :

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --target x86_64-unknown-linux-musl
```

ALWAYS verify with `rustup target list --installed` before the first `cargo build --target`. In CI, run `rustup target add` as a separate step so a missing target shows up explicitly.

---

## 2. Picking `*-musl` when `*-gnu` would do

**Bad** : defaulting every Linux build to `x86_64-unknown-linux-musl` to "be safe".

**Why it fails** : `*-musl` produces a fully static binary, which sounds attractive but :

- Binaries are larger (musl libc statically embedded ; common 1 to 3 MB overhead).
- `getaddrinfo` is single-threaded under musl ; concurrent DNS lookups serialise.
- Older musl versions have malloc that is much slower than glibc's `tcmalloc` / `ptmalloc`.
- `dlopen` has historic quirks. Loading `*.so` plugins at runtime is fragile under musl.
- Some C deps require glibc-specific `__libc_*` symbols that musl does not provide.

**Fix** : pick by deployment :

| Use case | Target |
|----------|--------|
| Deploying inside `FROM scratch` Docker image | `*-musl` |
| Producing a single static binary for unknown Linux distros | `*-musl` |
| Standard Linux server, Debian/Ubuntu/RHEL/Alpine with glibc-compatibility layer | `*-gnu` |
| Multi-threaded service doing heavy DNS / sync allocation | `*-gnu` |
| Loading native shared libraries at runtime | `*-gnu` |

NEVER pick `*-musl` purely because static binaries "feel cleaner" ; weigh runtime cost.

---

## 3. `wasm32-unknown-unknown` for a workload that needs WASI

**Bad** :

```bash
rustup target add wasm32-unknown-unknown
cargo build --target wasm32-unknown-unknown
# Then trying to read a file:
let data = std::fs::read("input.txt")?;     // panics / errors at runtime
```

**Why it fails** : `wasm32-unknown-unknown` has NO operating-system shims. `std::fs`, `std::env`, `std::time::SystemTime::now`, `std::process`, all either fail or are unimplemented. The target is intended for browser-only or pure-compute use cases.

**Fix** : use `wasm32-wasip1` (or `wasm32-wasip2`) for any WASI runtime (`wasmtime`, `wasmer`, server-side WASM) :

```bash
rustup target add wasm32-wasip1
cargo build --target wasm32-wasip1
wasmtime target/wasm32-wasip1/release/myapp.wasm --dir=.
```

ALWAYS use `wasm32-wasip1` for `std::fs` / `std::env` / `std::time` workloads. NEVER assume `wasm32-unknown-unknown` will gain WASI shims at runtime ; the target is permanently OS-free.

NOTE : `wasm32-wasi` is the deprecated alias for `wasm32-wasip1` (rename happened in Rust 1.81). Update CI scripts when you upgrade Rust.

---

## 4. Hard-coding linker path in `build.rs` instead of `.cargo/config.toml`

**Bad** :

```rust
// build.rs
fn main() {
    println!("cargo::rustc-linker=/usr/bin/aarch64-linux-gnu-gcc");
}
```

**Why it fails** :

- `cargo::rustc-linker=` is not a real directive ; `cargo` ignores unknown directives silently (or warns since 1.80).
- Even with `cargo::rustc-link-arg=...` workarounds, hardcoding `/usr/bin/...` breaks on every machine where the linker lives elsewhere (macOS Homebrew, Nix store, Windows).
- The setting is invisible to anyone reading `Cargo.toml` ; only opening `build.rs` reveals it.

**Fix** : declare the linker in `.cargo/config.toml`, which is the documented surface ([cargo-config-target]) :

```toml
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"
```

Or override per-environment via `CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_LINKER=...`. NEVER bake absolute paths into `build.rs` or `Cargo.toml`.

---

## 5. Conditional attribute without `cfg_attr`

**Bad** :

```rust
#[cfg(target_os = "linux")]
#[repr(C)]
pub struct Header { ... }

#[cfg(not(target_os = "linux"))]
pub struct Header { ... }                    // duplicated body, drifts apart
```

**Why it fails** :

- The struct body is duplicated ; field additions must be made twice and easily drift.
- `#[cfg(...)]` on the item gates the entire item, so reviewers cannot tell at a glance that only the attribute differs.
- Compile time grows : the duplicate item is parsed twice.

**Fix** : `cfg_attr` emits an attribute selectively while the item itself stays single-source :

```rust
#[cfg_attr(target_os = "linux", repr(C))]
pub struct Header { ... }
```

When more than one attribute is conditional :

```rust
#[cfg_attr(target_os = "windows", repr(C), repr(packed))]
pub struct Header { ... }
```

ALWAYS use `cfg_attr` for "this attribute applies on target X only". RESERVE full-item `#[cfg(...)]` for cases where the item body actually differs.

---

## 6. Mixing `[build] rustflags` and env `RUSTFLAGS`

**Bad** :

```toml
# .cargo/config.toml
[build]
rustflags = ["-C", "target-cpu=native"]
```

```bash
$ RUSTFLAGS="-D warnings" cargo build --target ...
# target-cpu=native is silently dropped !
```

**Why it fails** : `RUSTFLAGS` env var fully REPLACES `[build] rustflags` (and `[target.<triple>] rustflags`). It does not merge. The replacement is documented but easy to forget, leading to surprising regressions in CI where one job sets `RUSTFLAGS` for an unrelated reason.

**Fix** : pick one mechanism per environment.

- For per-target flags : `[target.<triple>] rustflags = [...]` (no env var).
- For global flags : env `RUSTFLAGS`, with all required flags in one string.
- In CI : avoid `RUSTFLAGS` and put everything in `.cargo/config.toml` so the configuration is reviewable in PR diffs.

NEVER assume the env var appends ; verify with `cargo build -v 2>&1 | grep rustc` and inspect the actual command line.

---

## 7. Not testing conditional code paths on the actual target

**Bad** :

```rust
#[cfg(target_os = "windows")]
fn save_settings(path: &Path) -> io::Result<()> {
    // Untested code that compiles only on Windows.
    write_with_windows_acl(path)
}
```

CI matrix runs only `ubuntu-latest`. The Windows path compiles in the workspace tests by accident (no Windows-specific imports) but is never executed.

**Why it fails** : `cfg`-gated code is invisible to the type checker on other targets. Even `cargo check` on Linux does not compile the Windows arm. A typo / API misuse in `write_with_windows_acl` only surfaces on a Windows host, often after release.

**Fix** :

- Use `cargo check --target x86_64-pc-windows-gnu` (with the target installed) to at least type-check the Windows path from Linux CI.
- Add a CI matrix job per target you ship for.
- For runtime branches : use `cfg!(target_os = "windows")` (which type-checks both arms on every target) instead of `#[cfg(target_os = "windows")]` when feasible, accepting the cost of slightly bigger binary.
- Build a `cross test` step in CI for emulator-supported targets (`aarch64-unknown-linux-gnu` via `qemu-aarch64`).

ALWAYS test conditional code paths under their real target before claiming cross-platform support.

---

## 8. Forgetting that `target_pointer_width` is a string

**Bad** :

```rust
#[cfg(target_pointer_width = 64)]            // ERROR : expected string literal
fn only_on_64bit() {}
```

**Why it fails** : `target_pointer_width` values are quoted strings (`"16"`, `"32"`, `"64"`), not integers. The cfg parser rejects bare integers.

**Fix** :

```rust
#[cfg(target_pointer_width = "64")]
fn only_on_64bit() {}
```

Same caveat for `target_has_atomic = "64"`, `feature = "..."`, and every other key-value cfg : the value is ALWAYS a string literal.

---

## 9. Using `cross` for `*-apple-darwin` from a non-macOS host

**Bad** :

```bash
$ cross build --target aarch64-apple-darwin
error: image ghcr.io/cross-rs/aarch64-apple-darwin not found
```

**Why it fails** : Apple's SDK and code-signing tools are non-redistributable under macOS EULA. No Docker image legally bundles them, so `cross` does not provide an `*-apple-darwin` image. Workarounds with `osxcross` exist but require the user to source an Xcode `.xip` themselves and accept Apple's terms.

**Fix** :

- Build `*-apple-darwin` on macOS hardware (local mac, mac CI runner, MacStadium).
- GitHub Actions provides `macos-latest` runners free for public repos ; use a matrix job that runs the macOS slice there.
- For a portable universal binary, build both `x86_64-apple-darwin` and `aarch64-apple-darwin` on a mac and combine with `lipo`.

NEVER ship Apple-targeted builds from a Linux-only pipeline without explicit `osxcross` setup and Apple-license compliance.

---

## 10. Pinning `[build] target` in a library crate

**Bad** :

```toml
# In a library crate's .cargo/config.toml
[build]
target = "x86_64-unknown-linux-musl"
```

**Why it fails** : `.cargo/config.toml` is honored for any `cargo` invocation that runs in this directory or a sub-directory. Downstream users who depend on this crate as a path / git dependency inherit the setting and find their builds suddenly producing musl artifacts. Worse, if they have no musl target installed, the build fails for an unrelated reason.

**Fix** :

- ONLY pin `[build] target` in BINARY crates (where the produced artifact's target is fixed).
- For LIBRARIES, leave the target host-default. Users pick their own.
- If a library MUST be built for a specific target during its own tests, use a CI script that passes `--target` explicitly rather than committing the pin.

ALWAYS keep library crates target-agnostic. NEVER ship `.cargo/config.toml` in a published library tarball that forces a target on the consumer.

---

[rustup-cross]: https://rust-lang.github.io/rustup/cross-compilation.html
[cargo-config-target]: https://doc.rust-lang.org/cargo/reference/config.html#target
