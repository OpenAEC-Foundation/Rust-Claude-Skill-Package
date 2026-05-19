# Methods : Editions, Channels, MSRV

Full surface for Rust's evolution machinery. All claims verified against blog.rust-lang.org and doc.rust-lang.org on 2026-05-19. See SKILL.md for the quick reference and decision trees.

## 1. The Edition Mechanism

### Definition

An **edition** is a per-crate opt-in to a coherent set of language changes that would otherwise be backward-incompatible. The `edition` field in `[package]` of `Cargo.toml` selects the edition. Once selected, the compiler applies edition-specific rules to that crate's code. Editions never cause interop breakage : a crate on edition 2024 can depend on a crate on edition 2015 and vice versa.

### Available editions

| Edition | Year stabilized | Required Rust | Source |
|---|---|---|---|
| 2015 | 1.0.0 | 1.0.0 | Implicit, original |
| 2018 | 2018-12-06 | 1.31.0 | https://doc.rust-lang.org/edition-guide/rust-2018/index.html |
| 2021 | 2021-10-21 | 1.56.0 | https://doc.rust-lang.org/edition-guide/rust-2021/index.html |
| 2024 | 2025-02-20 | 1.85.0 | https://doc.rust-lang.org/edition-guide/rust-2024/index.html |

### Edition 2024 stabilizations (13 language changes)

Source : Rust 1.85.0 release blog https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/ and edition guide https://doc.rust-lang.org/edition-guide/rust-2024/index.html.

1. **RPIT lifetime capture** : All in-scope generic parameters, including lifetimes, are now implicitly captured by `impl Trait` in return position. Pre-2024 required explicit `+ 'a` bounds in many cases.
2. **`if let` temporary scope** : Temporaries in the `if let` scrutinee are dropped at the end of the `if let` arm, not at the end of the containing scope.
3. **Tail expression temporary scope** : Temporaries in a block's tail expression are dropped before the block's local variables, not after.
4. **Match ergonomics reservations** : Restricted pattern combinations to keep room for future syntax.
5. **Unsafe `extern` blocks** : `extern "C" { ... }` declaring foreign functions now requires `unsafe extern "C" { ... }`. Items inside are unsafe-to-call unless marked `safe`.
6. **Unsafe attributes** : `no_mangle`, `link_section`, `export_name` require `#[unsafe(no_mangle)]` etc. wrapping syntax.
7. **`unsafe_op_in_unsafe_fn` warn-by-default** : Unsafe operations inside an `unsafe fn` body must still appear inside an `unsafe { ... }` block. Previously, the entire `unsafe fn` body acted as one big unsafe block.
8. **Disallow references to `static mut`** : Hard error (was warn-by-default).
9. **Never type fallback** : Type inference fallback for the never type `!` now defaults to `!` instead of `()`. Affects `Result<_, !>` propagation patterns.
10. **Macro fragment specifier widening** : `expr` matcher in `macro_rules!` now matches `const { ... }` blocks and `_`. Use `expr_2021` to keep pre-2024 behavior.
11. **`gen` keyword reserved** : For future generator block syntax.
12. **Reserved syntax** : Guarded string literal syntax reserved for future use.
13. **Match ergonomics with `&` patterns** : Restricted to disambiguate future syntax.

### Edition 2024 library changes

- `Future` and `IntoFuture` added to the std prelude. No more manual `use std::future::Future;` in async code.
- New `core` and `alloc` preludes for no_std users.

### Edition 2024 Cargo changes

- `cargo new` defaults to edition 2024.
- `cargo new` defaults to resolver version 3.
- Workspace `rust-version` enforcement strengthened : workspace member crates inherit `rust-version` unless they declare their own.

### Edition 2024 rustfmt changes

- Trailing comma rules updated.
- async block formatting rules.
- let-else statement formatting standardized.

## 2. The Stability Commitment

### Stable channel promise

The stable channel guarantees that code compiling on Rust 1.N continues to compile on Rust 1.N+M for all M >= 0, within the same edition. This applies to :

- Language syntax and semantics
- Standard library APIs
- Compiler diagnostics (best-effort, may be reworded)
- Tool-emitted file formats (cargo lockfile schema is versioned)

### Documented exceptions

- **Soundness fixes** : Previously-compiling unsound code may become a compile error in a future release. Announced in advance, kept rare.
- **Edition opt-in** : Code on edition E may not compile on edition E+1. Migration is opt-in via `cargo fix --edition` plus the `edition` field bump.
- **Type inference improvements** : Inference may change in ways that cause previously-compiling code to fail or vice versa. Standardly accompanied by a `#[diagnostic::do_not_recommend]` or fallback strategy.

## 3. MSRV Mechanics

### `rust-version` field

Defined in https://doc.rust-lang.org/cargo/reference/manifest.html#the-rust-version-field. Example :

```toml
[package]
name = "my-crate"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
```

Effects :

1. **Build gate** : `cargo build`, `cargo check`, `cargo publish` reject the crate if the active rustc is older than `rust-version`.
2. **Resolver input** (1.84+, opt-in) : The MSRV-aware resolver uses this value when selecting dependency versions.
3. **Discovery metadata** : crates.io and `cargo info` display the MSRV.

### MSRV-aware resolver (since Cargo 1.84)

Opt-in via `.cargo/config.toml` :

```toml
[resolver]
incompatible-rust-versions = "fallback"
```

Values :

- `"fallback"` : Prefer older crate versions that satisfy MSRV when newer ones require a higher Rust. Recommended for libraries.
- `"allow"` : Default behavior, ignore MSRV during resolution.

Source : Rust 1.84.0 release blog https://blog.rust-lang.org/2025/01/09/Rust-1.84.0/.

### MSRV bump conventions (community)

- Library MSRV bumps are minor-version bumps (`0.X.Y` -> `0.X+1.0`, or `X.Y.Z` -> `X.Y+1.0`) under widely-adopted semver convention. NOT a major bump.
- Document MSRV bumps in CHANGELOG.
- ALWAYS test in CI against the declared MSRV.

## 4. Channel Model

### Channels

| Channel | Cadence | Stability promise |
|---|---|---|
| stable | 6 weeks | Backward-compatible within edition |
| beta | 6 weeks | Same as stable, but candidate for next release |
| nightly | Daily | No promise. Unstable features available via `#![feature(...)]`. |

### rustup commands

```bash
# Install channels
rustup toolchain install stable
rustup toolchain install beta
rustup toolchain install nightly
rustup toolchain install 1.85.0           # pin a specific stable version

# Switch default
rustup default stable
rustup default 1.85.0

# Per-invocation override
rustup run nightly cargo build
cargo +nightly build                       # rustup shim syntax

# Update all installed
rustup update

# List
rustup show
rustup toolchain list
```

### Per-project toolchain pinning

`rust-toolchain.toml` at project root :

```toml
[toolchain]
channel = "1.85.0"
components = ["rustfmt", "clippy", "rust-src", "rust-analyzer"]
targets = ["wasm32-unknown-unknown"]
profile = "default"
```

Effect : every `cargo` invocation under that directory uses the declared toolchain regardless of `rustup default`. Source : https://rust-lang.github.io/rustup/overrides.html#the-toolchain-file.

### Release cadence

New stable release every 6 weeks. The cadence has been preserved since Rust 1.0 in 2015. Scheduled release dates are tracked at https://forge.rust-lang.org/.

## 5. Edition Migration

### Migration command

```bash
cargo fix --edition
```

What it does :

- Reads current edition from `Cargo.toml`.
- Applies automated fixes to make the source compile under the next edition.
- The crate remains on its current edition after running (the field is not bumped).

### Full migration workflow

```bash
# 1. Ensure clean baseline
cargo build --all-targets
cargo test

# 2. Apply edition-migration fixes (compile clean on both old AND new)
cargo fix --edition

# 3. Bump edition in Cargo.toml
# edition = "2021"  ->  edition = "2024"
# Also bump rust-version if needed.

# 4. Verify
cargo build --all-targets
cargo test
cargo clippy --all-targets

# 5. (Optional) Apply edition-style idioms
cargo fix --edition-idioms

# 6. Commit
git add -A
git commit -m "migrate to edition 2024"
```

### What `cargo fix --edition` cannot fix

- New `unsafe` keyword requirements that need human judgment about whether the code is correct.
- Behavior changes that only manifest at runtime (e.g. never-type fallback affecting type inference outcomes).
- Code generated by macros from external crates : update the dependency to a 2024-compatible version first.

## 6. Version Matrix Reference

Full per-release notes : https://blog.rust-lang.org/ archive. The `RELEASES.md` file in rust-lang/rust is the authoritative changelog.

| Version | Released | Headline |
|---|---|---|
| 1.65 | 2022-11-03 | GATs stabilized |
| 1.66 | 2022-12-15 | Explicit enum discriminants |
| 1.67 | 2023-01-26 | `MutexGuard: Sync` |
| 1.68 | 2023-03-09 | Sparse registry stable |
| 1.69 | 2023-04-20 | Cargo `--keep-going` |
| 1.70 | 2023-06-01 | `OnceCell`/`OnceLock`, sparse registry default |
| 1.71 | 2023-07-13 | C-unwind ABI |
| 1.72 | 2023-08-24 | `target-applies-to-host` |
| 1.73 | 2023-10-05 | Cleaner panic messages |
| 1.74 | 2023-11-16 | `[lints]` table in Cargo.toml |
| 1.75 | 2023-12-28 | AFIT + RPITIT |
| 1.76 | 2024-02-08 | `Arc::unwrap_or_clone` |
| 1.77 | 2024-03-21 | C-string literals `c"..."`, offset-of macro |
| 1.78 | 2024-05-02 | `#[diagnostic::on_unimplemented]` |
| 1.79 | 2024-06-13 | Inline const `const { ... }` |
| 1.80 | 2024-07-25 | LazyCell, LazyLock |
| 1.81 | 2024-09-05 | `core::error::Error` in no_std, `#[expect(lint)]` |
| 1.82 | 2024-10-17 | Precise capturing `+ use<..>`, `&raw const` |
| 1.83 | 2024-11-28 | Refs to statics in const |
| 1.84 | 2025-01-09 | MSRV-aware resolver, strict provenance |
| 1.85 | 2025-02-20 | **Edition 2024 stable**, async closures |
| 1.86 | 2025-04-03 | Trait upcasting, `#[target_feature]` on safe fns |
| 1.87 | 2025-05-15 | `asm!` jumps, anonymous pipes, precise capturing in trait defs |

## 7. Quick lookup : "which version added X?"

| Feature | Version | Edition impact |
|---|---|---|
| `let else` | 1.65 | All editions |
| GATs (`type Foo<T>: Bar;` in trait) | 1.65 | All editions |
| `OnceLock` | 1.70 | All editions |
| `[lints]` table | 1.74 | Cargo only |
| Async fn in trait (AFIT) | 1.75 | All editions |
| RPITIT (return-position impl Trait in trait) | 1.75 | All editions |
| C-string literals `c"..."` | 1.77 | All editions |
| `core::offset_of!` macro | 1.77 | All editions |
| Inline const `const { ... }` | 1.79 | All editions |
| `LazyLock` | 1.80 | All editions |
| Exclusive range patterns `a..b` | 1.80 | All editions |
| `core::error::Error` in no_std | 1.81 | All editions |
| `#[expect(lint)]` | 1.81 | All editions |
| Precise capturing `+ use<..>` | 1.82 | All editions |
| `&raw const`/`&raw mut` syntax | 1.82 | All editions |
| `#[unsafe(no_mangle)]` syntax | 1.82 | Required in 2024 |
| Refs to statics in const | 1.83 | All editions |
| MSRV-aware resolver | 1.84 (Cargo) | Opt-in |
| Strict provenance APIs | 1.84 | All editions |
| Edition 2024 | 1.85 | Edition 2024 |
| Async closures `async \|\| {}` | 1.85 | All editions |
| Trait upcasting | 1.86 | All editions |
| `#[target_feature]` on safe fns | 1.86 | All editions |
| `Vec::pop_if` | 1.86 | All editions |
| `asm!` label operands | 1.87 | All editions |
| `std::io::pipe()` | 1.87 | All editions |
| Precise capturing in trait defs | 1.87 | All editions |
| `Vec::extract_if`, `OsStr::display` | 1.87 | All editions |
