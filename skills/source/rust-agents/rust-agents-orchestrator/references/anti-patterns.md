# Orchestrator Anti-Patterns

Each entry: the mistake, WHY it fails, the fix.

## AP-1: Loading a syntax skill for an error-code question

WRONG: the user quotes `error[E0502]` and you load [[rust-syntax-borrowing]].

WHY this fails: `syntax-*` skills teach how to write a construct from scratch. They do not index rustc error codes, root-cause analysis, or fix patterns. The user already wrote the code; they need the diagnosis. You waste the user's time re-explaining borrowing instead of explaining why E0502 fired.

FIX: any prompt containing an `E0xxx` code or "does not compile" / "fails to compile" routes to an `errors-*` skill. E0502 goes to [[rust-errors-borrow-checker]]. Match the code to the error skill via the SKILL.md decision tree.

## AP-2: Skipping the quality checklist before declaring a task done

WRONG: code compiles, you report "the Rust task is complete".

WHY this fails: `cargo build` passing only proves the code type-checks. It says nothing about clippy correctness lints, formatting, panic-on-fallible-path, async executor blocking, missing `// SAFETY:` comments, or doc tests. Shipping unchecked Rust means shipping code that fails CI or hides a latent bug.

FIX: run the full nine-item checklist (items a to i) before any completion claim. Every item is a hard gate. If one fails, fix it and re-run that check.

## AP-3: Running only `cargo build` and not `cargo clippy`

WRONG: the quality gate is "it builds".

WHY this fails: clippy's `correctness` group is `deny` by default and catches genuine bugs (using `==` where you meant `=`, a loop that never terminates, a comparison that is always true). `cargo build` does not run clippy. A build pass with a clippy correctness failure is a bug shipped.

FIX: the gate is `cargo clippy --all-targets -- -D warnings` plus `cargo fmt --all --check` plus `cargo test`. `cargo build` is not a substitute for any of those three.

## AP-4: Ignoring MSRV when adding a dependency

WRONG: the project sets `rust-version = "1.85"`, you add a crate whose own `rust-version` is `1.90`.

WHY this fails: the dependency now requires a newer compiler than the project promises to support. Users on 1.85 get a build failure. The MSRV in Cargo.toml becomes a lie. CI pinned to 1.85 breaks.

FIX: before adding any dependency, check its `rust-version`. Use the MSRV-aware resolver (`resolver = "3"` in edition 2024) so Cargo picks a compatible version. If no compatible version exists, ask the user before raising the project MSRV. Never raise MSRV silently.

## AP-5: Treating the orchestrator and the code-reviewer as interchangeable

WRONG: the user asks "review my Rust code" and you run this orchestrator's nine-item checklist, or the user asks "which skill" and you load [[rust-agents-code-reviewer]].

WHY this fails: this skill routes and runs a pass/fail gate. It does NOT do deep, lint-by-lint idiom review with naming analysis, API-guideline conformance, or per-lint reasoning. [[rust-agents-code-reviewer]] does exactly that. Using the wrong one gives the user a shallow check when they wanted depth, or a routing answer when they wanted review.

FIX: "which skill" / "route this task" / "run the checklist" stays here. "review", "is this idiomatic", "lint this deeply" routes to [[rust-agents-code-reviewer]]. "fix this compile error" / "iterate on rustc output" routes to [[rust-agents-compile-fix]].

## AP-6: Loading the whole package or a core overview for a narrow question

WRONG: the user asks "what is the syntax for a `where` clause" and you load [[rust-core-type-system]] plus six other skills.

WHY this fails: `core-*` skills are conceptual overviews. Loading one for a concrete syntax question buries the answer in mental-model material. Loading many skills dilutes focus and burns context.

FIX: load the narrowest match, here [[rust-syntax-generics]]. Load a `core-*` skill ONLY when the user needs the underlying model, not just the code form. Load 1 to 3 skills, never the whole package.

## AP-7: Routing on the topic noun instead of the task verb

WRONG: the user says "how do I set up tokio in a new project", you route to [[rust-core-async-runtime]] because you saw "async".

WHY this fails: the verb is "set up", a workflow task. `core-async-runtime` explains the Future model; it does not walk through project setup. The user gets theory when they wanted steps.

FIX: read the verb. "How do I build / set up / configure" routes to an `impl-*` skill. "Why does X work like Y" routes to `core-*`. "What is the syntax for X" routes to `syntax-*`. Here: [[rust-impl-async-tokio]] plus [[rust-impl-cargo-project]].

## AP-8: Letting `anyhow::Error` leak from a library's public API

WRONG: a library crate's public function returns `anyhow::Result<T>`.

WHY this fails: callers cannot `match` on error variants or recover selectively; they only get an opaque error. `anyhow` is an application-layer convenience, not a library contract. This fails quality-checklist item (h).

FIX: library error types implement `std::error::Error` + `Display`, typically via `thiserror`. `anyhow` belongs in `main.rs` and binaries. Route to [[rust-errors-thiserror-anyhow]] when item (h) fails.
