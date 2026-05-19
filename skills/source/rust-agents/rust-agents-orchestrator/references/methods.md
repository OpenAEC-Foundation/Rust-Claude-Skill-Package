# Orchestrator Methods: Commands, Lint Groups, CI

## The Quality Checklist Command Set

Run these in order. Each maps to a checklist item in SKILL.md.

```bash
# (a) Edition + MSRV: read, do not run a command
#     Cargo.toml must contain:
#       edition = "2024"
#       rust-version = "1.85"   # or the project's pinned MSRV
#     Verify against the toolchain:
rustc --version
cargo +1.85 build            # build with the declared MSRV toolchain if installed

# (b) Clippy: deny all warnings, all targets
cargo clippy --all-targets --all-features -- -D warnings

# (c) Formatting: check only, no rewrite
cargo fmt --all --check

# (d) Panic audit: list .unwrap()/.expect() outside tests
grep -rn --include='*.rs' -E '\.(unwrap|expect)\(' src/ \
  | grep -v -E '#\[cfg\(test\)\]|tests/'

# (e) Async hygiene: inspection, not a single command
#     Look for std::thread::sleep, std::fs, blocking I/O inside async fn.
#     Look for MutexGuard / Rc / RefCell held across .await in spawned tasks.

# (f) Doc coverage: build docs, optionally deny missing docs
cargo doc --no-deps --all-features
#     To enforce, add to lib.rs / main.rs:  #![warn(missing_docs)]

# (g) Unsafe audit: every unsafe block needs a // SAFETY: comment
grep -rn --include='*.rs' -B1 'unsafe {' src/

# (h) Error contract: inspect public error types (see examples.md)

# (i) Tests: unit + integration + doc tests
cargo test --all-targets --all-features
cargo test --doc
```

## Clippy Lint Groups

Source: https://rust-lang.github.io/rust-clippy/master/

| Group | Default level | Run by the quality gate? |
|-------|---------------|--------------------------|
| `correctness` | `deny` | YES, mandatory, catches bugs and UB |
| `suspicious` | `warn` | YES, mandatory |
| `style` | `warn` | YES, mandatory |
| `complexity` | `warn` | YES, mandatory |
| `perf` | `warn` | YES, mandatory |
| `pedantic` | `allow` | optional, opt-in per project |
| `nursery` | `allow` | optional, experimental lints |
| `restriction` | `allow` | NEVER enable wholesale, opt in per lint only |
| `cargo` | `allow` | optional, checks Cargo.toml metadata |

`cargo clippy -- -D warnings` denies the five default-on groups. That is the minimum gate. Adding `-W clippy::pedantic` is allowed when the project opts in via its `[lints]` table.

## Project-Level Lint Configuration

Prefer the Cargo `[lints]` table over scattered `#![deny(...)]` attributes. Add to Cargo.toml (or the workspace root):

```toml
[lints.rust]
unsafe_op_in_unsafe_fn = "warn"   # warn-by-default in edition 2024 anyway
missing_docs = "warn"

[lints.clippy]
all = "deny"
# opt into stricter groups explicitly:
pedantic = "warn"
```

Workspace members inherit with `[lints]` + `workspace = true`.

## MSRV Verification

The Minimum Supported Rust Version lives in `rust-version` under `[package]`.

- A new dependency must not require a newer compiler than the project's MSRV. Check the dependency's own `rust-version` before adding it.
- The Cargo MSRV-aware resolver (stable since 1.84) can pick dependency versions compatible with `rust-version`. Enable with `resolver = "3"` in edition 2024.
- To test against the MSRV toolchain: `rustup toolchain install 1.85` then `cargo +1.85 check`.

## CI Wiring

Minimal GitHub Actions job that runs the full gate:

```yaml
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: clippy, rustfmt
      - run: cargo fmt --all --check
      - run: cargo clippy --all-targets --all-features -- -D warnings
      - run: cargo test --all-targets --all-features
      - run: cargo test --doc
```

A second job pinned to the MSRV toolchain (`dtolnay/rust-toolchain@1.85`) running `cargo check` guards item (a).

## Routing Procedure

1. Read the user prompt. Extract: error codes, construct names, the verb ("build", "fix", "explain", "review").
2. Match against the SKILL.md routing table, most specific row first.
3. If an E0xxx code is present, route to the `errors-*` skill, never a `syntax-*` skill.
4. Load 1 to 3 skills. Add a `core-*` skill only if the user needs the mental model.
5. After producing code, run the full quality checklist before reporting completion.
