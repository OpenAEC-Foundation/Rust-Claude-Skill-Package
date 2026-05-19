# Code Reviewer Anti-Patterns

Each entry: the reviewer mistake, WHY it fails, the fix. These are mistakes the *reviewer* makes, not the code under review.

## AP-1: Approving code with an unexplained `.unwrap()`

WRONG: the code compiles and the tests pass, so you approve a `raw.parse().unwrap()` on user-supplied input.

WHY this fails: `.unwrap()` converts a recoverable `Err` into a process panic. On fallible input (parse, I/O, environment, network) the panic is reachable in production, and the panic message (`called Result::unwrap() on an Err value`) loses all context about what failed and why. Compilation and tests passing prove nothing about the unhappy path the tests never exercised.

FIX: apply the unwrap decision tree. Accept the call only in test code, in `fn main` with an actionable message, or on a provably-infallible value carrying a `// invariant` comment and an `.expect("...")`. Otherwise BLOCK and require `?`, a `match`, or an `unwrap_or*` family method.

## AP-2: Blanket-enabling `clippy::restriction`

WRONG: to be thorough, you tell the author to add `#![warn(clippy::restriction)]` or `#![deny(clippy::restriction)]`.

WHY this fails: the `restriction` group is explicitly not a quality bar. The Clippy documentation states its lints "sometimes are in contrast with other lints or even go against idiomatic Rust". The group contains mutually contradictory lints: `clippy::unwrap_used` and `clippy::expect_used` together forbid both recovery shortcuts; `clippy::single_char_lifetime_names` contradicts the API Guidelines that recommend short lifetimes like `'a`; `clippy::implicit_return` forbids the idiomatic tail expression. Enabling the group floods the build with warnings the author must then individually `#[allow]`, defeating the point.

FIX: NEVER recommend the `restriction` group. Recommend individual restriction lints with intent, for example `clippy::unwrap_used` and `clippy::panic` in a library crate. The baseline groups are `correctness` + `suspicious` (deny) and `style` + `complexity` + `perf` (warn).

## AP-3: Accepting a `#[allow]` without a reason comment

WRONG: you see `#[allow(clippy::cast_possible_truncation)]` and move on because clippy is now quiet.

WHY this fails: a reason-free suppression is undistinguishable from a bug the author hid to make CI green. A future reader cannot tell whether the cast is range-checked elsewhere or genuinely unsound. The suppression also never expires: if the underlying code is later fixed, the now-pointless `#[allow]` stays forever and may mask a real regression introduced near it.

FIX: require every suppression to carry a `reason = "..."` argument or an adjacent `// allowed:` comment explaining why the lint is wrong here. PREFER `#[expect(...)]` over `#[allow(...)]`: `#[expect]` emits `unfulfilled_lint_expectations` when the lint stops firing, so a stale suppression is caught automatically.

## AP-4: Reviewing only for compilation, not for idiom

WRONG: your entire review is "it builds and the tests pass, approved".

WHY this fails: `cargo build` proves the code type-checks. It says nothing about clippy `correctness` lints (build does not run clippy), naming idioms, panic-on-fallible-path, blocking calls in async, lock guards across `.await`, needless allocation, or `// SAFETY` comments. A type-correct program can still be a latent deadlock, a quadratic hot loop, or a panic waiting for the first malformed input.

FIX: a review is the six-pass loop in SKILL.md (mechanical, naming, error-handling, async, memory, suppression), ending with a structured verdict. "It builds" is the entry condition for a review, not the conclusion of one.

## AP-5: Missing an `.await`-inside-lock bug

WRONG: you see `state.lock().unwrap()` followed a few lines later by `something().await` and do not flag it, because each line looks fine in isolation.

WHY this fails: a `std::sync::MutexGuard` held across an `.await` point is one of the most damaging async bugs. The guard keeps the lock held while the task is suspended, so every other task that needs the lock stalls until this task is polled again, which can be never if the awaited future itself needs the lock: an instant deadlock. The `std` `MutexGuard` is also `!Send`, so the same code inside a `tokio::spawn` fails to compile with a confusing `Send` error far from the real cause.

FIX: in the async pass, trace the lifetime of every lock guard. If a guard is still alive at an `.await`, BLOCK. The fix is to scope the guard in its own block and drop it before the `.await`, or to switch to `tokio::sync::Mutex` whose guard is `Send` and designed to be held across awaits (at a performance cost).

## AP-6: Treating `clippy::pedantic` warnings as mandatory blockers

WRONG: a `pedantic` lint such as `clippy::module_name_repetitions` or `clippy::must_use_candidate` fires, and you mark the pull request as REQUEST CHANGES until every one is resolved.

WHY this fails: `pedantic` is `allow` by default precisely because its lints are stricter-than-idiomatic preferences, not bugs. Many produce false positives or fight with deliberate API design (`module_name_repetitions` flags `io::IoError`, which is a reasonable name). Forcing every pedantic lint to zero pushes authors to litter the code with `#[allow]` attributes, which then trips AP-3, and trains the team to ignore your reviews.

FIX: pedantic and nursery findings are advisory. Put them in the "Nits" section of the verdict and let the author decide. The only hard blockers are `correctness`, unjustified `suspicious`, an unjustified panic on fallible input, and an `.await`-inside-lock. Style, complexity, and perf are REQUEST CHANGES; pedantic and nursery are nits.

## AP-7: Confusing this skill with routing or compile-fixing

WRONG: a prompt says "this Rust code does not compile, what is wrong" and you start a six-pass quality review.

WHY this fails: code that does not compile cannot be reviewed for runtime quality; the type system has not even validated it. Running clippy on it produces noise dominated by cascading errors. The user needs a diagnosis of the compiler error, not a style verdict.

FIX: a prompt with an `E0xxx` code or "does not compile" routes to [[rust-agents-compile-fix]]. A prompt asking which skill to use routes via [[rust-agents-orchestrator]]. This skill activates only once the code compiles and the question is about quality, idiom, or latent bugs.
