# Anti-Patterns : Editions, Channels, MSRV

Real failure modes drawn from Rust ecosystem issues, release blog notes, and migration guides. Each entry : WHY it fails + the correct fix. Sources verified 2026-05-19.

## AP-001 : Bumping `edition` in `Cargo.toml` manually before running `cargo fix --edition`

- **Bad** :
  ```toml
  # Edit Cargo.toml directly
  edition = "2024"   # was "2021"
  ```
  Then `cargo build` and start fixing compile errors one by one.

- **Why it fails** : Edition 2024 introduces multiple syntactic and semantic changes (`unsafe extern`, `#[unsafe(no_mangle)]`, never-fallback `!`, RPIT lifetime capture, etc.). The compiler error messages are not designed as migration tooling : they say "expected `unsafe`" without explaining that this is an edition change, and they do not appear all at once. You will spend hours hunting through code that the official tool can fix mechanically in seconds.

- **Correct** :
  ```bash
  cargo fix --edition       # rewrites code to be valid in both editions
  # Then edit Cargo.toml
  cargo build --all-targets # verify
  ```
  Source : https://doc.rust-lang.org/edition-guide/editions/transitioning-an-existing-project-to-a-new-edition.html

## AP-002 : Publishing a crate that requires nightly without a stable fallback

- **Bad** :
  ```rust
  #![feature(generic_const_exprs)]   // nightly-only at 1.87

  pub fn foo<const N: usize>() -> [u8; N + 1] {
      [0; N + 1]
  }
  ```
  Then `cargo publish` to crates.io.

- **Why it fails** : `#![feature(...)]` is a nightly-only attribute. Consumers on stable cannot compile your crate. crates.io accepts the publish, but every consumer's `cargo build` fails with "the feature ... has been stable since ... / is unstable". This shifts the burden to your users and erodes ecosystem trust.

- **Correct** : Either (a) wait for stabilization, (b) design around the unstable feature, or (c) ship a separate `-unstable` crate clearly labelled as nightly-only with a non-functional placeholder on stable. NEVER publish a crate to the main registry that silently requires nightly.

## AP-003 : Claiming an MSRV without setting `rust-version`

- **Bad** : README says "MSRV: 1.65", but `Cargo.toml` has no `rust-version` field.
  ```toml
  [package]
  name = "my-lib"
  version = "1.0.0"
  edition = "2021"
  # (no rust-version)
  ```
  Then somewhere in the code :
  ```rust
  let s: &str = "...";
  let result = s.find(|c: char| c.is_ascii());
  // ... later ...
  let _ = std::sync::LazyLock::new(|| ());  // requires 1.80
  ```

- **Why it fails** : Without `rust-version`, Cargo does not enforce the MSRV claim. New contributors add a 1.80+ API and the MSRV in the README is silently violated. CI without an MSRV job will not catch it. Users on 1.65 will hit cryptic compile errors. The MSRV-aware resolver cannot help because it has no MSRV to honor.

- **Correct** :
  ```toml
  [package]
  rust-version = "1.65"
  ```
  Plus CI that builds on that toolchain. ALWAYS pair an MSRV claim with the `rust-version` field and a CI matrix entry.

## AP-004 : Forgetting to bump `rust-version` when using a new feature

- **Bad** :
  ```toml
  [package]
  rust-version = "1.80"
  ```
  ```rust
  // Code uses trait upcasting (1.86 stabilization)
  trait Sub: Super {}
  let s: &dyn Sub = ...;
  let _u: &dyn Super = s;
  ```

- **Why it fails** : The MSRV claim is `1.80`, but the code requires `1.86`. Anyone on Rust 1.80 through 1.85 cannot build the crate, contradicting the published MSRV. With the MSRV-aware resolver, downstream crates with `rust-version = "1.80"` may pull in this version and break.

- **Correct** : Whenever you add a feature from a newer Rust, bump `rust-version` in the same PR. If you would rather not bump MSRV, refactor the code to use older APIs.

## AP-005 : Mixing stable and nightly accidentally via `rustup default nightly`

- **Bad** : `rustup default nightly` was set globally for one experiment, then forgotten. The contributor commits :
  ```rust
  #![feature(async_closure)]   // gated under nightly
  ```
  for a crate intended to ship on stable. Local `cargo build` succeeds because nightly is default. CI on stable fails.

- **Why it fails** : `rustup default` is a developer-machine setting, invisible to the source code. Without a `rust-toolchain.toml` pinning the project's toolchain, contributors' build environments differ silently. Pre-1.85 features now stable can be referenced via `#![feature(...)]` on nightly, which would fail on a stable build.

- **Correct** : Commit a `rust-toolchain.toml` at the repository root with `channel = "1.85.0"` (or `channel = "stable"`). Every cargo invocation under the repo then uses the declared channel regardless of `rustup default`. CI also matches. NEVER rely on contributor machine state for build reproducibility.

## AP-006 : Quoting a version number for a feature without checking the release blog

- **Bad** : Telling the user "`Vec::extract_if` is available since Rust 1.85" because that feels right, when actually it stabilized in 1.87.

- **Why it fails** : Stabilization versions are a frequent source of subtle bugs. A user who pins their MSRV to a quoted-but-wrong version will get a "method not found" error and waste time investigating. The release blog is the only authoritative source for stabilization version claims.

- **Correct** : ALWAYS cite the release blog when stating "since Rust 1.N". For lookups, use https://blog.rust-lang.org/ and the version-specific URL pattern `https://blog.rust-lang.org/<YEAR>/<MM>/<DD>/Rust-1.<N>.0/`. The `RELEASES.md` file in rust-lang/rust is the canonical changelog. If you are not sure, say so and look it up.

## AP-007 : Treating `cargo fix --edition` output as final

- **Bad** : Running `cargo fix --edition`, seeing it succeed, bumping `edition = "2024"`, then shipping without re-running tests.

- **Why it fails** : `cargo fix --edition` performs syntactic transformations to make code compile in both editions. It cannot detect runtime semantic changes that only edition 2024 introduces, such as :
  - Never-type fallback flipping from `()` to `!` (can change inferred types in `Result<_, !>` patterns).
  - `if let` and tail expression temporary scope changes (can change when destructors run, observable in `Drop` ordering).
  - `unsafe_op_in_unsafe_fn` now warn-by-default (the fix wraps in an unsafe block, but the developer must verify the wrap is correct).

- **Correct** : After `cargo fix --edition` and the edition bump, run `cargo test` thoroughly, including tests that exercise drop order, `Result<_, !>` patterns, and any `unsafe fn` paths. Treat the migration as a code change requiring full validation, not a no-op.

## AP-008 : Setting `edition = "2024"` on a crate that depends on a 2018-era macro

- **Bad** : Your crate is 2024 edition, but you depend on `old-macro = "0.3"` whose proc macro emits code that includes `extern "C" { fn ... ; }` without the `unsafe` keyword.

- **Why it fails** : The proc macro expands in the caller's edition context. In edition 2024, `extern "C"` blocks must be `unsafe extern "C"`. The macro's output is no longer valid, producing compile errors at the macro callsite that look like your code is broken when it is the dependency.

- **Correct** : Before migrating, check that all proc-macro and macro-rules dependencies are 2024-compatible. Update or replace any that emit pre-2024 syntax. The macro authors will typically have published a fix; check their issue trackers and release notes.

## AP-009 : Using `cargo fix --edition-idioms` blindly

- **Bad** : Running `cargo fix --edition-idioms` and committing without review. It changes paths, removes `extern crate`, prefers `use` paths, etc. Some changes affect documentation visibility, re-exports, and public API surfaces.

- **Why it fails** : `--edition-idioms` is a style fix, not a correctness fix. It is allowed to change idioms in ways that affect what is re-exported, what is publicly accessible via doc-paths, or how a user's IDE auto-imports. For libraries with stable public APIs, idiom changes may inadvertently break documented re-export paths.

- **Correct** : Run `--edition-idioms` separately from the edition migration, review every change, and verify the public API surface with `cargo public-api` or similar tooling before publishing.

## AP-010 : Recommending nightly-only features to a user without warning

- **Bad** : User asks "how do I do X?" and the answer includes:
  ```rust
  #![feature(some_unstable)]
  ```
  without flagging that this requires nightly.

- **Why it fails** : The user may copy-paste, see it compile on their machine (which has nightly), and not realize their CI or production builds on stable will fail. By the time the failure surfaces, the design assumes the unstable feature.

- **Correct** : Whenever an example uses `#![feature(...)]`, prefix it with "**NIGHTLY ONLY** - requires `rustup default nightly` or `cargo +nightly`. Stable alternative : ...". If no stable alternative exists, say so explicitly. NEVER silently hand the user a nightly-only solution as if it were standard.
