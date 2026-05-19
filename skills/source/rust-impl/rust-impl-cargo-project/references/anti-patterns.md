# rust-impl-cargo-project / anti-patterns.md

Common `Cargo.toml` mistakes, why they break things, and the correct alternative. Verified against the [Cargo features][cargo-features], [Cargo profiles][cargo-profiles], and [Cargo manifest][cargo-manifest] references.

---

## A1. Non-additive features

WRONG:

```toml
[features]
default = ["sync"]
sync    = []
async   = []     # enabling async is intended to "disable" sync
```

Library code:

```rust
#[cfg(feature = "sync")]
pub fn run() { /* blocking */ }

#[cfg(feature = "async")]
pub fn run() { /* async */ }    // re-defining the same item
```

Why it fails: Cargo feature unification means ANY crate anywhere in the dep graph can enable `async`, which keeps `sync` enabled as well. The two `pub fn run()` definitions then collide and the build fails. The Cargo book is explicit:

> "Features should be _additive_. That is, enabling a feature should not disable functionality, and it should usually be safe to enable any combination of features."
> [Source: Cargo features reference][cargo-features]

RIGHT:

```toml
[features]
default = ["sync"]
sync    = []
async   = []
```

```rust
#[cfg(feature = "async")]
pub mod async_api;             // separate module path

#[cfg(feature = "sync")]
pub mod sync_api;
```

Each feature ADDS an API surface; no feature removes one. Users pick which module to use by import.

---

## A2. Dev-only deps placed in `[dependencies]`

WRONG:

```toml
[dependencies]
serde       = "1"
proptest    = "1.4"           # only used in tests
criterion   = "0.5"           # only used in benches
tempfile    = "3"             # only used in tests
```

Why it fails: every downstream crate is forced to compile `proptest` + `criterion` + `tempfile` even though they never run a test. Compile time balloons; SemVer surface grows; transitive conflicts multiply.

RIGHT:

```toml
[dependencies]
serde = "1"

[dev-dependencies]
proptest  = "1.4"
criterion = "0.5"
tempfile  = "3"
```

Rule of thumb: if a `use` of the crate only appears under `#[cfg(test)]`, in `tests/`, in `examples/`, or in `benches/`, it MUST go in `[dev-dependencies]`. If it is needed by `build.rs`, it goes in `[build-dependencies]`.

---

## A3. Setting `panic = "abort"` without verifying `catch_unwind`

WRONG:

```toml
[profile.release]
panic = "abort"               # picked up from a blog post
```

Why it fails: at least one transitive dependency (commonly `tokio`, `rayon`, or `crossbeam`) calls `std::panic::catch_unwind` to keep the runtime alive after a panicking task. With `panic = "abort"` the entire process dies on the first panic. Behaviour silently changes between "single task crashes" and "whole binary exits".

There is also no per-package override: profiles forbid overriding `panic` per package.

RIGHT:

Before flipping to `abort`:

1. `cargo tree | grep -Ei "catch_unwind|panic_handler"` to inspect.
2. Audit your own code for `std::panic::catch_unwind`.
3. Confirm the runtime / test harness you use does not rely on unwinding.
4. Document the choice in the crate README.

Otherwise keep the default:

```toml
[profile.release]
# panic defaults to "unwind"; do not override.
```

---

## A4. Pinning an exact version in a library

WRONG (in a published library):

```toml
[dependencies]
serde = "=1.0.197"            # exact version
```

Why it fails: every downstream graph that depends on this library is forced to use exactly `serde 1.0.197`. If any other crate in the same graph asks for `"=1.0.198"`, dependency resolution fails. Even worse, `cargo update` can never bump `serde` for any consumer of this library.

The Cargo book recommends against exact pins in libraries: caret requirements like `"1"` or `"1.2"` exist so that the resolver can pick the highest SemVer-compatible version shared across the graph.

RIGHT:

```toml
[dependencies]
serde = "1"
```

Use `Cargo.lock` to pin exact versions in BINARY crates (the lockfile is committed). Libraries publish only the manifest; their consumers control the lockfile.

NEVER commit `Cargo.lock` in a library crate; ALWAYS commit it in a binary crate.

---

## A5. Missing `rust-version` (no MSRV declared)

WRONG:

```toml
[package]
name    = "stable-lib"
version = "1.0.0"
edition = "2024"
# rust-version intentionally omitted
```

Why it fails:

1. Consumers cannot tell which toolchain the crate needs. `cargo build` may fail on older toolchains with cryptic errors.
2. The MSRV-aware resolver (`resolver = "3"`, Rust 1.84+) has no MSRV to honour. `cargo add` will happily pull the latest version of every dep, defeating the entire feature.
3. CI cannot trivially run an MSRV gate.

RIGHT:

```toml
[package]
name         = "stable-lib"
version      = "1.0.0"
edition      = "2024"
rust-version = "1.85"
```

ALWAYS declare `rust-version` for shared crates. Treat every bump as a breaking change for downstream users still on the old MSRV.

---

## A6. Copying a release profile blindly between projects

WRONG: cargo-cult a `[profile.release]` block from a different project:

```toml
[profile.release]
opt-level     = "z"          # minimum size
lto           = "fat"
codegen-units = 1
panic         = "abort"
strip         = "symbols"
debug         = false
```

Why it fails:

- `opt-level = "z"` optimises for size and disables vector inlining. CPU-bound code becomes noticeably slower.
- `lto = "fat"` increases link time drastically (often >10x). On a large workspace the release build moves from seconds to many minutes.
- `panic = "abort"` breaks any dep that relies on `catch_unwind` (see A3).
- `strip = "symbols"` removes backtraces from crash logs.

These knobs trade time, size, debuggability, and runtime panics against each other. Their right values depend on the binary's goals (CLI, library, embedded, server).

RIGHT: start from the documented defaults, change ONE knob at a time, and measure:

```toml
[profile.release]
# Start with defaults from
# https://doc.rust-lang.org/cargo/reference/profiles.html#release
```

Then iterate: enable `lto = "thin"` first (cheaper than fat), set `codegen-units = 1` only if benchmarks justify it, leave `panic = "unwind"` unless you have audited every dep.

---

## A7. Forbidding `unsafe_code` in a crate that contains `unsafe`

WRONG:

```toml
[lints.rust]
unsafe_code = "forbid"
```

```rust
// src/ffi.rs
unsafe extern "C" {
    fn libfoo_bar() -> i32;
}
```

Why it fails: `forbid` cannot be overridden by `#[allow(unsafe_code)]` at the item level. The build hard-errors. `forbid` is strictly stricter than `deny`.

RIGHT (the crate genuinely has FFI):

```toml
[lints.rust]
unsafe_code = "deny"          # can be overridden where justified
```

```rust
#[allow(unsafe_code)]
unsafe extern "C" {
    fn libfoo_bar() -> i32;
}
```

RIGHT (the crate genuinely has zero `unsafe`):

```toml
[lints.rust]
unsafe_code = "forbid"        # crate-wide guarantee
```

Use `forbid` only when the crate is verifiably `unsafe`-free.

---

## A8. Wildcard version requirement

WRONG:

```toml
[dependencies]
something = "*"
```

Why it fails: `"*"` matches any future major version, including future ones with breaking changes that have not yet been released. `cargo publish` rejects wildcard requirements in published crates with `error: crates cannot be published with dependencies sourced from a repository`-style errors and crates.io specifically refuses `"*"`. In throwaway scripts it still produces non-reproducible builds.

RIGHT:

```toml
[dependencies]
something = "1"              # caret on major; allows minors + patches
```

If you genuinely need "any version", commit a `Cargo.lock` and use a specific caret requirement that fences off the next major.

---

## A9. `[patch]` left on `main`

WRONG: a long-lived `[patch.crates-io]` entry in the repo's main branch:

```toml
[patch.crates-io]
http = { git = "https://github.com/me/http", branch = "fix-1234" }
```

Why it fails:

- `[patch]` only takes effect in the root manifest. Downstream consumers of this crate (if published) cannot inherit the patch and will pull the unpatched version, leading to a different bug than what was tested.
- Branch tips move. A fresh checkout six months later may compile against a different patched version than CI tested.

RIGHT:

- Keep `[patch]` only on a temporary feature branch.
- Open an upstream PR; once it merges, switch to a published version and remove the patch.
- If a patch must live longer, pin it to a `rev = "..."` (commit hash) so the resolved code never moves.

NEVER publish a crate that contains an active `[patch]` block.

---

## A10. Confusing `[lints]` with crate-level attributes when both are present

WRONG:

```toml
[lints.rust]
missing_docs = "warn"
```

```rust
// src/lib.rs
#![deny(missing_docs)]            // contradicts the manifest
```

Why it fails: Cargo applies `[lints]` by passing `--warn missing_docs` to rustc. The crate-level `#![deny(missing_docs)]` then overrides that. The intent in `Cargo.toml` is silently ignored, and the reviewer who reads only the manifest is misled.

RIGHT: pick ONE place for lint configuration. For new crates, prefer `[lints]` in `Cargo.toml`:

- Greppable across the workspace.
- Inheritable via `lints.workspace = true`.
- Editable by tooling without parsing Rust syntax.

If a crate must keep `#![deny(...)]` for historical reasons, do NOT also declare the same lint in `[lints]`.

[cargo-manifest]: https://doc.rust-lang.org/cargo/reference/manifest.html
[cargo-features]: https://doc.rust-lang.org/cargo/reference/features.html
[cargo-profiles]: https://doc.rust-lang.org/cargo/reference/profiles.html
