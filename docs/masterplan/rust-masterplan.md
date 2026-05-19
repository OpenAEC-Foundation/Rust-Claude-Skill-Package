# Masterplan : Rust

> Status : Phase 3 refined : executable
> Generated : 2026-05-19
> Phase 1 raw : 47 skills, Phase 3 refined : 44 skills across 15 batches

## Scope

- Technology : Rust
- Versions : stable 1.85+, edition 2024
- Languages : Rust
- Prefix : rust
- License : MIT
- Target audience : Claude Code instances writing Rust code, open-source LLMs, developers using Claude for Rust workflows

## Coverage boundaries

In scope :

- Rust language (ownership, traits, generics, lifetimes, async, macros, unsafe, pattern matching, error handling)
- Standard library (std, core, alloc essentials)
- Toolchain (rustup, cargo, rustc, clippy, rustfmt)
- Ecosystem crates used by ~every nontrivial Rust project (serde, tokio, anyhow, thiserror, clap, regex, uuid)
- Cross-cutting concerns (workspaces, features, cross-compilation, no_std, FFI)

Out of scope :

- Framework-specific : Axum, Actix-web, Rocket (future axum-skill-package)
- Game engines : Bevy, Macroquad
- GUI : egui, slint, dioxus
- Desktop : Tauri (Tauri-2-Claude-Skill-Package companion)
- Database drivers : sqlx, diesel, rusqlite (future)
- Embedded HAL crates (esp-hal, embassy) : future embedded-rust pkg
- WASM-specific : wasm-bindgen, web-sys (future)

## Refinement Decisions

| ID | Decision | Reden | Bron |
|----|----------|-------|------|
| D-008 | ADD `rust-syntax-edition-2024` | 13 language changes in 1.85 pervasive across every skill | NDST 1, vooronderzoek §13 |
| D-010a | MERGE `rust-core-language-model` + `rust-core-versions` to `rust-core-language-versions` | Both cover ecosystem identity + when | Refinement rationale |
| D-010b | MERGE `rust-syntax-traits` + `rust-syntax-impl-blocks` to `rust-syntax-traits` | Orphan rule + blanket impl belong with traits | Refinement rationale |
| D-010c | MERGE `rust-syntax-iterators` + `rust-syntax-closures` to `rust-syntax-iterators-closures` | Closures predominantly in iterator chains | Refinement rationale |
| D-010d | MERGE `rust-agents-skill-router` + `rust-agents-quality-checklist` to `rust-agents-orchestrator` | Both meta-orchestration, shared decision tables | Refinement rationale |
| D-010e | ENHANCE `rust-syntax-trait-objects` with trait upcasting + precise capturing | NDST 5: stabilized 1.86/1.87 | vooronderzoek §4 |
| D-010f | ENHANCE `rust-syntax-async-await` with async closures (1.85), AFIT/RPITIT (1.75), pinning ref | NDST 3, 10 | vooronderzoek §6 |
| D-010g | ENHANCE `rust-syntax-unsafe` with strict provenance, `unsafe_op_in_unsafe_fn`, 8 superpowers | NDST 2, 4, 15 | vooronderzoek §9 |
| D-010h | ENHANCE `rust-impl-cargo-project` with `[lints]` table + MSRV-aware resolver | NDST 9, 14 | vooronderzoek §11 |
| D-010i | ENHANCE `rust-impl-async-tokio` with `JoinSet` structured concurrency | NDST 12 | vooronderzoek §7 |
| D-010j | ENHANCE `rust-impl-ffi-bindgen` with `BorrowedFd`/`OwnedFd` + `unsafe extern` | NDST 19 | vooronderzoek §9 |
| D-010k | KEEP granularity on ownership/borrowing/lifetimes/unsafe/async | NDST 21 explicit recommendation | vooronderzoek §20 |

Refined total : 44 skills.

## Refined Skill Inventory

### core/ (6 skills)

| ID | Skill name | Scope summary |
|----|-----------|---------------|
| C1 | rust-core-language-versions | Edition system (2015/2018/2021/2024), stability commitment, MSRV semantics, version matrix 1.65 to latest stable, identity (no GC, ownership-based safety, zero-cost), `rust-version` field, channel model (stable/beta/nightly) |
| C2 | rust-core-memory-model | Ownership rules, move vs copy vs clone, drop scope, RAII, stack vs heap, Box/Rc/Arc semantics overview, interior mutability category, Send/Sync overview |
| C3 | rust-core-type-system | Nominal typing, ZST, repr attributes (Rust/C/transparent/packed), niche optimization, primitives, never type, type-state pattern overview, const generics overview |
| C4 | rust-core-async-runtime | Future trait + Poll, executor model, Send across .await, Pin/Unpin overview, runtime choice matrix (tokio/async-std/smol), structured concurrency overview |
| C5 | rust-core-toolchain | rustup (channels/components/targets), cargo (subcommands), rustc (flags/edition/targets), clippy (lint categories), rustfmt (edition-aware), MSRV management |
| C6 | rust-core-stdlib-overview | std module tour (collections/sync/io/fs/process/thread/time/path/env/ffi), prelude, no_std switch, alloc crate, hash-DoS resilience |

### syntax/ (15 skills)

| ID | Skill name | Scope summary |
|----|-----------|---------------|
| S1 | rust-syntax-ownership | Ownership rules, move semantics, Copy trait, scope-based drop, ownership transfer patterns, partial moves |
| S2 | rust-syntax-borrowing | `&` vs `&mut`, NLL, two-phase borrows, reborrowing, splitting borrows, interior mutability (Cell/RefCell/Mutex) |
| S3 | rust-syntax-lifetimes | Explicit annotations, 3 elision rules, `'static`, HRTB (`for<'a>`), lifetime subtyping, variance (covariant/contravariant/invariant), edition 2024 RPIT capture rules |
| S4 | rust-syntax-traits | Trait definition, default methods, supertraits, marker traits, blanket impls, sealed trait pattern, orphan rule + coherence, inherent vs trait impl |
| S5 | rust-syntax-generics | Type parameters, trait bounds, `where` clauses, monomorphization, const generics, generic lifetime parameters |
| S6 | rust-syntax-trait-objects | `dyn Trait`, object safety rules, vtables, `impl Trait` vs `dyn Trait` decision, trait upcasting (1.86), precise capturing in trait definitions (1.87) |
| S7 | rust-syntax-gats | Generic associated types, lifetime GATs, `LendingIterator` family, callback registries, type-parameter-by-lifetime patterns |
| S8 | rust-syntax-pattern-matching | `match` exhaustiveness, `if let`, `let else`, `if let` chains (edition 2024), destructuring, `ref`/`ref mut`, or-patterns, guards |
| S9 | rust-syntax-iterators-closures | Iterator trait, adapters (map/filter/fold), lazy evaluation, `collect`, `Fn`/`FnMut`/`FnOnce`, move closures, capture rules (edition 2021 disjoint captures), async closures (1.85) |
| S10 | rust-syntax-smart-pointers | Box, Rc, Arc, RefCell, Cell, OnceCell, OnceLock, Weak, Pin overview (deep ref in async-await) |
| S11 | rust-syntax-async-await | `async fn`, `.await`, async blocks, AFIT (1.75), RPITIT (1.75), async closures (1.85), Future contract idempotency, deep Pin/Unpin reference, cancellation via drop |
| S12 | rust-syntax-macros-declarative | `macro_rules!`, fragment specifiers, repetition `$(...)*`, hygiene, `$crate`, recursion patterns |
| S13 | rust-syntax-macros-procedural | derive/attribute/function-like, `proc_macro` + `proc_macro2` + `syn` + `quote`, span-aware error reporting, hygiene differences |
| S14 | rust-syntax-unsafe | 8 superpowers (deref raw ptr, call unsafe fn, access mut static, impl unsafe trait, union field, unsafe extern, target_feature, unsafe attributes), UB enumeration, strict provenance (1.84), `unsafe_op_in_unsafe_fn` warn-by-default (2024), miri |
| S15 | rust-syntax-edition-2024 | All 13 edition 2024 changes : RPIT lifetime capture, never-type fallback, `unsafe extern` mandatory, `unsafe(no_mangle)`/`unsafe(link_section)`, `expr` fragment widening, prelude additions, gen blocks status, migration path from 2021 |

### impl/ (13 skills)

| ID | Skill name | Scope summary |
|----|-----------|---------------|
| I1 | rust-impl-cargo-project | `cargo new`/`init`, Cargo.toml structure, dependencies, features (additive principle, `dep:`/`?`), profiles (dev/release/test/bench/custom), `[patch]`/`[replace]`, `[lints]` table, MSRV-aware resolver (1.84) |
| I2 | rust-impl-workspaces | Virtual workspace, member crates, shared dependencies, resolver 2/3, workspace inheritance, member excludes |
| I3 | rust-impl-error-handling | Result/Option idioms, `?` operator + From conversion chain, custom error types, error context patterns |
| I4 | rust-impl-async-tokio | tokio runtime setup, `tokio::spawn` vs `spawn_blocking`, JoinHandle abort, `select!`, timeout, cancellation, `JoinSet` for structured concurrency, `tokio::main` attribute |
| I5 | rust-impl-channels | mpsc, oneshot, broadcast, watch, std::sync::mpsc vs tokio::sync vs crossbeam, backpressure patterns |
| I6 | rust-impl-concurrency | Arc/Mutex/RwLock patterns, atomics (Ordering enum), parking_lot, lock ordering, deadlock prevention, scoped threads (1.63+) |
| I7 | rust-impl-serde | Serialize/Deserialize derives, custom impl, JSON/TOML/YAML, container/field attributes (`rename`, `skip`, `default`, `flatten`, `with`), tagged/untagged enums |
| I8 | rust-impl-clap-cli | derive Parser API, builder API, subcommands, value_parser, env vars, shell completions |
| I9 | rust-impl-build-scripts | build.rs, OUT_DIR, `cargo:rerun-if-changed`, code generation, `cargo:rustc-cfg`, `cargo:rustc-link-lib`, conditional compilation |
| I10 | rust-impl-cross-compile | Target triples, `rustup target add`, `cross` crate, conditional compilation `cfg`, `cfg_attr`, linker configuration |
| I11 | rust-impl-testing | `#[test]`, `#[cfg(test)]`, integration tests in tests/, doc tests, `cargo nextest`, criterion benches, `should_panic` |
| I12 | rust-impl-ffi-bindgen | C FFI, bindgen, cbindgen, `extern "C"`, `unsafe extern` (2024), `#[repr(C)]`, opaque types, `BorrowedFd`/`OwnedFd` for fd ownership |
| I13 | rust-impl-no-std | `#![no_std]`, embedded patterns, alloc crate, `#[panic_handler]`, lang items, `#[global_allocator]` |

### errors/ (7 skills)

| ID | Skill name | Scope summary |
|----|-----------|---------------|
| E1 | rust-errors-borrow-checker | E0382 moved value, E0502 mutable+shared borrow, E0596 cannot borrow as mutable, E0500 closure borrow, fix patterns (clone/scope/split) |
| E2 | rust-errors-lifetimes | E0106 missing lifetime, E0623 lifetime mismatch, E0495 cannot infer, E0700 hidden lifetime, common fixes |
| E3 | rust-errors-trait-bounds | E0277 not satisfied, E0599 method not found, E0220 unknown associated type, where-clause fixes, new trait solver (1.84 opt-in) note |
| E4 | rust-errors-async | Send/Sync issues across .await, !Send futures debugging, Pin/Unpin runtime errors, lifetime in async fn, async fn in trait pitfalls |
| E5 | rust-errors-build-link | Linker errors, missing native libs, version conflicts (multiple major versions), `cargo update` tricks, MSRV mismatch |
| E6 | rust-errors-runtime | Panic patterns, `RUST_BACKTRACE`, abort vs unwind, debug-assertions, division by zero, slice index OOB |
| E7 | rust-errors-thiserror-anyhow | When to use which (library vs application), error library patterns, downcast, context, `?` interaction |

### agents/ (3 skills)

| ID | Skill name | Scope summary |
|----|-----------|---------------|
| A1 | rust-agents-orchestrator | Skill router (which rust-* skill applies to which user prompt), cross-skill quality checklist (clippy compliance, rustfmt, doc coverage, MSRV consistency) |
| A2 | rust-agents-code-reviewer | Validation rules for Rust code : idioms, clippy lint categories (correctness/suspicious/style/complexity/perf/pedantic), naming, lint review patterns |
| A3 | rust-agents-compile-fix | Iterate on rustc errors, follow rustc suggestions (E-codes index), MIR-level reasoning hints, when to read the spans vs. ask for help |

## Execution Plan : Batches

Dependency chain : core to syntax to impl to errors to agents. Workers respawn between batches (D-011).

| Batch | Skills | Count | Dependencies | Worker file-scopes |
|-------|--------|-------|--------------|--------------------|
| B1 | C1 rust-core-language-versions, C2 rust-core-memory-model, C3 rust-core-type-system | 3 | none | w1: core-language-versions, w2: core-memory-model, w3: core-type-system |
| B2 | C4 rust-core-async-runtime, C5 rust-core-toolchain, C6 rust-core-stdlib-overview | 3 | B1 | w1: core-async-runtime, w2: core-toolchain, w3: core-stdlib-overview |
| B3 | S1 rust-syntax-ownership, S2 rust-syntax-borrowing, S3 rust-syntax-lifetimes | 3 | B1+B2 | w1: syntax-ownership, w2: syntax-borrowing, w3: syntax-lifetimes |
| B4 | S4 rust-syntax-traits, S5 rust-syntax-generics, S6 rust-syntax-trait-objects | 3 | B3 | w1: syntax-traits, w2: syntax-generics, w3: syntax-trait-objects |
| B5 | S7 rust-syntax-gats, S8 rust-syntax-pattern-matching, S9 rust-syntax-iterators-closures | 3 | B4 | w1: syntax-gats, w2: syntax-pattern-matching, w3: syntax-iterators-closures |
| B6 | S10 rust-syntax-smart-pointers, S11 rust-syntax-async-await, S15 rust-syntax-edition-2024 | 3 | B5 | w1: syntax-smart-pointers, w2: syntax-async-await, w3: syntax-edition-2024 |
| B7 | S12 rust-syntax-macros-declarative, S13 rust-syntax-macros-procedural, S14 rust-syntax-unsafe | 3 | B6 | w1: syntax-macros-declarative, w2: syntax-macros-procedural, w3: syntax-unsafe |
| B8 | I1 rust-impl-cargo-project, I2 rust-impl-workspaces, I3 rust-impl-error-handling | 3 | B7 | w1: impl-cargo-project, w2: impl-workspaces, w3: impl-error-handling |
| B9 | I4 rust-impl-async-tokio, I5 rust-impl-channels, I6 rust-impl-concurrency | 3 | B8 | w1: impl-async-tokio, w2: impl-channels, w3: impl-concurrency |
| B10 | I7 rust-impl-serde, I8 rust-impl-clap-cli, I11 rust-impl-testing | 3 | B9 | w1: impl-serde, w2: impl-clap-cli, w3: impl-testing |
| B11 | I9 rust-impl-build-scripts, I10 rust-impl-cross-compile, I12 rust-impl-ffi-bindgen | 3 | B10 | w1: impl-build-scripts, w2: impl-cross-compile, w3: impl-ffi-bindgen |
| B12 | I13 rust-impl-no-std, E1 rust-errors-borrow-checker, E2 rust-errors-lifetimes | 3 | B11 | w1: impl-no-std, w2: errors-borrow-checker, w3: errors-lifetimes |
| B13 | E3 rust-errors-trait-bounds, E4 rust-errors-async, E5 rust-errors-build-link | 3 | B12 | w1: errors-trait-bounds, w2: errors-async, w3: errors-build-link |
| B14 | E6 rust-errors-runtime, E7 rust-errors-thiserror-anyhow, A1 rust-agents-orchestrator | 3 | B13 | w1: errors-runtime, w2: errors-thiserror-anyhow, w3: agents-orchestrator |
| B15 | A2 rust-agents-code-reviewer, A3 rust-agents-compile-fix | 2 | B14 | w1: agents-code-reviewer, w2: agents-compile-fix |

**Total : 15 batches, 44 skills**

## Shared Quality Rules (apply to every skill agent prompt)

Every worker agent receives these baseline rules in addition to its skill-specific prompt :

```
Workspace: /home/freek/GitHub/Rust-Claude-Skill-Package/
Research input:
  - docs/research/vooronderzoek-rust.md (sections referenced per skill)
  - docs/research/topic-research/rust-<cat>-<topic>-research.md (Phase 4 topic-research, written by an opus agent before this batch)
  - SOURCES.md (approved URLs only, all WebFetch-verified 2026-05-19)
  - REQUIREMENTS.md (quality bar)
  - DECISIONS.md (D-001 through D-012)

Files to create at output dir:
  - SKILL.md (max 500 lines, English, deterministic)
  - references/methods.md (full API surface for this skill's topic)
  - references/examples.md (working code examples, all WebFetched against SOURCES.md)
  - references/anti-patterns.md (minimum 5 anti-patterns with WHY they fail)

YAML frontmatter (REQUIRED, exact format) :
---
name: rust-<cat>-<topic>
description: >
  Use when <specific trigger>.
  Prevents <common mistake>.
  Covers <key topics, version differences>.
  Keywords: <technical terms>, <symptom-based: "borrow error", "doesn't compile">, <plain-language: "how do I", "what is">.
license: MIT
compatibility: "Designed for Claude Code. Requires Rust 1.85+, edition 2024."
metadata:
  author: OpenAEC-Foundation
  version: "1.0"
---

CRITICAL FORMAT RULES:
- Description MUST use folded block scalar `>` (NEVER quoted strings)
- Description MUST start with "Use when..."
- Description MUST include "Keywords:" line with technical + symptom-based + plain-language terms
- Name MUST be kebab-case, max 64 characters

Content rules:
- English-only (D-001)
- Deterministic: "ALWAYS X when Y", "NEVER X because Y". BANNED: "you might consider", "typically", "in most cases"
- Version-explicit: annotate stabilization release (e.g., "stabilized in 1.85") and edition (e.g., "edition 2024 only")
- All code examples verified via WebFetch against SOURCES.md primary sources
- Section headings use `:` not em-dash (em-dashes ALWAYS banned in headings per typografie-regel)
- SKILL.md structure : Quick Reference > Decision Trees > Patterns > Reference Links
- All code targets edition 2024 (D-008)

Cross-skill references:
- Use [[rust-<cat>-<topic>]] notation to point to related skills
- Verify referenced skill exists in skills/source/ tree

Worker lifecycle:
- At start: `tmo task update T-<id> status in_progress`
- At end: `tmo task done T-<id> --output "<git-sha>"`
- Commit per skill: `feat(skill): rust-<cat>-<topic>`
- STAY IDLE in REPL after done-signal. NEVER self-exit / self-quit / self-clear (per L-007 mitigation).

Quality self-check before done:
- `wc -l SKILL.md` < 500
- `node /home/freek/GitHub/Skill-Package-Workflow-Template/scripts/validate-frontmatter.js <skill-dir>` exit 0
- `node /home/freek/GitHub/Skill-Package-Workflow-Template/scripts/validate-language.js <skill-dir>` exit 0
- `node /home/freek/GitHub/Skill-Package-Workflow-Template/scripts/validate-emdash.js <skill-dir>` exit 0
- references/methods.md exists and is non-empty
- references/examples.md exists and is non-empty
- references/anti-patterns.md exists with min 5 entries
```

## Per-Skill Agent Prompts

Each entry below adds the variable parts (research-section refs, scope bullets, special enhancement points). The shared quality rules above apply by reference.

### Batch 1

#### Skill: rust-core-language-versions

```
Output dir: skills/source/rust-core/rust-core-language-versions/
Research input: vooronderzoek-rust.md §1, §13, §14 + topic-research file
Scope:
  - Edition system (2015 / 2018 / 2021 / 2024), what each shipped, when to use which
  - Stability commitment (no breakage on stable channel, opt-in for new editions)
  - MSRV semantics, `rust-version` field in Cargo.toml, MSRV-aware resolver (1.84)
  - Version matrix: 1.65 GATs, 1.75 AFIT+RPITIT, 1.80 LazyLock, 1.81 core::error, 1.82 precise capturing, 1.83 const refs to statics, 1.84 strict provenance + MSRV resolver + new trait solver opt-in, 1.85 edition 2024 stable + async closures, 1.86 trait upcasting, 1.87 asm! jumps
  - Identity: no GC, ownership-based safety, zero-cost abstractions, monomorphization
  - Channel model (stable/beta/nightly), release cadence (6-week)
  - Edition migration command: `cargo fix --edition`
Sources to verify: rust-blog 1.65, 1.75, 1.80-1.87 releases, edition-guide root, Cargo manifest section
Special: Reference [[rust-syntax-edition-2024]] for edition 2024 specifics. Quick-reference table per release.
```

#### Skill: rust-core-memory-model

```
Output dir: skills/source/rust-core/rust-core-memory-model/
Research input: vooronderzoek-rust.md §2 + topic-research file
Scope:
  - Ownership rules: one owner, ownership-transfers-via-move, drop-at-scope-end
  - Move vs copy vs clone: Copy trait, Clone trait, deep vs shallow
  - RAII: Drop trait, drop order in structs/enums/tuples, panic-during-drop
  - Stack vs heap: where what lives, alignment, niche optimization
  - Box/Rc/Arc semantics overview: when each applies, multi-threading boundary
  - Interior mutability category: Cell vs RefCell vs Mutex vs UnsafeCell, sound vs unsound
  - Send/Sync overview: auto-traits, when implemented, raw-ptr holes
Sources to verify: book ch04-01 ownership, book ch04-02 references, std/marker/special-types-and-traits, std/sync overview
Special: Cross-reference [[rust-syntax-ownership]] [[rust-syntax-borrowing]] [[rust-syntax-smart-pointers]]. This is the conceptual overview; syntax-* skills cover mechanics.
```

#### Skill: rust-core-type-system

```
Output dir: skills/source/rust-core/rust-core-type-system/
Research input: vooronderzoek-rust.md §3 + topic-research file
Scope:
  - Nominal typing, type identity rules
  - ZST (zero-sized types): unit, marker, PhantomData, optimization implications
  - Repr attributes: default Rust, C, transparent, packed, align, when each is appropriate
  - Niche optimization: NonZeroU32, Option<NonNull<T>>, layout guarantees
  - Primitives: integer types, float types, bool, char, never type !, ()
  - Never type: divergence, ! coercion (edition 2024 fallback change)
  - Type-state pattern overview: phantom data driving compile-time state
  - Const generics overview: N: usize, expressions stabilized progressively
Sources to verify: reference types pages, reference special-types-and-traits, edition-2024 never-type-fallback
Special: Reference forward to [[rust-syntax-generics]] for const generic details. Layout examples must cite repr docs.
```

### Batch 2

#### Skill: rust-core-async-runtime

```
Output dir: skills/source/rust-core/rust-core-async-runtime/
Research input: vooronderzoek-rust.md §6, §7 + topic-research file
Scope:
  - Future trait: poll method, Poll::Ready/Pending, idempotency contract
  - Waker contract: wake invariants, who wakes
  - Executor model: spawning, polling, work-stealing
  - Send across .await: !Send futures, holding non-Send across await
  - Pin/Unpin overview: pinning guarantee, self-referential futures
  - Runtime choice matrix: tokio (multi-thread default), async-std, smol, embassy (embedded)
  - Structured concurrency overview: JoinSet, parent-child task lifetime
Sources to verify: std/future/trait.Future, std/pin, async-book chapters, tokio docs root
Special: This is the executor-agnostic conceptual skill. [[rust-impl-async-tokio]] covers tokio-specific patterns. [[rust-syntax-async-await]] covers the .await keyword mechanics.
```

#### Skill: rust-core-toolchain

```
Output dir: skills/source/rust-core/rust-core-toolchain/
Research input: vooronderzoek-rust.md §12 + topic-research file
Scope:
  - rustup: channels (stable/beta/nightly), components (rustfmt/clippy/rust-src/rust-analyzer), `rustup target add`, override files (rust-toolchain.toml), self-update
  - cargo: most-used subcommands (build/run/test/check/clippy/fmt/doc/update/publish/install/tree/expand)
  - rustc: edition flag, target triple, optimization levels (-C opt-level), debug info, codegen-units
  - clippy: 7 lint categories (correctness/suspicious/style/complexity/perf/pedantic/nursery/restriction), allow/warn/deny attributes
  - rustfmt: edition-aware, rustfmt.toml options, stable vs unstable options
  - MSRV management: `rust-version` field, MSRV-aware resolver (1.84)
Sources to verify: rustup toolchains, Cargo book, clippy lint categories, rustfmt docs
Special: Decision tree for "which toolchain action when". Include `rust-toolchain.toml` example.
```

#### Skill: rust-core-stdlib-overview

```
Output dir: skills/source/rust-core/rust-core-stdlib-overview/
Research input: vooronderzoek-rust.md §15 + topic-research file
Scope:
  - std::collections: Vec, HashMap (RandomState hash-DoS resilience), BTreeMap, VecDeque, HashSet, BTreeSet, LinkedList, BinaryHeap
  - std::sync: Arc, Mutex, RwLock, atomic, Once, OnceLock (1.70), LazyLock (1.80), Barrier, Condvar
  - std::io: Read/Write/Seek traits, BufReader/BufWriter, stdout/stderr/stdin, io::Result
  - std::fs: File, read/write helpers, metadata, permissions
  - std::process: Command, Stdio, Child, exit codes
  - std::thread: spawn, scoped (1.63+), Builder, JoinHandle
  - std::time: Duration, Instant, SystemTime, sleep
  - std::path: Path, PathBuf, components
  - std::env: args, vars, var, current_dir
  - std::ffi: CString, CStr, OsString, OsStr
  - Prelude: what is auto-imported, edition differences
  - core vs std vs alloc split; no_std mention
  - hashbrown as HashMap implementation
Sources to verify: std root, std/collections, std/sync, std/io, std/fs, std/thread, std/time
Special: Map of "I need X to do Y, which std module" decision table. Mention [[rust-impl-no-std]] for no_std switch.
```

### Batch 3

#### Skill: rust-syntax-ownership

```
Output dir: skills/source/rust-syntax/rust-syntax-ownership/
Research input: vooronderzoek-rust.md §2 + topic-research file
Scope:
  - Ownership rules: each value has one owner, ownership transferred via move, dropped at scope end
  - Move semantics: by-value transfers ownership; assignment, function args, return values, destructuring
  - Copy trait: when implemented (primitives, fixed-size tuples of Copy, &T), why String/Vec/Box are NOT Copy
  - Clone trait: explicit clone() call, deep copy semantics, derive(Clone)
  - Scope-based drop: drop runs at scope end in reverse declaration order; explicit `drop()` function
  - Ownership transfer patterns: builder, into-impl, by-value method receivers
  - Partial moves: moving out of fields, restoring or splitting
Sources to verify: book ch04-01, std::marker::Copy, std::clone::Clone, std::ops::Drop
Special: Minimum 5 anti-patterns including "unnecessary clone() to silence borrow checker" (Clippy `redundant_clone`). Decision tree: move vs borrow vs clone.
```

#### Skill: rust-syntax-borrowing

```
Output dir: skills/source/rust-syntax/rust-syntax-borrowing/
Research input: vooronderzoek-rust.md §2 + topic-research file
Scope:
  - `&T` (shared) vs `&mut T` (exclusive) reference rules
  - NLL (non-lexical lifetimes): borrow ends at last use, not at scope end
  - Two-phase borrows: how `vec.push(vec.len())` compiles despite apparent conflict
  - Reborrowing: `&mut *r` patterns, why methods often reborrow implicitly
  - Splitting borrows: borrowing different struct fields disjointly, `split_at_mut`
  - Interior mutability: Cell (Copy), RefCell (runtime-checked), Mutex (thread-safe), UnsafeCell (foundation)
  - When to use & vs &mut vs owned
Sources to verify: book ch04-02, std/cell, std/sync/struct.Mutex
Special: Common errors must reference [[rust-errors-borrow-checker]]. Show NLL behavior with explicit examples.
```

#### Skill: rust-syntax-lifetimes

```
Output dir: skills/source/rust-syntax/rust-syntax-lifetimes/
Research input: vooronderzoek-rust.md §5 + topic-research file
Scope:
  - Explicit annotations: `'a`, generic over lifetime
  - 3 elision rules (function signatures): single input gets single output, self-method, etc.
  - `'static`: meaning in T: 'static (lives for program) vs &'static T (reference)
  - HRTB (higher-rank trait bounds): `for<'a> Fn(&'a T) -> &'a R`
  - Lifetime subtyping: 'a: 'b means 'a outlives 'b
  - Variance: covariant (&'a T), contravariant (fn(&'a T)), invariant (&mut 'a T, Cell<&'a T>)
  - Edition 2024 RPIT lifetime capture: precise capture changes
Sources to verify: reference lifetime-elision, reference subtyping, edition-2024 RPIT capture page
Special: Decision tree "do I need to write a lifetime here". Cross-ref [[rust-errors-lifetimes]] for compile errors. Cover variance with worked examples.
```

### Batch 4

#### Skill: rust-syntax-traits

```
Output dir: skills/source/rust-syntax/rust-syntax-traits/
Research input: vooronderzoek-rust.md §4 + topic-research file
Scope:
  - Trait definition syntax, required vs provided (default) methods
  - Supertraits: `trait Foo: Bar`, implications
  - Marker traits: Send, Sync, Sized, Copy, Unpin
  - Blanket impls: `impl<T: Trait> AnotherTrait for T`
  - Sealed trait pattern: making a trait extensible only by the defining crate
  - Inherent impl vs trait impl, multiple impl blocks on same type
  - Orphan rule + coherence: cannot impl foreign trait for foreign type, exceptions (newtype wrapper)
  - `derive` macros: auto-derive Copy/Clone/Debug/PartialEq/Eq/Hash/Default
Sources to verify: reference items/traits, reference items/implementations, reference special-types-and-traits
Special: Decision tree "trait impl vs inherent impl". Include sealed-trait pattern with code. Anti-patterns include orphan-rule violations.
```

#### Skill: rust-syntax-generics

```
Output dir: skills/source/rust-syntax/rust-syntax-generics/
Research input: vooronderzoek-rust.md §3, §4 + topic-research file
Scope:
  - Type parameters: `fn foo<T>()`, `struct Foo<T>`, `impl<T> Foo<T>`
  - Trait bounds: `T: Trait`, multiple bounds with +, `where` clauses for readability
  - Monomorphization: code-size implications, when to prefer dyn Trait
  - Const generics: `N: usize`, restrictions, where you can/cannot use them
  - Generic lifetime parameters mixed with type parameters
  - Default generic types: `<T = Default>`
  - Phantom data with generics
Sources to verify: book ch10 generics, reference generic-params
Special: Cross-ref [[rust-syntax-trait-objects]] for dyn vs impl decision. Show monomorphization with `cargo expand` example or asm hint.
```

#### Skill: rust-syntax-trait-objects

```
Output dir: skills/source/rust-syntax/rust-syntax-trait-objects/
Research input: vooronderzoek-rust.md §4 + topic-research file
Scope:
  - `dyn Trait`: type-erased trait object, vtable representation
  - Object safety rules: methods must be dispatchable (no generics on methods, no Sized requirement)
  - `impl Trait` (RPIT) vs `dyn Trait`: when to use which
  - Trait upcasting (1.86): `&dyn Sub` to `&dyn Super` now works
  - Precise capturing (1.87): `+ use<'a, T>` in trait definitions
  - Sized requirements: `dyn Trait` is unsized, needs &/Box/Rc/Arc
Sources to verify: reference items/traits (object-safety section), rust-blog 1.86, rust-blog 1.87
Special: Decision table "impl Trait vs dyn Trait vs concrete type". Show vtable layout conceptually. Include upcasting examples (1.86) and precise capturing (1.87).
```

### Batch 5

#### Skill: rust-syntax-gats

```
Output dir: skills/source/rust-syntax/rust-syntax-gats/
Research input: vooronderzoek-rust.md §3, §4 + topic-research file
Scope:
  - GATs (Generic Associated Types) stabilized 1.65
  - Lifetime GATs: `type Item<'a>` in trait
  - `LendingIterator` pattern: returning data borrowed from self
  - Callback registries with GATs
  - Type-parameter-by-lifetime pattern
  - When you need GATs vs when associated types suffice
  - Common compile-error patterns and fixes for GAT bounds
Sources to verify: rust-blog 1.65 release, reference items/associated-items
Special: At least 3 worked patterns beyond LendingIterator. Include error messages for missing where-clauses.
```

#### Skill: rust-syntax-pattern-matching

```
Output dir: skills/source/rust-syntax/rust-syntax-pattern-matching/
Research input: vooronderzoek-rust.md §15 + topic-research file
Scope:
  - `match` expressions: exhaustiveness, arm-order, wildcards
  - `if let` and `let else` (1.65)
  - `if let` chains (edition 2024 stabilization in 1.88, partially in 2024 edition)
  - Destructuring: tuples, structs, enums, references, slices
  - `ref` and `ref mut` keywords
  - Or-patterns: `A | B`, exhaustiveness implications
  - Guards: `match x { y if cond => ... }`
  - Bindings: `name @ pattern`
  - `..` rest pattern
Sources to verify: book ch06 enums, book ch18 patterns, reference patterns
Special: Decision tree "if let vs match vs let else". Show exhaustiveness compile errors.
```

#### Skill: rust-syntax-iterators-closures

```
Output dir: skills/source/rust-syntax/rust-syntax-iterators-closures/
Research input: vooronderzoek-rust.md §15 + topic-research file
Scope:
  - Iterator trait: `next()`, associated `Item`
  - Adapters: map, filter, take, skip, fold, reduce, collect, sum, count, enumerate, zip, chain
  - Lazy evaluation: adapters do nothing until consumed
  - `collect::<Vec<_>>()` turbofish patterns
  - Custom Iterator impl: `fn next(&mut self) -> Option<Self::Item>`
  - IntoIterator vs Iterator
  - Closure types: `Fn` (multiple call, shared borrows), `FnMut` (multiple call, mut borrows), `FnOnce` (single call, by-value)
  - `move` closures, capture rules (edition 2021 disjoint captures)
  - Closure type inference, when type annotations needed
  - Async closures (1.85): `async || {}`
  - Returning closures: `Box<dyn Fn(...)>`, `impl Fn(...)` (RPIT)
Sources to verify: book ch13 closures, std::iter, std::ops::Fn*
Special: Decision tree Fn/FnMut/FnOnce. Show disjoint-capture difference between editions. Include async-closure examples.
```

### Batch 6

#### Skill: rust-syntax-smart-pointers

```
Output dir: skills/source/rust-syntax/rust-syntax-smart-pointers/
Research input: vooronderzoek-rust.md §2 + topic-research file
Scope:
  - Box<T>: heap allocation, recursive types, trait objects, `Box::leak`
  - Rc<T>: single-threaded reference counting, `Rc::clone`, `Rc::strong_count`, `Weak<T>`
  - Arc<T>: thread-safe reference counting, when to prefer over Rc
  - RefCell<T>: runtime-checked borrows, single-threaded
  - Cell<T>: Copy interior mutability
  - OnceCell, OnceLock (1.70), LazyLock (1.80)
  - Pin<P> overview (deep ref in [[rust-syntax-async-await]])
  - Weak<T>: breaking cycles
  - Common combinations: `Rc<RefCell<T>>`, `Arc<Mutex<T>>`, `Arc<RwLock<T>>`
Sources to verify: book ch15 smart pointers, std::rc, std::sync (Arc), std::cell, std::pin (overview)
Special: Decision tree pointer-by-need. Anti-patterns include `Arc<Mutex<T>>` when atomic suffices.
```

#### Skill: rust-syntax-async-await

```
Output dir: skills/source/rust-syntax/rust-syntax-async-await/
Research input: vooronderzoek-rust.md §6, §7 + topic-research file
Scope:
  - `async fn`: desugaring to `impl Future`
  - `.await`: yields back to executor, suspension point
  - Async blocks: `async { ... }`
  - AFIT (Async Functions In Traits, 1.75)
  - RPITIT (Return Position Impl Trait In Traits, 1.75)
  - Async closures (1.85): `async || { ... }`
  - Future contract: poll idempotency, waker invariant
  - Pin/Unpin deep reference in references/pinning.md: pinning guarantee, structural vs non-structural projection, Pin<Box<T>>
  - Cancellation via drop: how drop on Future is cancel
  - Holding non-Send across .await: compile errors and fixes
  - Edition 2024 RPIT lifetime capture interaction
Sources to verify: std::future::Future, std::pin, async-book, rust-blog 1.75, rust-blog 1.85
Special: `references/pinning.md` MUST be deep (300+ lines): Pin guarantees, projection rules, common pinning errors. Anti-patterns include `block_on` inside tokio runtime.
```

#### Skill: rust-syntax-edition-2024

```
Output dir: skills/source/rust-syntax/rust-syntax-edition-2024/
Research input: vooronderzoek-rust.md §13 + topic-research file
Scope:
  - Migration path: `cargo fix --edition` workflow
  - RPIT lifetime capture: precise opt-in via `+ use<'a, T>` and default capture change
  - Never type fallback: ! becomes ! instead of () (semantics change)
  - `unsafe extern`: extern blocks must be marked unsafe in 2024
  - `unsafe(no_mangle)` / `unsafe(link_section)`: unsafe attribute requirements
  - `expr` fragment specifier: now accepts ranges, underscores
  - Prelude additions in 2024
  - `unsafe_op_in_unsafe_fn` lint: warn-by-default in 2024
  - `if let` chain stabilization
  - Reserved syntax: `gen` blocks (status check)
  - `tail_expr_drop_order` change
  - `rust_2024_compatibility` lint group
Sources to verify: edition-guide rust-2024 root, RPIT-lifetime-capture, never-type-fallback, rust-blog 1.85
Special: Side-by-side "pre-2024 vs 2024" code examples for each change. Migration checklist.
```

### Batch 7

#### Skill: rust-syntax-macros-declarative

```
Output dir: skills/source/rust-syntax/rust-syntax-macros-declarative/
Research input: vooronderzoek-rust.md §8 + topic-research file
Scope:
  - `macro_rules!` declaration syntax
  - Fragment specifiers: `ident`, `expr`, `ty`, `pat`, `path`, `block`, `stmt`, `item`, `tt`, `meta`, `vis`, `literal`, `lifetime`
  - Repetition: `$(...)+`, `$(...)*`, separators
  - Hygiene: macro-defined identifiers don't clash with caller
  - `$crate`: refers to defining crate
  - Recursion patterns: TT-munching
  - `macro_rules!` import scoping
  - 2024 edition `expr` fragment widening
Sources to verify: reference macros-by-example, The Little Book of Rust Macros
Special: 5+ pattern recipes (count, replace, builder). Anti-patterns: unhygienic identifier capture, missing `$crate`.
```

#### Skill: rust-syntax-macros-procedural

```
Output dir: skills/source/rust-syntax/rust-syntax-macros-procedural/
Research input: vooronderzoek-rust.md §8 + topic-research file
Scope:
  - Three kinds: derive, attribute, function-like
  - `proc_macro` crate (compiler-side), `proc_macro2` (testable wrapper)
  - `syn` for parsing, `quote!` for generating TokenStream
  - Crate setup: `proc-macro = true` in Cargo.toml, separate proc-macro crate from API crate
  - Span-aware error reporting: `syn::Error`, `compile_error!`
  - Hygiene differences from declarative macros
  - Re-exporting macros from a parent crate
Sources to verify: reference procedural-macros, syn docs, quote docs
Special: Full worked derive macro example. Mention `#[diagnostic::do_not_recommend]` (1.85) for shaping errors.
```

#### Skill: rust-syntax-unsafe

```
Output dir: skills/source/rust-syntax/rust-syntax-unsafe/
Research input: vooronderzoek-rust.md §9 + topic-research file
Scope:
  - 8 superpowers (post-2024 enumeration): deref raw pointer, call unsafe fn, access mut static, impl unsafe trait, access union field, unsafe extern blocks, target_feature, unsafe attributes (no_mangle, link_section, etc.)
  - UB enumeration: dangling refs, mutable aliasing, uninit memory in invalid value, data races, calling fn with wrong signature, breaking `!Send`/`!Sync`, breaking invariants of Unpin, etc.
  - Strict provenance APIs (1.84): `expose_provenance`, `with_addr`, `map_addr`, `addr_of!`/`addr_of_mut!`
  - `unsafe_op_in_unsafe_fn` lint warn-by-default in 2024: every unsafe op inside unsafe fn needs its own unsafe block
  - miri verification: how to run, what it detects
  - Soundness contracts: documenting what a caller must guarantee
  - Raw pointers vs references: when each is appropriate
  - Common unsafe primitives: `transmute` (use sparingly), `MaybeUninit`, `UnsafeCell`
Sources to verify: rustonomicon, reference unsafety, reference behavior-considered-undefined, rust-blog 1.84
Special: Decision tree "do I need unsafe". Anti-patterns: dereferencing dangling ptr, transmute between incompatible types. The 8-superpowers table.
```

### Batch 8

#### Skill: rust-impl-cargo-project

```
Output dir: skills/source/rust-impl/rust-impl-cargo-project/
Research input: vooronderzoek-rust.md §11 + topic-research file
Scope:
  - `cargo new` vs `cargo init`, lib vs bin
  - Cargo.toml structure: [package], [dependencies], [dev-dependencies], [build-dependencies], [target.<triple>.dependencies]
  - Version requirements: caret, tilde, exact, wildcards
  - Features: additive principle, `dep:` prefix, weak `?` deps, default feature, `--no-default-features`
  - Profiles: dev (debug-assertions, opt-level=0), release (opt-level=3), test, bench, custom profiles
  - `[patch]` and `[replace]` sections
  - `[lints]` table: package-level lint config (recent stabilization)
  - MSRV-aware resolver (1.84): `resolver = "3"`, `rust-version` in package
  - `package` metadata: name, version, edition, rust-version, license, repository
Sources to verify: Cargo manifest, Cargo features, Cargo profiles, rust-blog 1.84
Special: Decision table "additive feature vs cfg vs target.cfg-dependencies". Show `[lints]` table example.
```

#### Skill: rust-impl-workspaces

```
Output dir: skills/source/rust-impl/rust-impl-workspaces/
Research input: vooronderzoek-rust.md §11 + topic-research file
Scope:
  - Virtual workspace: top-level Cargo.toml with `[workspace]` and no `[package]`
  - Workspace inheritance: `workspace = true` in member crates, `[workspace.dependencies]`, `[workspace.package]`, `[workspace.lints]`
  - Member discovery: `members = []`, `default-members`, `exclude`
  - Shared target directory implications
  - Resolver versions 2 and 3: when each matters
  - Member-specific dependencies, dev vs prod scope
Sources to verify: Cargo workspaces reference
Special: Full workspace example with 3 members + shared deps. Anti-patterns: dependency drift between members.
```

#### Skill: rust-impl-error-handling

```
Output dir: skills/source/rust-impl/rust-impl-error-handling/
Research input: vooronderzoek-rust.md §10 + topic-research file
Scope:
  - Result<T, E> vs Option<T>: when each fits
  - `?` operator: From conversion chain, function return type requirement
  - Custom error types: enum errors, struct errors
  - From impls for error conversion
  - `Error` trait (std::error::Error, core::error::Error since 1.81)
  - Error context patterns: source chain
  - Panic vs Result: which to choose
  - Result combinators: map, map_err, and_then, or_else, ok_or
Sources to verify: std::result, std::error, book ch9
Special: Decision tree Result vs panic. Reference [[rust-errors-thiserror-anyhow]] for library choice.
```

### Batch 9

#### Skill: rust-impl-async-tokio

```
Output dir: skills/source/rust-impl/rust-impl-async-tokio/
Research input: vooronderzoek-rust.md §7 + topic-research file
Scope:
  - Runtime setup: `#[tokio::main]`, `tokio::runtime::Runtime::new`, current_thread vs multi_thread
  - `tokio::spawn` vs `spawn_blocking` vs `task::block_in_place`
  - JoinHandle: abort, .await, abort_handle
  - `select!` macro: branches, biased mode, fallback
  - Timeouts: `tokio::time::timeout`
  - Cancellation: drop-cancel semantics
  - `JoinSet`: structured concurrency, ordered/unordered joining
  - Task-local storage: `tokio::task_local!`
  - Blocking-in-async detection (RUSTFLAGS for runtime panics)
Sources to verify: tokio docs root, tokio::task::JoinHandle, tokio::sync, tokio JoinSet
Special: Decision tree spawn vs spawn_blocking. JoinSet structured-concurrency example.
```

#### Skill: rust-impl-channels

```
Output dir: skills/source/rust-impl/rust-impl-channels/
Research input: vooronderzoek-rust.md §7, §15 + topic-research file
Scope:
  - std::sync::mpsc: Sender/Receiver, sync_channel (bounded), send/recv blocking
  - tokio::sync::mpsc: async-aware, bounded/unbounded
  - tokio::sync::oneshot: single-value
  - tokio::sync::broadcast: fan-out
  - tokio::sync::watch: latest-value
  - crossbeam-channel: lock-free, select! support, bounded/unbounded
  - flume: alternative with select! support
  - Backpressure patterns: bounded channels, .send().await vs try_send
Sources to verify: std::sync::mpsc, tokio::sync (all four channel modules)
Special: Decision table "which channel for which pattern". Show backpressure with bounded mpsc.
```

#### Skill: rust-impl-concurrency

```
Output dir: skills/source/rust-impl/rust-impl-concurrency/
Research input: vooronderzoek-rust.md §15 + topic-research file
Scope:
  - Arc<Mutex<T>>: thread-safe shared mutable state
  - Arc<RwLock<T>>: many-readers-or-one-writer
  - Atomics: AtomicBool, AtomicUsize, AtomicPtr, etc.; Ordering enum (Relaxed/Acquire/Release/AcqRel/SeqCst)
  - Mutex poisoning, lock() Result handling
  - parking_lot::Mutex vs std::sync::Mutex (no poisoning, faster on contention)
  - Lock ordering for deadlock prevention
  - Scoped threads (std::thread::scope, 1.63+)
  - thread-local storage (thread_local!)
  - Compare-and-swap patterns
Sources to verify: std::sync (Arc, Mutex, RwLock, atomic), std::thread scope
Special: Decision tree "Mutex vs RwLock vs atomic". Lock-ordering anti-pattern with example.
```

### Batch 10

#### Skill: rust-impl-serde

```
Output dir: skills/source/rust-impl/rust-impl-serde/
Research input: vooronderzoek-rust.md §16 + topic-research file
Scope:
  - Serialize/Deserialize derives
  - Container attributes: rename_all, deny_unknown_fields, transparent, default
  - Field attributes: rename, skip, skip_serializing_if, default, with, serialize_with, deserialize_with, flatten, alias
  - Enum representations: externally-tagged (default), internally-tagged (tag = ""), adjacently-tagged (tag, content), untagged
  - Custom impl: when derive isn't enough
  - serde_json common patterns
  - serde + TOML, YAML, bincode, MessagePack (crate selection)
  - Borrowing in deserialize: `&'a str` with `serde(borrow)`
Sources to verify: serde.rs container attrs, field attrs, enum representations
Special: Cookbook of common scenarios. Anti-patterns: forgetting `serde(borrow)`, untagged with overlapping fields.
```

#### Skill: rust-impl-clap-cli

```
Output dir: skills/source/rust-impl/rust-impl-clap-cli/
Research input: vooronderzoek-rust.md §16 + topic-research file
Scope:
  - derive Parser API: `#[derive(Parser)]`, `Args`, `Subcommand`, `ValueEnum`
  - Builder API: when derive is insufficient
  - Subcommands: nested commands, ambiguity resolution
  - value_parser: custom parsers, ranges
  - Environment variable fallback: `env`
  - Arg defaults: `default_value`, `default_value_t`
  - Required vs optional, multiple values
  - Shell completions: `clap_complete` crate, generation
  - `Args` for shared argument groups
Sources to verify: docs.rs/clap, clap derive guide
Special: Full subcommand example. Decision table derive vs builder.
```

#### Skill: rust-impl-testing

```
Output dir: skills/source/rust-impl/rust-impl-testing/
Research input: vooronderzoek-rust.md §17 + topic-research file
Scope:
  - `#[test]` unit tests in same file
  - `#[cfg(test)]` module convention
  - Integration tests in `tests/` directory: each file is a separate crate
  - Doc tests: ```rust ```` in /// comments, `cargo test --doc`
  - `#[should_panic]`, `#[should_panic(expected = "...")]`
  - `#[ignore]` for slow tests, `cargo test -- --ignored`
  - `cargo nextest run`: faster runner alternative
  - Property testing with proptest or quickcheck (mention)
  - Snapshot testing with insta (mention)
  - Criterion for benchmarks
  - Test fixtures and helpers, common module
Sources to verify: book ch11 testing, Cargo book test section
Special: Decision tree "unit vs integration vs doc test". Show `tests/` layout.
```

### Batch 11

#### Skill: rust-impl-build-scripts

```
Output dir: skills/source/rust-impl/rust-impl-build-scripts/
Research input: vooronderzoek-rust.md §11 + topic-research file
Scope:
  - build.rs basics: runs before package compile, OUT_DIR
  - Directives: `cargo:rerun-if-changed=PATH`, `cargo:rerun-if-env-changed=VAR`, `cargo:rustc-cfg=KEY[=VALUE]`, `cargo:rustc-env=KEY=VALUE`, `cargo:rustc-link-lib`, `cargo:rustc-link-search`, `cargo:warning=`
  - Generating code into OUT_DIR (include! pattern)
  - Linking native libraries
  - bindgen workflow in build.rs for C FFI
  - Conditional compilation based on detection
  - Stamp files / caching considerations
Sources to verify: Cargo build-scripts reference
Special: Full build.rs example doing code-gen + native lib link. Anti-pattern: missing rerun-if-changed causing stale builds.
```

#### Skill: rust-impl-cross-compile

```
Output dir: skills/source/rust-impl/rust-impl-cross-compile/
Research input: vooronderzoek-rust.md §17, §19 + topic-research file
Scope:
  - Target triples: format (arch-vendor-os-env), common ones (x86_64-unknown-linux-gnu, aarch64-apple-darwin, x86_64-pc-windows-msvc, wasm32-unknown-unknown, etc.)
  - `rustup target add <triple>`
  - `cargo build --target <triple>`
  - `cross` crate: containerized cross-compilation
  - Conditional compilation: `cfg(target_os = "linux")`, `cfg(target_arch = "x86_64")`, `cfg(target_pointer_width = "64")`, `cfg(target_feature = "...")`
  - `cfg_attr`: applying attributes conditionally
  - .cargo/config.toml: per-target linker, runner
  - Building for musl, static linking
Sources to verify: rustc target triples, Cargo config, rustup target add
Special: Decision tree target choice. Common pitfalls: missing linker, sysroot mismatches.
```

#### Skill: rust-impl-ffi-bindgen

```
Output dir: skills/source/rust-impl/rust-impl-ffi-bindgen/
Research input: vooronderzoek-rust.md §17 + topic-research file
Scope:
  - C FFI basics: `extern "C"`, `#[repr(C)]`, `#[no_mangle]`
  - 2024 edition: `unsafe extern` blocks, `unsafe(no_mangle)` attribute requirement
  - bindgen: auto-generating Rust bindings from C headers
  - cbindgen: generating C headers from Rust API
  - Opaque types: pointer-to-incomplete-type pattern
  - String passing: CString/CStr, *const c_char
  - Error handling across FFI: return codes vs out-params
  - Callback patterns: function pointers, Box<dyn Fn> via raw ptr
  - `BorrowedFd`/`OwnedFd`/`AsFd`/`AsRawFd` for unix file descriptor safety
  - Drop guards for foreign resources
Sources to verify: nomicon FFI, std::os::fd, reference items/external-blocks
Special: Reference [[rust-syntax-unsafe]]. Show unsafe extern block (2024). bindgen and cbindgen build.rs setup.
```

### Batch 12

#### Skill: rust-impl-no-std

```
Output dir: skills/source/rust-impl/rust-impl-no-std/
Research input: vooronderzoek-rust.md §17 + topic-research file
Scope:
  - `#![no_std]` crate attribute: disables std, opts into core only
  - core crate: subset of std (no allocation, no I/O, no OS APIs)
  - alloc crate: adds Vec/String/Box/Rc/Arc when allocator available
  - `extern crate alloc;` and `use alloc::*`
  - `#[panic_handler]`: required when not std
  - `#[global_allocator]` hook
  - Lang items: when needed in embedded
  - cargo features: `default = ["std"]` pattern, `no_std` users with `default-features = false`
  - Testing no_std crates: separate test crate using std
Sources to verify: reference no-std, alloc crate docs
Special: Crate-level pattern: optional std feature for hybrid library. Anti-patterns: forgetting `#[panic_handler]`.
```

#### Skill: rust-errors-borrow-checker

```
Output dir: skills/source/rust-errors/rust-errors-borrow-checker/
Research input: vooronderzoek-rust.md §18 + topic-research file
Scope:
  - E0382 use of moved value: causes, fixes (clone, restructure, take(), mem::replace)
  - E0502 mutable+immutable borrow at same time: scope reduction, NLL exploitation
  - E0596 cannot borrow as mutable: missing mut keyword, mut method receiver
  - E0500 closure borrow conflict
  - E0499 multiple mutable borrows: lifetime tightening
  - E0716 temporary value dropped while borrowed
  - Common fix patterns: introduce binding, split borrow, clone, refactor
Sources to verify: error-codes index E0382/E0502/E0596/E0500/E0499/E0716
Special: Side-by-side error message and fix for each code. Minimum 8 fix patterns.
```

#### Skill: rust-errors-lifetimes

```
Output dir: skills/source/rust-errors/rust-errors-lifetimes/
Research input: vooronderzoek-rust.md §5, §18 + topic-research file
Scope:
  - E0106 missing lifetime specifier: elision fails, must annotate
  - E0623 lifetime mismatch: input/output disagree
  - E0495 cannot infer appropriate lifetime: under-constrained
  - E0700 hidden lifetime captures (RPIT) in 2021 vs 2024
  - E0759 lifetime of reference outlives lifetime of borrowed content
  - Common fix patterns: explicit annotation, HRTB, 'static bound, restructure to remove borrow
Sources to verify: error-codes index, reference lifetime-elision
Special: 2024 RPIT capture errors require new fix pattern (`use<'a, T>` syntax). Cross-ref [[rust-syntax-lifetimes]].
```

### Batch 13

#### Skill: rust-errors-trait-bounds

```
Output dir: skills/source/rust-errors/rust-errors-trait-bounds/
Research input: vooronderzoek-rust.md §4, §18 + topic-research file
Scope:
  - E0277 trait bound not satisfied: where-clause, missing derive, blanket impl reasoning
  - E0599 method not found: trait not in scope, missing import, autoderef
  - E0220 associated type not found
  - E0308 type mismatch (often trait-related)
  - E0282 type inference failure
  - New trait solver (1.84 opt-in): different error messages, sometimes different behavior
  - Common fix patterns: add `use` for trait, add bound to generic, derive missing trait
Sources to verify: error-codes index, rust-blog 1.84
Special: Decision tree "missing where-clause vs missing impl". Note new trait solver as opt-in flag.
```

#### Skill: rust-errors-async

```
Output dir: skills/source/rust-errors/rust-errors-async/
Research input: vooronderzoek-rust.md §6, §18 + topic-research file
Scope:
  - Future is not Send: holding non-Send across .await; common culprits: MutexGuard, Rc, RefCell borrow
  - Cannot move out of pinned value
  - !Unpin future stored on stack
  - Lifetime errors in async fn: signature elision pitfalls
  - Async fn in trait pitfalls (AFIT): dyn dispatch via async_trait crate when needed
  - Tokio blocking-in-async panic detection
  - `block_on` in another runtime
Sources to verify: async-book, rust-blog 1.75 AFIT, tokio docs blocking warning
Special: Fix patterns: scope MutexGuard to before .await, use tokio::sync::Mutex, refactor with channels.
```

#### Skill: rust-errors-build-link

```
Output dir: skills/source/rust-errors/rust-errors-build-link/
Research input: vooronderzoek-rust.md §11, §19 + topic-research file
Scope:
  - "linker `cc` not found": install build essentials per OS
  - "undefined reference to": missing -lXXX, library order, rustc-link-lib in build.rs
  - "could not find native static library": rustc-link-search path
  - Duplicate symbol from multiple major versions in dep tree: `cargo tree -d`, [patch], unify versions
  - MSRV mismatch: dependency requires newer rustc, options (update toolchain or pin dependency)
  - Feature unification surprises: enabling a feature in one place enables for all consumers
  - `cargo update -p` for specific package upgrade
  - Build cache corruption: cargo clean
Sources to verify: Cargo features (unification), Cargo dependencies, rustc linker options
Special: Decision tree for each linker error class. Anti-patterns: globally enabling a feature inadvertently.
```

### Batch 14

#### Skill: rust-errors-runtime

```
Output dir: skills/source/rust-errors/rust-errors-runtime/
Research input: vooronderzoek-rust.md §18 + topic-research file
Scope:
  - Panic mechanics: panic! macro, unwind vs abort, drop during unwind
  - `RUST_BACKTRACE=1` / `full`: how to read a backtrace
  - debug-assertions: enabled in dev profile, disabled in release
  - Integer overflow: wraps in release by default, panic in dev (configurable via overflow-checks)
  - Division by zero: integer panic, float NaN/inf
  - Slice index out of bounds: panic vs `.get()`
  - panic = "abort" in profiles: tradeoffs (no unwind, smaller binary, no Drop guarantee on panic)
  - catch_unwind for FFI boundaries
  - `process::abort` vs `process::exit`
Sources to verify: std::panic, std::process, Cargo profiles (overflow-checks)
Special: Decision tree "should this panic or return Result". Anti-pattern: relying on unwind across FFI.
```

#### Skill: rust-errors-thiserror-anyhow

```
Output dir: skills/source/rust-errors/rust-errors-thiserror-anyhow/
Research input: vooronderzoek-rust.md §10 + topic-research file
Scope:
  - When to use thiserror: library errors, structured (callers want to match)
  - When to use anyhow: application errors, opaque (callers want display)
  - thiserror derive: `#[derive(Error)]`, `#[error("...")]`, `#[from]`, `#[source]`, `#[transparent]`
  - anyhow::Result, anyhow::Context trait (.context, .with_context)
  - anyhow::Error: downcast_ref to specific type
  - Combining: thiserror for library errors, anyhow at app boundary
  - Switching: refactoring anyhow to thiserror or vice versa
Sources to verify: docs.rs/thiserror, docs.rs/anyhow
Special: Decision tree library-vs-app. Show conversion path between the two.
```

#### Skill: rust-agents-orchestrator

```
Output dir: skills/source/rust-agents/rust-agents-orchestrator/
Research input: vooronderzoek-rust.md all sections + topic-research file
Scope:
  - Skill routing table: user-prompt-pattern to rust-* skill mapping
  - Decision tree: ownership question to [[rust-syntax-ownership]], lifetime error to [[rust-errors-lifetimes]], etc.
  - Cross-skill checklist: every Rust task should verify (a) MSRV consistent with `rust-version`, (b) edition 2024 idioms, (c) clippy lint compliance, (d) rustfmt applied, (e) error handling not full of unwrap, (f) async code does not block executor
  - Doc coverage expectations: public API has /// doc, examples in doc tests
  - Cross-reference between skills: when [[A]] cites [[B]], confirm B exists
Sources to verify: all SOURCES.md primary URLs (this skill aggregates)
Special: This skill is the routing brain. Every other rust-* skill should be discoverable via the routing table here.
```

### Batch 15

#### Skill: rust-agents-code-reviewer

```
Output dir: skills/source/rust-agents/rust-agents-code-reviewer/
Research input: vooronderzoek-rust.md §12, §18 + topic-research file
Scope:
  - Clippy lint categories: correctness (deny), suspicious (warn), style (warn), complexity (warn), perf (warn), pedantic (allow), nursery (allow), restriction (allow)
  - Common categories applied: correctness (always), suspicious (always), style + complexity + perf in CI
  - Naming idioms: snake_case for fn/var, CamelCase for type/trait, SCREAMING_CASE for const
  - Error handling review: any .unwrap()/.expect() should be justified (test-only, infallible, end-of-main)
  - Async review: no .await inside lock, no blocking calls inside async, !Send across .await check
  - Memory review: Arc<Mutex<T>> appropriateness, atomic where possible, RefCell only single-thread
  - Lint review: which #[allow] are justified
Sources to verify: rust-clippy lints index, Rust API guidelines
Special: Checklist format. Reference [[rust-agents-orchestrator]] checklist subset.
```

#### Skill: rust-agents-compile-fix

```
Output dir: skills/source/rust-agents/rust-agents-compile-fix/
Research input: vooronderzoek-rust.md §18 + topic-research file
Scope:
  - Iterating on rustc errors: read spans top-down, fix earliest error first
  - rustc suggestions: when to apply blindly (cargo fix), when to inspect (lifetime suggestions)
  - E-codes: when to consult `rustc --explain EXXXX`
  - When to STOP and ask: ownership refactor cascading across modules, lifetime requiring API redesign
  - MIR-level reasoning hints: when borrow checker is too strict, restructure to satisfy
  - Common one-line fixes: missing `mut`, missing `&`, missing `use`, missing derive
  - Common refactors: split function, introduce binding, take by-value instead of by-ref
Sources to verify: error-codes index, rustc book
Special: "How to read a rustc error" decision tree. Cross-ref [[rust-errors-borrow-checker]] [[rust-errors-lifetimes]] [[rust-errors-trait-bounds]].
```

## Phase 4 : Topic Research Workflow

Per batch, before dispatching to tmux workers :

1. Spawn 3 in-process opus Agent calls in parallel, one per skill in the batch
2. Each topic-research agent writes `docs/research/topic-research/rust-<cat>-<topic>-research.md` (target 800-1500 words)
3. Each agent ground claims in vooronderzoek-rust.md + WebFetch primary SOURCES.md URLs for the specific sub-area
4. Verify all 3 topic-research files exist before bundling tmux worker prompts

Skip criteria (Docker L-001) : if vooronderzoek-rust.md already covers a topic in 500+ words with sufficient code examples (e.g., the `Cargo manifest` section thoroughly documents I1 cargo-project), skip topic-research and reference vooronderzoek directly in the worker prompt. Document each skip in DECISIONS.md.

## Phase 5 : Worker Workflow

Per batch (orchestrator pseudocode) :

```
voor elke batch B in [B1..B15]:
  0. Worker respawn: tmux kill-session -t worker-1/2/3 + spawn nieuwe via VS Code tasks (D-011)
  1. Per skill in B: spawn in-process opus topic-research-agent (parallel) - wacht alle klaar
  2. Verify topic-research files (test -f)
  3. Build complete worker prompts: shared quality-rules + per-skill prompt block from this masterplan
  4. tmo task add per skill, bundle inject prompts naar worker-1/2/3
  5. Quality-gate loop (every worker reply):
     - APPROVE -> tmo task approve
     - RE-INSTRUCT -> correctie-prompt
     - REPLACE (na 2x RE-INSTRUCT) -> kill+respawn worker
  6. Wacht tot alle 3 workers status=done
  7. Run validate scripts op batch-output (frontmatter, language, emdash, line-count, structure)
  8. Commit batch: feat(phase-5): batch-<N> skills [A,B,C]
  9. Update ROADMAP.md (skills count) + HANDOFF.md
  10. Reflection checkpoint
```

## Verify Phase 3 (deze fase)

- Refinement Decisions table present (D-008 through D-012 in DECISIONS.md)
- Execution Plan with 15 batches
- Per-skill agent prompts for all 44 skills
- User checkpoint before Phase 4/5 dispatch
