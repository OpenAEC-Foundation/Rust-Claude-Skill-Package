# build.rs : anti-patterns

Each entry : symptom you observe, the broken pattern, why it breaks, the fix.

Source of record : [Cargo build-scripts reference][cargo-build]. Last verified : 2026-05-19.

---

## AP-1 : missing `rerun-if-changed` on a file the script reads

**Symptom**

> "I edited `data/schema.json`, ran `cargo build`, nothing rebuilt. Touching a file in `src/` triggers a rebuild but my generated code keeps using the OLD schema."

**Broken**

```rust
fn main() {
    // Only watches build.rs, NOT schema.json.
    println!("cargo::rerun-if-changed=build.rs");

    let schema = std::fs::read_to_string("data/schema.json").unwrap();
    /* generate code from schema ... */
}
```

**Why it breaks**

Once a script prints ANY `rerun-if-*` directive, Cargo replaces the default "rerun on any package change" with the explicit list. Files NOT on that list are invisible to the change-detection. Editing `data/schema.json` therefore does NOT retrigger the script, and the generated artifact in `OUT_DIR` is reused stale.

**Fix**

ALWAYS list every input the script reads :

```rust
println!("cargo::rerun-if-changed=build.rs");
println!("cargo::rerun-if-changed=data/schema.json");
```

For tools that pull in transitive files (bindgen, glob walks), use the tool's callback / hook to emit the lines automatically (`bindgen::CargoCallbacks::new()`).

---

## AP-2 : writing generated code into `src/`

**Symptom**

> "`git status` keeps showing `src/generated.rs` as modified. `cargo publish` complains about a dirty working tree."

**Broken**

```rust
fn main() {
    let code = generate_rust_code();
    std::fs::write("src/generated.rs", code).unwrap();   // wrong dir
}
```

```rust
// src/lib.rs
mod generated;
```

**Why it breaks**

- The crate source tree is not the right place for build outputs : `cargo publish` may run in a read-only checkout, `cargo clean` does not clean it, and every build produces a spurious git diff.
- Two parallel `cargo build` invocations on the same checkout race on the file.
- When you change `build.rs` to produce different code, the stale `src/generated.rs` lingers until you delete it by hand.

**Fix**

Always write under `$OUT_DIR` and `include!` from there :

```rust
let out_dir = std::env::var_os("OUT_DIR").unwrap();
let path    = std::path::PathBuf::from(out_dir).join("generated.rs");
std::fs::write(path, code).unwrap();
```

```rust
// src/lib.rs
include!(concat!(env!("OUT_DIR"), "/generated.rs"));
```

`OUT_DIR` is per-target, ephemeral, and cleaned by `cargo clean`. The crate stays publishable and reproducible.

---

## AP-3 : forgetting `rerun-if-env-changed` for env-driven configuration

**Symptom**

> "I set `MYCRATE_DEBUG=1`, ran `cargo build`, no change. Unset it, ran again, still the same binary."

**Broken**

```rust
fn main() {
    println!("cargo::rerun-if-changed=build.rs");

    if std::env::var("MYCRATE_DEBUG").is_ok() {
        println!("cargo::rustc-cfg=mycrate_debug");
    }
}
```

**Why it breaks**

Cargo cannot guess which env vars your script reads. Without `cargo::rerun-if-env-changed=MYCRATE_DEBUG`, the script's previous output is cached and reused even when the env var flipped.

**Fix**

```rust
println!("cargo::rerun-if-env-changed=MYCRATE_DEBUG");
```

ALWAYS pair every `env::var("X")` inside `build.rs` with a `cargo::rerun-if-env-changed=X` directive, including indirect reads (e.g. a helper crate that probes `PKG_CONFIG_PATH` should declare it on your behalf, or you do it manually if it does not).

---

## AP-4 : using `eprintln!` to surface advice

**Symptom**

> "I print warnings with `eprintln!` in `build.rs` but users never see them. With `-vv` they appear, otherwise nothing."

**Broken**

```rust
fn main() {
    if optional_lib_missing() {
        eprintln!("warning: optional libfoo not found, falling back to slow path");
    }
}
```

**Why it breaks**

Cargo captures stderr to `target/<profile>/build/<pkg>-<hash>/stderr` and only displays it on script failure or `-vv`. Normal `cargo build` shows nothing.

**Fix**

Use the `warning` directive on stdout :

```rust
println!("cargo::warning=optional libfoo not found, falling back to slow path");
```

Note : Cargo only shows `cargo::warning=` for **path / git dependencies** by default. For crates-io packages the warning is suppressed unless `-vv` is passed. If you need a guaranteed visible signal on a published crate, use `cargo::error=...` (Rust 1.84+) and fail the build outright, or emit a clear `compile_error!` inside the generated code.

NEVER use `panic!` or `process::exit(1)` to surface non-fatal advice : both abort the build, and the panic backtrace is noise compared to a clean `cargo::error=` line.

---

## AP-5 : absolute paths in `rustc-link-search`

**Symptom**

> "My crate builds on my machine. On CI / on a teammate's box: `error: linking with cc failed: ld: library not found for -lfoo`."

**Broken**

```rust
fn main() {
    println!("cargo::rustc-link-search=native=/Users/freek/.local/lib");
    println!("cargo::rustc-link-lib=foo");
}
```

**Why it breaks**

The absolute path encodes one developer's filesystem layout. Different OS, different home dir, different package manager prefix, all fail.

**Fix**

- Use `pkg-config` (Unix) or `vcpkg` (Windows) to discover the prefix at build time. Both crates emit the correct `rustc-link-search` / `rustc-link-lib` lines automatically.
- For vendored libraries, link against artifacts in `OUT_DIR` (where `cc::Build::compile` puts its archives).
- Accept an env var `MYLIB_PREFIX` (with matching `rerun-if-env-changed`) as a manual override.

```rust
let lib = pkg_config::Config::new()
    .atleast_version("1.2")
    .probe("foo")
    .expect("libfoo not found");
// pkg-config already emitted the rustc-link-* lines.
```

---

## AP-6 : `rustc-cfg` without `rustc-check-cfg` (Rust 1.80+)

**Symptom**

> "Build prints `warning: unexpected cfg condition name 'has_simd'` on every compile. With `RUSTFLAGS='-Dwarnings'` the build fails."

**Broken**

```rust
fn main() {
    println!("cargo::rustc-cfg=has_simd");
}
```

```rust
#[cfg(has_simd)]
fn fast_path() {}
```

**Why it breaks**

Rust 1.80 stabilised the `--check-cfg` lint, which flags unknown `cfg(...)` names by default. Without a matching `cargo::rustc-check-cfg=cfg(has_simd)`, the compiler considers `has_simd` an unexpected cfg and warns. Crates that compile with `#![deny(warnings)]` or `RUSTFLAGS='-Dwarnings'` then fail.

**Fix**

ALWAYS register every cfg you may set :

```rust
println!("cargo::rustc-check-cfg=cfg(has_simd)");
if /* probe ... */ {
    println!("cargo::rustc-cfg=has_simd");
}
```

For cfgs with values, register the closed set : `cargo::rustc-check-cfg=cfg(api_level, values("v1", "v2"))`.

---

## AP-7 : `cfg!(target_os = ...)` macro inside `build.rs`

**Symptom**

> "Cross-compiling from x86_64-linux to aarch64-android, my build script's `cfg!(target_os = "android")` branch never runs."

**Broken**

```rust
fn main() {
    if cfg!(target_os = "android") {
        // ... never reached during cross-build ...
        println!("cargo::rustc-link-lib=log");
    }
}
```

**Why it breaks**

`cfg!` is evaluated at the compile time of the binary it appears in. The build script itself runs on the **HOST**, so its `cfg!(target_os = ...)` reflects the HOST's `target_os`, not the crate's target.

**Fix**

Read the target via the `CARGO_CFG_*` env vars Cargo sets specifically for build scripts :

```rust
fn main() {
    let target_os = std::env::var("CARGO_CFG_TARGET_OS").unwrap();
    if target_os == "android" {
        println!("cargo::rustc-link-lib=log");
    }
}
```

The same applies to `TARGET_ARCH`, `TARGET_ENV`, `TARGET_FAMILY`, `TARGET_POINTER_WIDTH`, `TARGET_ENDIAN`, etc. See [[rust-impl-cross-compile]] for the full cross-compilation discussion.

---

## AP-8 : raw stdout `println!` without `cargo::` prefix

**Symptom**

> "I added `println!(\"linking against foo\");` for debugging. Now Cargo prints `warning: unused manifest key` or my linker line never appears."

**Broken**

```rust
fn main() {
    println!("linking against foo");          // ignored / treated as comment
    println!("cargo:rustc-link-lib=foo");
}
```

**Why it breaks**

Cargo only parses stdout lines starting with `cargo:` or `cargo::`. Other lines are discarded silently. If you accidentally type `cargo:rustc-linklib=foo` (missing hyphen) or `cargo;rustc-link-lib=foo` (semicolon instead of colon), the directive is treated as a comment and the link silently fails.

**Fix**

- Use `cargo::warning=...` for diagnostic output.
- Pipe debug data to stderr with `eprintln!` (it lands in the build script's stderr capture file).
- Lint your script : `cargo build -vv 2>&1 | grep -E '^\[.*\] cargo:'` shows what Cargo actually parsed.

---

## AP-9 : running long / network-bound tools in build.rs without caching

**Symptom**

> "Every CI run downloads the same 50 MB schema bundle. Builds take 90 s where they should take 5 s."

**Broken**

```rust
fn main() {
    let resp = reqwest::blocking::get("https://example.com/schema.bin").unwrap();
    std::fs::write("data/schema.bin", resp.bytes().unwrap()).unwrap();
    /* parse + generate ... */
}
```

**Why it breaks**

- Network access from `build.rs` is unreviewable, non-deterministic, and forbidden by some sandboxes (Bazel, Nix).
- `cargo publish` ships build scripts to crates.io; running `reqwest` for every downstream user is hostile.
- Without explicit caching, every clean build pays the full cost.

**Fix**

- Vendor the resource into the source tree and add it to `package.include`.
- If a download is unavoidable, gate it behind an env var (`FETCH_SCHEMA=1`), default to a checked-in cached copy, and add `cargo::rerun-if-changed=data/schema.bin`.
- For large generated artifacts, prefer a separate code-generator binary in a workspace tool crate run by humans, with the output checked in.

---

## AP-10 : linking a `dylib` without thinking about runtime resolution

**Symptom**

> "Cargo build succeeds. Running the binary on another machine : `error while loading shared libraries: libfoo.so.1: cannot open shared object file`."

**Broken**

```rust
println!("cargo::rustc-link-search=native=/opt/foo/lib");
println!("cargo::rustc-link-lib=foo");        // implicit dylib
```

**Why it breaks**

Linking a dynamic library only resolves the symbol at build time. At runtime the dynamic linker uses `LD_LIBRARY_PATH` (Linux), `DYLD_LIBRARY_PATH` (macOS), or the system `PATH` (Windows). Without an embedded `rpath` or a system-wide install, the binary fails to start outside the build host.

**Fix**

- For applications: embed an `rpath` via a linker arg, e.g. `println!("cargo::rustc-link-arg=-Wl,-rpath,$ORIGIN");` (Linux) so the binary looks next to itself first.
- For libraries: prefer `static=foo` linking when the upstream license allows it.
- Document the runtime requirement explicitly in `README.md` if you ship a dynamic dependency.
- Consider `pkg-config --static` mode when you know you want static.

---

## Negative checklist for code review

When reviewing a `build.rs` PR, reject if any of these are present :

1. A `std::fs::read*` / `File::open` whose path is NOT in a `cargo::rerun-if-changed`.
2. A `std::env::var` whose name is NOT in a `cargo::rerun-if-env-changed`.
3. Any file write into a path that is not derived from `$OUT_DIR`.
4. Any `eprintln!` intended as user-facing advice (use `cargo::warning=` instead).
5. A `cargo::rustc-cfg=KEY` without a matching `cargo::rustc-check-cfg=cfg(KEY)`.
6. Any use of `cfg!(target_os = ...)` / `cfg!(target_arch = ...)` (use `CARGO_CFG_TARGET_*` env vars).
7. Any absolute path in `rustc-link-search`.
8. Any network call without an explicit opt-in env var + fallback.
9. A `dylib` link without a documented runtime-resolution story.
10. A `println!` without `cargo:` / `cargo::` prefix that was meant to be a directive.

[cargo-build]: https://doc.rust-lang.org/cargo/reference/build-scripts.html
