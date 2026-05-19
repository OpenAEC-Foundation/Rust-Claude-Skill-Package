# build.rs : full directive + environment reference

Source of record : [Cargo build-scripts reference][cargo-build]. Last verified : 2026-05-19.

This file lists every `cargo::` directive, every environment variable Cargo sets when running `build.rs`, the `links` manifest key, and the override mechanism. The skill's main `SKILL.md` covers the load-bearing subset.

---

## 1. Syntax of the directive stream

A build script communicates with Cargo via lines printed to **stdout** in one of two equivalent forms :

```
cargo::KEY=VALUE     # modern form, stabilised in Rust 1.77
cargo:KEY=VALUE      # legacy form, still accepted
```

Rules :

- One directive per line.
- Lines that do not start with `cargo:` or `cargo::` are silently ignored. ALWAYS prefix every meaningful instruction; treat stdout as a discriminated channel, not a log.
- Stderr is captured to `target/<profile>/build/<pkg>-<hash>/stderr` and is shown to the user only when the script exits non-zero or when `cargo build -vv` is used. NEVER use `eprintln!` to surface advice to the user in normal builds.
- A non-zero exit aborts the build and prints the captured stdout / stderr.
- Order matters for some directives (e.g. `rustc-link-arg`, `rustc-link-lib`, `rustc-link-search`) because Cargo passes them to `rustc` in the same order, and `rustc` passes them to the linker in the same order. Link order in turn matters on Unix linkers (left-to-right symbol resolution).

---

## 2. Re-run control

| Directive | Meaning |
|-----------|---------|
| `cargo::rerun-if-changed=PATH` | Watch a file or directory. If the mtime (or, on filesystems with finer granularity, content) changes, re-run `build.rs`. Directories are watched non-recursively unless they are also a Cargo package member, in which case Cargo descends. |
| `cargo::rerun-if-env-changed=NAME` | Watch an environment variable. If `NAME`'s value differs from the previous run, re-run `build.rs`. |

**Default behaviour** : if a script prints **no** `rerun-if-*` lines, Cargo re-runs it whenever ANY file in the package changes (broad default). As soon as a script prints any `rerun-if-changed` or `rerun-if-env-changed`, that default is replaced by the explicit set : Cargo only re-runs on what you listed.

Practical consequences :

- Printing exactly `cargo::rerun-if-changed=build.rs` is the canonical way to say "this script depends on nothing else; re-run only when I edit the script itself".
- Adding the first `rerun-if-changed` and forgetting another input is the most common source of stale builds. ALWAYS audit `fs::read_to_string`, `File::open`, `Command::new(...)` arguments, and env var reads for matching directives.

---

## 3. Compile-time configuration

| Directive | Effect |
|-----------|--------|
| `cargo::rustc-cfg=KEY` | Enables `#[cfg(KEY)]` in the crate. |
| `cargo::rustc-cfg=KEY="VALUE"` | Enables `#[cfg(KEY = "VALUE")]`. Value is a string only. |
| `cargo::rustc-check-cfg=cfg(KEY)` | Registers `KEY` so the `unexpected_cfgs` lint does not fire on `#[cfg(KEY)]` (Rust 1.80+). |
| `cargo::rustc-check-cfg=cfg(KEY, values("a", "b"))` | Registers a `KEY` with a closed set of allowed values. Use when `KEY` is intended to take a discrete value. |
| `cargo::rustc-env=NAME=VALUE` | Sets a build-time env var visible to the crate via the `env!` and `option_env!` macros. NAME may be any UTF-8 string without `=`. |

Notes :

- `rustc-cfg` flags propagate ONLY to the crate that owns the build script, not to its dependents.
- `rustc-env` similarly only affects the owning crate. Use the `DEP_<LINKS>_<KEY>` mechanism (below) to pass values to dependents.
- `rustc-check-cfg` is purely a lint hint; it has no runtime or semantic effect.

---

## 4. Linking

| Directive | Effect |
|-----------|--------|
| `cargo::rustc-link-lib=[KIND[:MODIFIERS]=]NAME` | Link the native library `NAME`. |
| `cargo::rustc-link-search=[KIND=]PATH` | Add `PATH` to rustc's library search list. |
| `cargo::rustc-link-arg=ARG` | Append a raw linker flag to all linkable targets. |
| `cargo::rustc-link-arg-bins=ARG` | Same, binaries only. |
| `cargo::rustc-link-arg-bin=NAME=ARG` | Same, named binary only. |
| `cargo::rustc-link-arg-tests=ARG` | Same, test binaries only. |
| `cargo::rustc-link-arg-examples=ARG` | Same, examples only. |
| `cargo::rustc-link-arg-benches=ARG` | Same, benchmarks only. |
| `cargo::rustc-link-arg-cdylib=ARG` | Same, `cdylib` libraries only. |
| `cargo::rustc-flags=-l NAME -L PATH` | Convenience for the above two; ONLY accepts `-l` and `-L` flags. |

Allowed `KIND` for `rustc-link-lib` : `static`, `dylib` (default), `framework` (macOS only). With modifiers (Rust 1.61+): `static:+bundle`, `static:-bundle`, `dylib:+verbatim`, etc.

Allowed `KIND` for `rustc-link-search` : `native`, `framework`, `all`, `dependency`, `crate`.

---

## 5. Diagnostics

| Directive | Effect |
|-----------|--------|
| `cargo::warning=MESSAGE` | Non-fatal warning. Cargo prints these for **path / git dependencies** in normal output, and for ALL packages under `cargo build -vv`. Crates-io dependencies suppress these in normal mode by design. |
| `cargo::error=MESSAGE` | Hard error, fails the build. Stabilised in Rust 1.84. |

---

## 6. Metadata (`cargo::metadata=K=V`)

| Directive | Effect |
|-----------|--------|
| `cargo::metadata=KEY=VALUE` | Publish a key/value pair from this build script to dependent crates. The value is exposed to the dependent's `build.rs` as the env var `DEP_<LINKS>_<KEY>` (uppercased, with `-` and `.` replaced by `_`), where `<LINKS>` is the upper-cased value of the `links` key in this crate's `[package]`. |

A package may declare `links = "<name>"` in `[package]` to make this metadata channel addressable. Cargo enforces at most one package per `links` value in the entire dependency graph.

---

## 7. Inputs : the environment variables Cargo sets

When `build.rs` runs, Cargo sets the following (selection of the most-used) :

| Variable | Meaning |
|----------|---------|
| `CARGO` | Path to the Cargo binary. |
| `CARGO_MANIFEST_DIR` | Absolute path to the crate root (where `Cargo.toml` lives). |
| `CARGO_PKG_VERSION`, `CARGO_PKG_NAME`, `CARGO_PKG_AUTHORS`, `CARGO_PKG_DESCRIPTION`, `CARGO_PKG_HOMEPAGE`, `CARGO_PKG_REPOSITORY`, `CARGO_PKG_LICENSE`, `CARGO_PKG_LICENSE_FILE`, `CARGO_PKG_RUST_VERSION` | Mirror of `[package]` fields. |
| `OUT_DIR` | Per-target dir for generated files. Persists across rebuilds; Cargo does NOT clean it. |
| `TARGET` | Target triple being built FOR (e.g. `x86_64-unknown-linux-gnu`). |
| `HOST` | Host triple (machine running Cargo). Different from `TARGET` when cross-compiling. |
| `NUM_JOBS` | Parallelism level. |
| `OPT_LEVEL`, `DEBUG`, `PROFILE` | Profile values. |
| `RUSTC`, `RUSTDOC`, `RUSTC_LINKER`, `RUSTC_WORKSPACE_WRAPPER`, `RUSTC_WRAPPER` | Tool paths. |
| `CARGO_CFG_TARGET_OS` | The target's `target_os` (e.g. `linux`, `macos`, `windows`). |
| `CARGO_CFG_TARGET_ARCH` | E.g. `x86_64`, `aarch64`, `wasm32`. |
| `CARGO_CFG_TARGET_ENV` | E.g. `gnu`, `musl`, `msvc`. |
| `CARGO_CFG_TARGET_FAMILY` | E.g. `unix`, `windows`, comma-separated for multi-family targets. |
| `CARGO_CFG_TARGET_POINTER_WIDTH` | `16`, `32`, `64`. |
| `CARGO_CFG_TARGET_ENDIAN` | `little` or `big`. |
| `CARGO_CFG_TARGET_FEATURE` | Comma-separated list of target features. |
| `CARGO_CFG_UNIX`, `CARGO_CFG_WINDOWS` | Set when the corresponding family applies. |
| `CARGO_FEATURE_<NAME>` | Set to `1` when feature `<name>` is enabled. `-` is replaced with `_` and the name is upper-cased. |
| `DEP_<LINKS>_<KEY>` | Metadata received from a build-dependency of THIS crate that declared `links = "<x>"` and emitted `cargo::metadata=KEY=VALUE`. |

Reading the target via `env::var("CARGO_CFG_TARGET_OS")` rather than the `cfg!` macro is essential under cross-compilation : `cfg!(target_os = ...)` resolves to the HOST inside `build.rs`, which is wrong.

---

## 8. The `links` manifest key

```toml
[package]
links = "foo"
```

Semantics :

- Declares this crate as the unique owner of native library `foo` in the dependency graph.
- Cargo's resolver rejects a graph that contains two crates with `links = "foo"`.
- The package MUST have a `build.rs` (Cargo errors otherwise).
- The metadata stream (`cargo::metadata=KEY=VALUE`) is keyed by this value : downstream crates see `DEP_FOO_<KEY>` in their `build.rs` environment.
- A user may override the build script entirely via `[target.<triple>.<links>]` in `.cargo/config.toml` (see next section).

The `*-sys` convention pairs `links = "foo"` with a thin wrapper crate `foo-sys` that exposes only `extern "C"` bindings, leaving safe wrappers for a separate `foo` crate.

---

## 9. Build-script override (config.toml)

A user can prevent a build script from running and supply linking metadata directly :

```toml
# .cargo/config.toml
[target.x86_64-unknown-linux-gnu.foo]
rustc-link-lib    = ["foo"]
rustc-link-search = ["/opt/foo/lib"]
rustc-cfg         = ['key="value"']
rustc-env         = { FOO_VERSION = "1.2.3" }
# arbitrary metadata keys (exposed as DEP_FOO_*)
some_key          = "some_value"
```

When overridden :

- `build.rs` is NOT compiled and NOT executed.
- Cargo synthesises the provided directives as if they came from the script.
- `cargo::warning=` and `cargo::rerun-if-*` lines from the (skipped) script have no effect; the override is consulted once and cached.

Use case : forcing a specific system installation for a `-sys` crate without forking it.

---

## 10. Output location

Compiled `build.rs` + captured stdout / stderr live at :

```
target/<profile>/build/<pkg>-<hash>/
  build_script_build         # the compiled build script binary
  output                     # captured stdout (the cargo:: directives)
  stderr                     # captured stderr
  out/                       # this is OUT_DIR
```

`OUT_DIR` is **per build script invocation**, not per crate. Sharing artifacts between multiple crates via `OUT_DIR` is not supported; use a workspace-shared `target` directory or a path-dependent helper crate instead.

---

## 11. Version compatibility table

| Feature | Stabilised in | Notes |
|---------|---------------|-------|
| `cargo:KEY=VALUE` single-colon syntax | always | still supported |
| `cargo::KEY=VALUE` double-colon syntax | 1.77 | preferred form |
| `cargo::rustc-check-cfg=cfg(KEY)` | 1.80 | required to silence `unexpected_cfgs` lint |
| `cargo::error=MESSAGE` | 1.84 | fails build instead of warn |
| `rustc-link-arg-bin`, `-tests`, `-examples`, `-benches`, `-cdylib` | 1.50+ (1.56 for `bin`) | per-target linker args |
| `links` manifest key + metadata stream | always | foundational |

[cargo-build]: https://doc.rust-lang.org/cargo/reference/build-scripts.html
