# rust-impl-cargo-project / methods.md

Complete reference for every `Cargo.toml` key relevant to a single-crate project. Verified against the [Cargo manifest reference][cargo-manifest], [Cargo features reference][cargo-features], and [Cargo profiles reference][cargo-profiles] on 2026-05-19.

---

## 1. `[package]` keys

| Key | Type | Required | Default | Notes |
|-----|------|----------|---------|-------|
| `name` | string | yes | n/a | `[a-z0-9_-]+`, max 64 chars, cannot be empty. |
| `version` | SemVer string | no (publish: yes) | `"0.0.0"` | E.g. `"1.2.3-alpha.1"`. |
| `edition` | string | no | `"2015"` if absent; `cargo new` writes the latest | `"2015"`, `"2018"`, `"2021"`, `"2024"`. |
| `rust-version` | string | no | none | MSRV. Enables MSRV-aware resolver behavior. |
| `description` | string | crates.io: yes | none | Plain text, NOT Markdown. |
| `documentation` | URL | no | docs.rs auto-link | Set explicitly when hosting elsewhere. |
| `readme` | path or `false` | no | auto-detect `README.md` / `README.txt` / `README` | `false` suppresses. |
| `homepage` | URL | no | none | Omit if same as `repository` / `documentation`. |
| `repository` | URL | no | none | Source-control URL. |
| `license` | SPDX 2.3 expr | crates.io: one of license/license-file | none | E.g. `"MIT OR Apache-2.0"`. |
| `license-file` | path | crates.io: one of license/license-file | none | For non-SPDX licenses. |
| `authors` | array<string> | no | none | Deprecated for new crates. |
| `keywords` | array<string> | no | none | Max 5; each <=20 chars on crates.io. |
| `categories` | array<string> | no | none | Max 5; must match crates.io slugs. |
| `workspace` | path | no | auto-detect | Points to workspace root. |
| `build` | path or `false` | no | `"build.rs"` if present | Set `false` to disable build script. |
| `links` | string | no | none | Native library name; one crate per `links` value. |
| `exclude` | array<glob> | no | none | Gitignore-style globs not to package. |
| `include` | array<glob> | no | none | Overrides `exclude` when set. |
| `publish` | bool or array<registry> | no | `true` | `false` blocks `cargo publish`. |
| `metadata` | table | no | none | Free-form, ignored by Cargo, used by other tools. |
| `default-run` | string | no | none | Name of `[[bin]]` to use when `cargo run` has no `--bin`. |
| `autobins` | bool | no | `true` | Disable auto-discovery of `src/bin/*`. |
| `autolib` | bool | no | `true` | Disable auto-discovery of `src/lib.rs`. |
| `autoexamples` | bool | no | `true` | Disable auto-discovery of `examples/`. |
| `autotests` | bool | no | `true` | Disable auto-discovery of `tests/`. |
| `autobenches` | bool | no | `true` | Disable auto-discovery of `benches/`. |
| `resolver` | `"1"` / `"2"` / `"3"` | no | edition-dependent | `"3"` requires Rust 1.84+. |

---

## 2. `[lib]` and `[[bin]]` keys (only when overriding defaults)

| Key | Applies to | Default | Notes |
|-----|------------|---------|-------|
| `name` | both | crate name | Target name. |
| `path` | both | `src/lib.rs` / `src/main.rs` / `src/bin/<name>.rs` | Source-file path. |
| `crate-type` | `[lib]` | `["lib"]` | `"lib"`, `"rlib"`, `"dylib"`, `"cdylib"`, `"staticlib"`, `"proc-macro"`. |
| `proc-macro` | `[lib]` | `false` | Shorthand for `crate-type = ["proc-macro"]`. |
| `test` | both | `true` | Whether `cargo test` runs the target. |
| `bench` | both | `true` | Whether `cargo bench` runs the target. |
| `doctest` | `[lib]` | `true` | Whether doctests run. |
| `doc` | both | `true` (lib) / `false` (bin) | Whether rustdoc emits docs. |
| `harness` | both | `true` | `false` disables the built-in test harness. |
| `edition` | both | `[package].edition` | Per-target edition override. |
| `required-features` | `[[bin]]` | none | Bin is only built when these features are enabled. |

---

## 3. Dependency tables

Three top-level dependency tables exist plus target-specific variants:

```toml
[dependencies]                  # built into the crate, exposed to consumers
[dev-dependencies]              # only for tests/examples/benches/doctests
[build-dependencies]            # only for build.rs
[target.<cfg-or-triple>.dependencies]
[target.<cfg-or-triple>.dev-dependencies]
[target.<cfg-or-triple>.build-dependencies]
```

`<cfg-or-triple>` examples: `"x86_64-unknown-linux-gnu"`, `'cfg(unix)'`, `'cfg(target_os = "macos")'`.

### Dependency-entry fields

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| `version` | SemVer requirement | none | Mutually compatible with `path` / `git`. |
| `path` | path | none | Local override; ignored when published. |
| `git` | URL | none | Git source. |
| `branch` / `tag` / `rev` | string | git default branch | Choose at most one. |
| `features` | array<string> | `[]` | Extra features to enable. |
| `default-features` | bool | `true` | `false` disables the dep's `default` feature. |
| `optional` | bool | `false` | `true` creates an implicit feature of the same name. |
| `package` | string | dep key | Real crate name when key is a local alias. |
| `registry` | string | `crates.io` | Alternate registry name configured in `.cargo/config.toml`. |
| `public` | bool | unstable | Re-export visibility (`-Zpublic-dependency`); not stable. |

### Version-requirement operators

| Operator | Example | Range |
|----------|---------|-------|
| caret (implicit) | `"1.2.3"` | `>=1.2.3, <2.0.0` |
| caret (explicit) | `"^1.2.3"` | `>=1.2.3, <2.0.0` |
| tilde | `"~1.2.3"` | `>=1.2.3, <1.3.0` |
| exact | `"=1.2.3"` | `=1.2.3` |
| wildcard | `"1.*"` | `>=1.0.0, <2.0.0` |
| comparison | `">1, <=2"` | range expression |
| any | `"*"` | any version (BANNED for libraries) |

A caret requirement on `0.x.y` is special: `"0.2.3"` means `>=0.2.3, <0.3.0`; `"0.0.3"` means `=0.0.3`.

---

## 4. `[features]` keys and value forms

```toml
[features]
default        = ["std", "rayon"]
std            = []
serde          = ["dep:serde"]
async          = ["dep:tokio", "serde?/derive"]
nightly        = []
full           = ["std", "serde", "async"]
```

Feature value forms inside a feature's array:

| Form | Meaning | Stabilised |
|------|---------|------------|
| `"other"` | enable another feature in this crate | always |
| `"dep:foo"` | enable optional dep `foo` without creating an implicit feature | 1.60 |
| `"foo/bar"` | enable feature `bar` of dep `foo` AND enable `foo` if optional | always |
| `"foo?/bar"` | enable feature `bar` of dep `foo` ONLY if `foo` is enabled elsewhere | 1.60 |

The `default` feature is special: it is enabled unless the consumer passes `--no-default-features` or sets `default-features = false`.

---

## 5. `[profile.<name>]` keys

Built-in profiles: `dev`, `release`, `test` (inherits `dev`), `bench` (inherits `release`).

| Key | Type | dev | release | Per-package override? |
|-----|------|-----|---------|------------------------|
| `opt-level` | 0..=3 / `"s"` / `"z"` | `0` | `3` | yes |
| `debug` | bool / `0`..=`2` / `"line-tables-only"` | `true` | `false` | yes |
| `split-debuginfo` | `"off"` / `"packed"` / `"unpacked"` | platform-dep | platform-dep | yes |
| `debug-assertions` | bool | `true` | `false` | yes |
| `overflow-checks` | bool | `true` | `false` | yes |
| `lto` | `false` / `"thin"` / `true` / `"fat"` / `"off"` | `false` | `false` | NO |
| `panic` | `"unwind"` / `"abort"` | `"unwind"` | `"unwind"` | NO |
| `incremental` | bool | `true` | `false` | NO |
| `codegen-units` | u32 | `256` | `16` | yes |
| `strip` | `"none"` / `"debuginfo"` / `"symbols"` / `true` | `"none"` | `"none"` | yes |
| `rpath` | bool | `false` | `false` | NO |
| `inherits` | profile name | n/a | n/a | (only for custom profiles) |

`[profile.<name>.package.<spec>]` and `[profile.<name>.build-override]` accept the subset of keys marked "yes" above. `package."*"` matches every non-workspace dependency.

---

## 6. `[patch]` and `[replace]`

```toml
[patch.crates-io]
serde = { path = "../serde" }
libc  = { git = "https://github.com/me/libc", branch = "fix" }

# Patching another registry by name
[patch.my-registry]
foo = { version = "1.2.3", path = "../foo" }
```

Rules:

- Patch entries must resolve to a version that satisfies the patched crate's version constraints from the original source.
- `[patch]` only affects the workspace root; transitive `[patch]` from a dep is ignored.
- `[replace]` is deprecated; use `[patch]`.

---

## 7. `[lints]` table

```toml
[lints.rust]
unsafe_code         = "forbid"
unused_imports      = "deny"
missing_docs        = { level = "warn", priority = -1 }

[lints.clippy]
all                 = { level = "warn", priority = -1 }
pedantic            = { level = "warn", priority = -1 }
enum_glob_use       = "deny"
```

| Key | Type | Notes |
|-----|------|-------|
| level | `"forbid"` / `"deny"` / `"warn"` / `"allow"` | required when the value is a table |
| priority | signed integer | default `0`; lower priorities are overridden by higher ones |

Tool name comes from the prefix before `::`: `unsafe_code` -> `rust`; `clippy::pedantic` -> `clippy`. Cargo applies `[lints]` only to the current package, never to dependencies.

In a workspace, set `lints.workspace = true` in a member's `Cargo.toml` to inherit `[workspace.lints]` from the root (see [[rust-impl-workspaces]]).

---

## 8. Resolver field

```toml
[package]
resolver = "3"
```

| Value | Behaviour |
|-------|-----------|
| `"1"` | legacy resolver (Rust < 1.51 default) |
| `"2"` | feature-unification fix; default in editions 2021 and earlier |
| `"3"` | MSRV-aware resolver; default in edition 2024 (Rust 1.85+) |

The resolver is set on the root `Cargo.toml` only. Workspaces declare it in `[workspace]`, single-crate projects in `[package]`.

MSRV-aware resolver can also be enabled host-wide via `.cargo/config.toml`:

```toml
[resolver]
incompatible-rust-versions = "fallback"
```

CI override: `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS=allow cargo update`.

[cargo-manifest]: https://doc.rust-lang.org/cargo/reference/manifest.html
[cargo-features]: https://doc.rust-lang.org/cargo/reference/features.html
[cargo-profiles]: https://doc.rust-lang.org/cargo/reference/profiles.html
