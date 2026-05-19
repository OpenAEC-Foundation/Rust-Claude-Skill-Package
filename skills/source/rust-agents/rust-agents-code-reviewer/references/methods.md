# Code Reviewer Methods: Commands, Lint Config, Verdict Template

## The Mechanical-Pass Command Set

Run these first, in order. They catch what a human reviewer should not have to.

```bash
# (a) Clippy, deny all warnings, every target and feature
cargo clippy --all-targets --all-features -- -D warnings

# (b) Formatting, check only, never rewrite during review
cargo fmt --all --check

# (c) Panic audit: list .unwrap()/.expect() outside test code
grep -rn --include='*.rs' -E '\.(unwrap|expect)\(' src/ \
  | grep -v -E '#\[cfg\(test\)\]|tests/'

# (d) panic! audit
grep -rn --include='*.rs' -E '\bpanic!\(' src/ \
  | grep -v -E '#\[cfg\(test\)\]|tests/'

# (e) Suppression audit: every #[allow] / #[expect]
grep -rn --include='*.rs' -E '#!?\[(allow|expect)\(' src/

# (f) Blocking-in-async smell: look near async fn bodies
grep -rn --include='*.rs' -E 'std::thread::sleep|std::fs::|blocking' src/

# (g) Tests, including doc tests
cargo test --all-targets --all-features
```

Steps (c) to (f) produce a list; each line is then reviewed against the SKILL.md decision trees. A grep hit is a candidate finding, never an automatic block.

## Clippy Lint-Level Configuration

Clippy lint levels are set, in increasing precedence, by: the lint's default, the `[lints]` table in `Cargo.toml`, a crate-level attribute, an item-level attribute, and the command line.

**Recommended `Cargo.toml` baseline** (Rust 1.74+ supports the `[lints]` table):

```toml
[lints.clippy]
correctness = { level = "deny", priority = -1 }
suspicious  = { level = "deny", priority = -1 }
style       = { level = "warn", priority = -1 }
complexity  = { level = "warn", priority = -1 }
perf        = { level = "warn", priority = -1 }
# pedantic is opt-in and advisory; enable per crate if the team agrees
pedantic    = { level = "warn", priority = -1 }
# individual restriction lints, never the whole group
unwrap_used = "warn"
```

The negative `priority` makes group lints lower precedence than the individual lints below them, so `unwrap_used = "warn"` is not overridden by a group entry.

`clippy::all` already equals correctness + suspicious + style + complexity + perf. NEVER write `#![deny(clippy::all)]` together with a group override and expect the override to win without an explicit `priority`.

NEVER add `restriction` as a group. It contains lints that contradict each other and that contradict idiomatic Rust.

## Reviewing `.unwrap()` / `.expect()` Justification

A justification is acceptable only in these forms:

1. The call sits in `#[cfg(test)]` code or a `tests/` file.
2. The call sits in `fn main`, and the panic message is actionable. Returning `Result` from `main` is still preferred.
3. The value is provably infallible at this point, AND a comment states the invariant, AND the call is `.expect("invariant text")` not bare `.unwrap()`.

Everything else is a finding. For fallible input use `?`, a `match`, `unwrap_or`, `unwrap_or_else`, `unwrap_or_default`, or `ok_or`.

## Reviewing `#[expect]` vs `#[allow]`

`#[expect(lint, reason = "...")]` is stable since Rust 1.81. It emits `unfulfilled_lint_expectations` if the named lint no longer fires, so a suppression cannot silently outlive the code it covered.

Review rule: PREFER `#[expect]`. If `#[allow]` is used, require a `reason = "..."` argument or an adjacent `// allowed:` comment. BLOCK any crate-level `#![allow(clippy::all)]`, `#![allow(warnings)]`, or `#![allow(dead_code)]` without a tracked reason.

## The Structured Verdict Template

Every review ends with this verdict, never a bare "looks good".

```
## Review Verdict: <APPROVE | APPROVE WITH NITS | REQUEST CHANGES | BLOCK>

### Blockers (must fix before merge)
- <file:line> <correctness/suspicious finding or unjustified panic>

### Requested changes (idiom, should fix)
- <file:line> <style/complexity/perf or naming finding>

### Nits (advisory, author's call)
- <file:line> <pedantic finding or minor preference>

### Mechanical pass
- clippy -D warnings: <clean | N findings>
- cargo fmt --check:  <clean | N files>
- cargo test:         <pass | N failures>

### Notes
- <anything the author should know: a latent bug avoided, a good pattern>
```

Mapping category to verdict:
- Any `correctness` finding, an unjustified panic on fallible input, or an `.await`-inside-lock: BLOCK.
- A `suspicious` finding the author cannot justify: REQUEST CHANGES.
- Only `style` / `complexity` / `perf` / naming findings: REQUEST CHANGES or APPROVE WITH NITS depending on count.
- Only `pedantic` / `nursery` advisories: APPROVE WITH NITS.
- Clean across all six passes: APPROVE.

## CI Integration

A reviewing skill assumes CI runs the mechanical pass. The minimum gate:

```yaml
- run: cargo clippy --all-targets --all-features -- -D warnings
- run: cargo fmt --all --check
- run: cargo test --all-targets --all-features
```

`cargo build` is NEVER a substitute for any of these three. Build proves type-checking only.
