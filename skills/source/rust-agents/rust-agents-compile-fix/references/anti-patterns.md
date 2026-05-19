# Compile-Fix Anti-Patterns

Each entry is a real mistake made while iterating on `rustc` errors, why it fails, and the correct procedure. Verified against the Rust Compiler Error Index and the rustc book (SOURCES.md, 2026-05-20).

## 1. Fixing Errors Bottom-Up (Last Error First)

**Anti-pattern:** `cargo check` prints ten errors; start at the last one and work upward.

**Why it fails:** `rustc` emits errors in compile order. The earliest error is the root; the later ones are frequently cascades produced because the compiler could not finish type-checking past the root. Fixing a cascade error means editing code that is actually correct, just unreachable for the type-checker until the real error is fixed. The "fix" then becomes a bug once the root is resolved.

**Correct procedure:** ALWAYS fix the FIRST error, then recompile. Re-evaluate the error list from scratch. Most of the later errors usually vanish on their own. See Example 1 in `examples.md`.

## 2. Batch-Fixing Many Errors Then Recompiling Once

**Anti-pattern:** read all ten errors, apply ten edits, run `cargo check` once at the end.

**Why it fails:** if the single `cargo check` still reports errors, there is no way to attribute them. Which of the ten edits worked? Which did nothing because its error was a cascade? Which introduced a NEW error? The cascade structure is invisible: an edit that "fixed" error 7 may have been editing correct code, because error 7 only existed as a downstream effect of error 1. Batch-fixing destroys the information the loop depends on.

**Correct procedure:** ONE fix per iteration, `cargo check` after each. The loop is deliberately serial. See `methods.md` step 4.

## 3. Blindly Accepting a Lifetime Suggestion

**Anti-pattern:** `rustc` prints `help: consider introducing a named lifetime parameter` with a concrete `<'a>` rewrite; apply it verbatim without reading the function body.

**Why it fails:** the suggested lifetime relationship is the one that makes the code type-check, which is often MORE restrictive than the design needs. A common case: `rustc` ties an output reference to every input reference (`fn f<'a>(x: &'a str, y: &'a str) -> &'a str`), when the function only ever returns a slice of `x`. The over-tied signature forces callers to keep `y` alive as long as the result, an artificial constraint that breaks valid call sites. The code compiles; the API is now wrong.

**Correct procedure:** lifetime suggestions are `MaybeIncorrect`, not `MachineApplicable`. INSPECT the body, determine which inputs the output genuinely borrows from, and write the minimal lifetime relationship. See Example 4 in `examples.md` and [[rust-errors-lifetimes]].

## 4. Cascading `.clone()` Edits to Silence the Borrow Checker

**Anti-pattern:** every move or borrow error gets a `.clone()` until the code compiles.

**Why it fails:** `.clone()` makes a move error disappear by duplicating the value, but it does not fix the underlying ownership design; it hides it. The result is a program that compiles but: allocates and copies on hot paths (a cloned `Vec` or `String` per call), has two copies of data that were meant to be one (so a mutation to one is silently not seen by the other), and has an ownership structure no reader can follow. `clippy::redundant_clone` flags some of these, but many survive. The error was the compiler correctly reporting that the ownership model is undecided; cloning suppresses the report instead of answering it.

**Correct procedure:** when a fix points toward adding `.clone()` in more than one place, STOP. That pattern is a design signal. Decide who should own the value: borrow if a reference suffices, restructure ownership if it does not, use `Rc` / `Arc` if the value is genuinely shared. Surface the choice to the user. See SKILL.md "When to STOP" and [[rust-errors-borrow-checker]].

## 5. Looping More Than 3 Times on the Same Error Without Stepping Back

**Anti-pattern:** the same error code at the same span survives fix after fix; keep trying variations of one-line tweaks.

**Why it fails:** an error that resists 3 distinct fix attempts is not a one-liner. It is the compiler reporting a structural problem: the ownership model, the lifetime relationships, or an API signature has to change. More small tweaks cannot reach a structural fix; they only add churn, and each tweak risks introducing a fresh error elsewhere. The loop stops converging.

**Correct procedure:** track the error code and span across iterations. If the same error survives 2 to 3 attempts, STOP. Report the error, the root cause, and 2 to 3 design options to the user. Let the user pick the structural direction. See `methods.md` "Recording Iteration State" and Example 7 in `examples.md`.

## 6. Running `cargo fix` on a Dirty Working Tree

**Anti-pattern:** run `cargo fix` (or `cargo clippy --fix`) with uncommitted changes already in the working tree, or pass `--allow-dirty` to force it.

**Why it fails:** `cargo fix` rewrites source files in place. With a dirty tree, the resulting `git diff` is a mix of your in-progress edits and the tool's automatic edits, with no way to separate them. You cannot review what the tool changed, cannot revert just the tool's changes if one is wrong, and cannot trust that an auto-applied suggestion matched your intent. `--allow-dirty` removes the very safety check that prevents this.

**Correct procedure:** ALWAYS commit (or stash) a clean working tree BEFORE running `cargo fix` or `cargo clippy --fix`. Then the entire post-run `git diff` is exactly the tool's changes, reviewable as one unit. See `methods.md` "cargo fix".

## 7. Using `cargo fix` as a Substitute for Reading a Hard Error

**Anti-pattern:** a borrow, lifetime, or trait-design error appears; run `cargo fix` hoping it resolves it.

**Why it fails:** `cargo fix` only applies `MachineApplicable` suggestions. Borrow-checker, lifetime, and trait-design errors do not have machine-applicable fixes, because the correct fix depends on design intent the compiler cannot know. `cargo fix` will report it changed nothing, having wasted a build cycle, and the hard error is still there, now with the false impression that "the tool could not fix it" rather than "this needs a human decision".

**Correct procedure:** `cargo fix` is for bulk mechanical cleanup (unused imports, edition idioms, simple lints), run when the code already compiles. For a hard error, read the diagnostic, run `rustc --explain`, and apply the loop. See SKILL.md "cargo fix".

## 8. Deleting Code at the Primary Span to Make the Error Go Away

**Anti-pattern:** the `^^^` underline points at a `println!` or a use of a variable; delete that line so the error stops.

**Why it fails:** for move and borrow errors the primary span is the USE site, not the cause. The cause is a secondary span (a `-` underline) at the move or the conflicting borrow. Deleting the use removes needed behaviour and leaves the actual design flaw (a function consuming a value it should borrow) in place, to resurface later.

**Correct procedure:** read the secondary spans. Fix the cause at the move site or the conflicting-borrow site. NEVER delete a use just because it is where `rustc` placed the `^^^`. See Example 2 in `examples.md`.

## 9. Ignoring `rustc --explain` for an Unfamiliar Error Code

**Anti-pattern:** an uncommon code like `E0521` or `E0700` appears; guess at the fix from the one-line headline alone.

**Why it fails:** the one-line headline is a summary, not an explanation. For an unfamiliar error class, guessing leads to a fix that targets the symptom and misses the rule being violated, which then produces a different error or a subtle correctness bug.

**Correct procedure:** run `rustc --explain EXXXX` for any unfamiliar code FIRST. It gives the canonical explanation, a minimal reproduction, and the standard fix shape. Then route to the matching `rust-errors-*` skill. See Example 8 in `examples.md`.

## 10. Changing a Public API to Silence an Error Without Asking

**Anti-pattern:** a lifetime or trait-bound error in a `pub fn` is resolved by adding a lifetime parameter to a public type or a bound to a public signature, silently.

**Why it fails:** a public API is a contract with every caller, including callers outside the crate. Changing a `pub fn` signature, a `pub struct` field, or a trait definition to make the compiler happy is a breaking change made for the compiler's convenience, not a deliberate design decision. The user owns API decisions; an autonomous change to a public surface removes that ownership.

**Correct procedure:** if the only fix touches a public API, STOP and ask the user. Present the error, the cause, and the API options with their trade-offs. NEVER alter a public surface unilaterally. See SKILL.md "When to STOP and Ask the User".
