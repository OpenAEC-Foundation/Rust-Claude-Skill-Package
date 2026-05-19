# Masterplan : Rust

> Status : Phase 1 raw : pre-research
> Generated : 2026-05-19
> Refined : pending Phase 3

## Scope

- Technology : Rust
- Versions : stable 1.85+, edition 2024
- Languages : Rust
- Prefix : rust
- License : MIT
- Target audience : Claude Code instances writing Rust code, open-source LLMs, developers using Claude for Rust workflows

## Coverage boundaries

In scope :

- Rust language itself (ownership, traits, generics, lifetimes, async, macros, unsafe, pattern matching, error handling)
- Standard library (std, core, alloc essentials)
- Toolchain (rustup, cargo, rustc, clippy, rustfmt)
- Ecosystem crates used by ~every nontrivial Rust project (serde, tokio, anyhow, thiserror, clap, regex, uuid)
- Cross-cutting concerns (workspaces, features, cross-compilation, no_std, FFI)

Out of scope (covered by other skill packages OR future companion) :

- Framework-specific : Axum, Actix-web, Rocket (future axum-skill-package)
- Game engines : Bevy, Macroquad
- GUI : egui, slint, dioxus
- Desktop : Tauri (already has Tauri-2-Claude-Skill-Package, Rust syntax-pkg here is companion)
- Database drivers : sqlx, diesel, rusqlite (future)
- Embedded HAL crates (esp-hal, embassy) : future embedded-rust pkg
- WASM-specific : wasm-bindgen, web-sys (future)

## Identified Topics (raw, pre-research)

### core/ : cross-cutting + architecture

| # | Skill | Scope summary |
|---|-------|---------------|
| C1 | rust-core-language-model | Edition system, stability commitment, MSRV semantics, ecosystem identity, what Rust is/is not |
| C2 | rust-core-memory-model | Ownership semantics overview, stack vs heap, move vs copy vs clone, drop scope, RAII |
| C3 | rust-core-type-system | Nominal vs structural, ZST, repr attributes, layout, primitives, never type, bottom type |
| C4 | rust-core-async-runtime | Future trait, executor model, Send/Sync requirements, tokio/async-std/smol comparison |
| C5 | rust-core-toolchain | rustup, cargo, rustc, clippy, rustfmt, components, channels, target triples |
| C6 | rust-core-stdlib-overview | std modules tour, prelude, no_std switch, alloc crate, core crate split |
| C7 | rust-core-versions | Version matrix 1.85+, edition 2024 changes, deprecated patterns per release |

### syntax/ : API patterns + code mechanics

| # | Skill | Scope summary |
|---|-------|---------------|
| S1 | rust-syntax-ownership | Ownership rules, move semantics, Copy trait, scope-based drop, ownership transfer patterns |
| S2 | rust-syntax-borrowing | & vs &mut, NLL, two-phase borrows, reborrowing, splitting borrows, interior mutability |
| S3 | rust-syntax-lifetimes | Explicit annotations, elision rules, 'static, HRTB (for<'a>), lifetime subtyping, variance |
| S4 | rust-syntax-traits | Trait definition, default methods, supertraits, marker traits, blanket impls, sealed trait pattern |
| S5 | rust-syntax-generics | Type parameters, trait bounds, where clauses, monomorphization, const generics |
| S6 | rust-syntax-trait-objects | dyn Trait, object safety rules, vtables, impl Trait vs dyn Trait choice |
| S7 | rust-syntax-gats | Generic associated types, lifetime GATs, when needed, common patterns (LendingIterator) |
| S8 | rust-syntax-pattern-matching | match exhaustiveness, if-let, let-else, if-let chains, destructuring, ref/ref mut |
| S9 | rust-syntax-iterators | Iterator trait, adapters, lazy evaluation, collect, fold, custom Iterator impl |
| S10 | rust-syntax-closures | Fn/FnMut/FnOnce traits, move closures, capture rules (edition 2021 disjoint captures), type inference |
| S11 | rust-syntax-smart-pointers | Box, Rc, Arc, RefCell, Cell, OnceCell, OnceLock, Weak, Pin |
| S12 | rust-syntax-async-await | async fn, .await, async blocks, async traits (stabilized 1.75), AFIT, RPITIT |
| S13 | rust-syntax-macros-declarative | macro_rules!, pattern matching, repetition $(...)*, hygiene, $crate, fragment specifiers |
| S14 | rust-syntax-macros-procedural | derive/attribute/function-like, proc_macro crate, syn/quote/proc-macro2, error reporting |
| S15 | rust-syntax-unsafe | unsafe fn vs block, raw pointers, transmute, UB list, soundness contracts, miri |
| S16 | rust-syntax-impl-blocks | Inherent impl, trait impl, orphan rule, coherence, blanket impls |

### impl/ : workflows + end-to-end patterns

| # | Skill | Scope summary |
|---|-------|---------------|
| I1 | rust-impl-cargo-project | cargo new/init, Cargo.toml structure, dependencies, features, profiles, [patch], [replace] |
| I2 | rust-impl-workspaces | Virtual workspace, member crates, shared dependencies, resolver 2/3, workspace inheritance |
| I3 | rust-impl-error-handling | Result/Option idioms, ? operator, From conversion chain, custom error types |
| I4 | rust-impl-async-tokio | tokio runtime setup, spawn, JoinHandle, select!, timeout, cancellation patterns |
| I5 | rust-impl-channels | mpsc, oneshot, broadcast, watch, std::sync::mpsc vs tokio::sync vs crossbeam |
| I6 | rust-impl-concurrency | Arc/Mutex/RwLock patterns, atomics, parking_lot, lock ordering, deadlock prevention |
| I7 | rust-impl-serde | Serialize/Deserialize derives, custom impl, JSON/TOML/YAML, untagged, flatten, with attributes |
| I8 | rust-impl-clap-cli | derive API, builder API, subcommands, validation, env vars, completions |
| I9 | rust-impl-build-scripts | build.rs, OUT_DIR, cargo:rerun-if-changed, code generation, link-time decisions |
| I10 | rust-impl-cross-compile | Targets, rustup target add, cross crate, conditional compilation cfg, cfg_attr |
| I11 | rust-impl-testing | #[test], #[cfg(test)], integration tests, doc tests, criterion benches, cargo nextest |
| I12 | rust-impl-ffi-bindgen | C FFI patterns, bindgen, cbindgen, extern "C", #[repr(C)], opaque types |
| I13 | rust-impl-no-std | #![no_std], embedded patterns, alloc crate, panic_handler, lang items |

### errors/ : error patterns + debugging

| # | Skill | Scope summary |
|---|-------|---------------|
| E1 | rust-errors-borrow-checker | E0382 moved value, E0502 mutable borrow, E0596 cannot borrow, fix patterns |
| E2 | rust-errors-lifetimes | E0106 missing lifetime, E0623 mismatch, E0495 cannot infer, common fixes |
| E3 | rust-errors-trait-bounds | E0277 not satisfied, E0599 method not found, where-clause fixes, trait obj limits |
| E4 | rust-errors-async | Send/Sync issues across .await, Pin/Unpin, !Send futures, lifetime in async fn |
| E5 | rust-errors-build-link | Linker errors, missing native libs, version conflicts, cargo update tricks, MSRV mismatch |
| E6 | rust-errors-runtime | Panic patterns, RUST_BACKTRACE, abort vs unwind, debug-assertions, division by zero |
| E7 | rust-errors-thiserror-anyhow | When to use which, error library patterns, downcast, context |

### agents/ : validation + orchestration

| # | Skill | Scope summary |
|---|-------|---------------|
| A1 | rust-agents-skill-router | Which rust-* skill applies to which user prompt, decision tree |
| A2 | rust-agents-code-reviewer | Validation rules for Rust code (idioms, clippy categories, anti-patterns) |
| A3 | rust-agents-compile-fix | Iterate on rustc errors, follow rustc suggestions, MIR-level reasoning |
| A4 | rust-agents-quality-checklist | Cross-skill checklist, clippy compliance, rustfmt, doc coverage |

## Estimated Skill Count (raw, pre-research)

| Category | Estimated |
|----------|-----------|
| core/ | 7 |
| syntax/ | 16 |
| impl/ | 13 |
| errors/ | 7 |
| agents/ | 4 |
| **Total** | **47** |

Expected after Phase 3 refinement (merges/drops based on research) : 28-35 skills.

## Cross-pkg awareness

- **Tauri-2-Claude-Skill-Package** : Rust pkg covers language + ecosystem, Tauri-2 covers desktop-app patterns on top. Tauri skills assume reader understands ownership/async/serde from this pkg.
- **Cross-Tech-AEC** : Rust pkg may add patterns useful for AEC tooling (pdfium-render, wgpu, native-tls) when those companions land.
- **Future Axum/Actix pkg** : Will depend on this pkg for async + error-handling foundations.

## Next : Phase 2 Deep Research

Dispatch single opus research-agent to produce `docs/research/vooronderzoek-rust.md` covering :

- Architecture + runtime model + memory model (deep)
- Full stdlib surface (modules, types, common functions)
- Ecosystem crate surface (serde, tokio, anyhow, thiserror, clap, regex, uuid : exact APIs)
- Version matrix (1.85 through latest stable, edition 2024 specifics)
- Configuration patterns (cargo, rustup, build-scripts)
- Security model (unsafe boundary, soundness, miri)
- Common workflows (CLI app, async service, library crate, workspace, FFI)
- Error patterns + debugging strategies
- Anti-patterns from real GitHub issues (min 10 real-world examples)
- Build + deployment overwegingen (release profile, LTO, strip, panic abort)

Output minimum 2000 woorden + `## Newly Discovered Sub-Topics` section.
