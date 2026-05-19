# Compile-Fix Methods

Reference detail for the compile-fix loop, the rustc suggestion model, and the relevant command flags. Verified against the Rust Compiler Error Index and the rustc book (SOURCES.md, 2026-05-20).

## The Loop in Detail

The loop has six steps. Each one has a rule.

### Step 1: `cargo check`

ALWAYS iterate with `cargo check`, not `cargo build`. `cargo check` runs the front end (parse, type-check, borrow-check) and skips codegen and linking. It produces every compile error `cargo build` would, faster, and avoids spending link time on a build you already know fails.

Use `cargo build` only at the end, once `cargo check` is clean, to catch the small set of failures that surface only at codegen/link time (handled by [[rust-errors-build-link]]).

For a workspace, `cargo check --workspace --all-targets` checks every crate, every target (lib, bins, tests, examples, benches). A narrower `cargo check -p crate-name` is faster while iterating on one crate.

### Step 2: Read the FIRST Error

`rustc` prints errors in compile order. The first one is the earliest the compiler reached. ALWAYS resolve it before reading any other error.

Reason: errors cascade. One missing `use`, one wrong return type, one unresolved name can make every dependent expression also fail to type-check. Those downstream errors are noise. They disappear when the root error is fixed. Counting them, or fixing them individually, wastes effort and risks editing correct code.

After fixing the first error, the error count after the next `cargo check` is the real signal.

### Step 3: Classify

Use the decision tree in SKILL.md. The four outcomes are: run `--explain` first (unfamiliar code), apply a `help:` suggestion, apply a one-liner, apply a local refactor, or STOP.

### Step 4: Apply ONE Fix

One fix per iteration. Applying several fixes at once means that if the next `cargo check` still fails, you cannot tell which fix worked, which did nothing, and which introduced a new error.

### Step 5: `cargo check` Again

Re-evaluate from scratch. Do not assume the remaining errors from the previous run are still accurate; the fix may have removed several of them (cascade) or introduced a new one (progress, not failure).

### Step 6: Repeat or Stop

Repeat from step 2 until clean. Stop and ask the user if the same error survives 2 to 3 iterations, or if the fix would ripple across modules or change a public API.

## The rustc Suggestion-Confidence Model

`rustc` attaches a confidence level to every `help:` suggestion. This is what `cargo fix` reads to decide whether to auto-apply.

| Confidence (internal) | Meaning | Action |
|-----------------------|---------|--------|
| `MachineApplicable` | the suggestion is correct and can be applied without human review | `cargo fix` applies it; you may apply it directly |
| `MaybeIncorrect` | the suggestion probably resolves the error but may not match intent | INSPECT before applying |
| `HasPlaceholders` | the suggestion contains placeholders to fill in (for example a type name) | edit by hand |
| `Unspecified` | confidence not stated | INSPECT before applying |

You cannot see the raw confidence level on the human-readable output, but the suggestion text is a reliable proxy:

- Mechanical phrasing ("add a semicolon", "consider importing this", "consider borrowing here", "consider making this binding mutable") is `MachineApplicable`. Apply it.
- Phrasing that asks you to choose ("consider introducing a named lifetime parameter", "consider restricting type parameter", "consider changing the type") is `MaybeIncorrect` or has placeholders. Inspect it.

To see the machine view explicitly, use `cargo check --message-format=json`; each diagnostic carries an `applicability` field. This is rarely needed but is the ground truth.

## Command Flags

### `rustc --explain EXXXX`

Prints the canonical explanation of one error code. Syntax: `rustc --explain E0499`. The code is `E` followed by four digits. Output is the same content as the per-code page in the official error index. ALWAYS run this for an unfamiliar code before guessing.

### `cargo check`

- `cargo check` : check the current package.
- `cargo check --workspace` : check every workspace member.
- `cargo check --all-targets` : include tests, examples, benches (not just lib + bins).
- `cargo check -p NAME` : check one package.
- `cargo check --message-format=short` : one line per diagnostic, useful for a quick count.
- `cargo check --message-format=json` : structured diagnostics with the `applicability` field.

### `--error-format`

`rustc` (and `cargo` via `RUSTFLAGS` or `--message-format`) accepts:

- `human` : the default, with spans and underlines.
- `short` : one line per error (`file:line:col: error[EXXXX]: message`).
- `json` : structured, machine-readable.

While iterating, the default `human` format is correct: the spans are the information you need. `short` is for counting.

### `cargo fix`

- `cargo fix` : apply all `MachineApplicable` rustc suggestions to the current package.
- `cargo fix --allow-dirty` : run even with uncommitted changes. Avoid this; commit first instead.
- `cargo fix --allow-staged` : run with staged-but-uncommitted changes.
- `cargo fix --edition` : apply edition-migration suggestions (use only during a deliberate edition migration).
- `cargo fix --broken-code` : attempt fixes even when the code does not compile. Use with care.

ALWAYS have a clean (committed) working tree before `cargo fix` so the resulting `git diff` is exactly the tool's changes.

### `cargo clippy --fix`

Applies `MachineApplicable` clippy-lint fixes. Same clean-tree rule. Clippy fixes are idiom and style improvements, not error fixes; run it after the code compiles, not as part of the compile-fix loop.

## Routing Errors to the Right errors-* Skill

This skill runs the loop. For the semantics of a specific error class, hand off:

| Error class | Codes (typical) | Skill |
|-------------|-----------------|-------|
| Move / borrow conflicts | E0382, E0499, E0502, E0500, E0596 | [[rust-errors-borrow-checker]] |
| Lifetime errors | E0106, E0495, E0623, E0700, E0521 | [[rust-errors-lifetimes]] |
| Trait bounds / method resolution | E0277, E0599, E0220, E0271 | [[rust-errors-trait-bounds]] |
| Linker / native lib / version | (no `rustc` E-code; linker output) | [[rust-errors-build-link]] |

The orchestrator [[rust-agents-orchestrator]] holds the full routing table. After the code compiles, the idiom review belongs to [[rust-agents-code-reviewer]]; toolchain and clippy setup belongs to [[rust-core-toolchain]].

## Recording Iteration State

When iterating on a stubborn error, track three things so the "more than 2 to 3 attempts" rule can fire:

1. The error code and primary span (has it changed?).
2. What was tried last iteration.
3. Whether the error count is trending down.

If the same error code at the same span survives two distinct fix attempts, the third attempt is the last one before stopping and asking the user.
