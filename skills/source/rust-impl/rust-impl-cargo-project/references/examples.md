# rust-impl-cargo-project / examples.md

Concrete `Cargo.toml` examples for the most common single-crate setups. Every example is verified against Rust 1.85+ / edition 2024 and the [Cargo manifest reference][cargo-manifest].

---

## 1. Minimal binary crate

Scaffolded with `cargo new my-cli`.

```toml
[package]
name         = "my-cli"
version      = "0.1.0"
edition      = "2024"
rust-version = "1.85"
license      = "MIT OR Apache-2.0"
description  = "A small command-line tool."
repository   = "https://github.com/me/my-cli"

[dependencies]
clap = { version = "4", features = ["derive"] }

[dev-dependencies]
assert_cmd = "2"
predicates = "3"
```

Source layout:

```
my-cli/
  Cargo.toml
  src/
    main.rs
```

Run: `cargo run -- --help`. Test: `cargo test`. Release: `cargo build --release`.

---

## 2. Library crate with optional `serde` support

Scaffolded with `cargo new my-lib --lib`.

```toml
[package]
name         = "my-lib"
version      = "0.2.0"
edition      = "2024"
rust-version = "1.85"
license      = "MIT OR Apache-2.0"
description  = "Reusable parsing utilities."
repository   = "https://github.com/me/my-lib"
keywords     = ["parser", "utility"]
categories   = ["parser-implementations"]

[features]
default = ["std"]
std     = []
serde   = ["dep:serde"]

[dependencies]
serde = { version = "1", features = ["derive"], optional = true }

[dev-dependencies]
serde_json = "1"
```

Consumers opt in: `cargo add my-lib --features serde`. Test all permutations: `cargo hack check --feature-powerset --no-dev-deps`.

---

## 3. `no_std` library crate

```toml
[package]
name         = "my-embedded"
version      = "0.1.0"
edition      = "2024"
rust-version = "1.85"
license      = "MIT OR Apache-2.0"
description  = "no_std-friendly data structures."

[features]
default = ["std"]      # std is OPT-IN via the default
std     = ["alloc"]
alloc   = []

[dependencies]
```

Crate root:

```rust
#![cfg_attr(not(feature = "std"), no_std)]
#[cfg(feature = "alloc")]
extern crate alloc;
```

ALWAYS expose `std` as an opt-in feature in the `default` set. NEVER expose a `no_std` feature: that violates the additive principle.

---

## 4. FFI crate with `build.rs`

```toml
[package]
name         = "my-ffi"
version      = "0.1.0"
edition      = "2024"
rust-version = "1.85"
license      = "MIT OR Apache-2.0"
description  = "Rust bindings to libfoo."
links        = "foo"               # one Rust crate per native lib

[lib]
crate-type = ["rlib"]

[dependencies]
libc = "0.2"

[build-dependencies]
bindgen     = "0.71"
pkg-config  = "0.3"
```

`links = "foo"` lets downstream crates find the same native lib through Cargo. See [[rust-impl-build-scripts]] for `build.rs` content.

---

## 5. MSRV-pinned crate with the new resolver

```toml
[package]
name         = "stable-lib"
version      = "0.3.0"
edition      = "2024"
rust-version = "1.85"
resolver     = "3"                 # MSRV-aware resolver, Rust 1.84+
license      = "MIT OR Apache-2.0"
description  = "Library that compiles on Rust 1.85 and newer."

[dependencies]
serde  = "1"
clap   = { version = "4", features = ["derive"] }
```

`cargo add some-crate` now prefers a version of `some-crate` still buildable on Rust 1.85. To test against bleeding-edge deps in CI: `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS=allow cargo update`.

---

## 6. Custom release profile with LTO + binary stripping

```toml
[profile.release]
opt-level     = 3
lto           = "thin"
codegen-units = 1
panic         = "abort"            # ONLY after verifying no catch_unwind
strip         = "symbols"

# A separate profile for distributing release binaries with debug info
[profile.dist]
inherits = "release"
strip    = "none"
debug    = "line-tables-only"

# Speed up dev compilation of heavy deps
[profile.dev.package."*"]
opt-level = 2

# Optimize a specific bottleneck even in dev
[profile.dev.package.image]
opt-level = 3
```

Build the dist profile: `cargo build --profile dist`.

---

## 7. Project-wide lints via `[lints]`

```toml
[lints.rust]
unused_imports     = "deny"
missing_docs       = { level = "warn", priority = -1 }
unsafe_code        = "allow"        # this crate contains FFI; cannot forbid

[lints.clippy]
all                = { level = "warn", priority = -1 }
pedantic           = { level = "warn", priority = -1 }
unwrap_used        = "deny"
expect_used        = "deny"
enum_glob_use      = "deny"
```

`priority = -1` makes the group lint a baseline; individual `deny` lints override it.

---

## 8. Patching a transitive dep on a feature branch

```toml
[package]
name         = "consumer"
version      = "0.1.0"
edition      = "2024"
rust-version = "1.85"
license      = "MIT OR Apache-2.0"
description  = "Demonstrates a temporary patch."

[dependencies]
hyper = "1"

# Hyper depends on a buggy version of http; pin it to our fork on a branch.
[patch.crates-io]
http = { git = "https://github.com/me/http", branch = "fix-1234" }
```

Remove the `[patch]` before publishing: downstream cannot inherit it.

---

## 9. Target-specific dependencies

```toml
[dependencies]
log = "0.4"

[target.'cfg(unix)'.dependencies]
nix = "0.29"

[target.'cfg(target_os = "windows")'.dependencies]
windows-sys = { version = "0.59", features = ["Win32_System_Console"] }

[target.'cfg(target_arch = "wasm32")'.dependencies]
wasm-bindgen = "0.2"
```

`cargo metadata` on a Linux host shows only `log` + `nix`; on Windows only `log` + `windows-sys`. Saves compile time on non-matching targets.

---

## 10. Library + companion CLI in a single crate

```toml
[package]
name         = "two-targets"
version      = "0.1.0"
edition      = "2024"
rust-version = "1.85"
license      = "MIT OR Apache-2.0"
description  = "Library plus a CLI front-end."
default-run  = "two-targets-cli"

[lib]
name = "two_targets"
path = "src/lib.rs"

[[bin]]
name = "two-targets-cli"
path = "src/bin/cli.rs"
required-features = ["cli"]

[features]
default = ["cli"]
cli     = ["dep:clap"]

[dependencies]
clap = { version = "4", features = ["derive"], optional = true }
```

`cargo build --no-default-features` produces a pure library without `clap`. `cargo run` invokes the CLI through `default-run`.

[cargo-manifest]: https://doc.rust-lang.org/cargo/reference/manifest.html
