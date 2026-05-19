# Methods Reference: Build and Link Diagnostics

Complete command, directive, and environment-variable reference for diagnosing
and fixing build-link errors. Verified against the Cargo Book (build-scripts,
features, cargo-tree) for Rust 1.85+, edition 2024.

## cargo tree Flags

`cargo tree` renders the resolved dependency graph. The flags below are the
diagnostic core for link and version errors.

| Flag | Effect |
|------|--------|
| `-d`, `--duplicates` | Show only dependencies present in multiple versions. Implies `--invert`. |
| `-i <pkg>`, `--invert <pkg>` | Show reverse dependencies: which packages depend on `<pkg>`. |
| `-f <fmt>`, `--format <fmt>` | Format string per package. Default `{p}`. |
| `-e <kinds>`, `--edges <kinds>` | Dependency kinds to display (comma-separated). |
| `-p <pkg>`, `--package <pkg>` | Scope the tree to one package's subtree. |
| `--workspace` | Extend reverse-dependency display across the whole workspace. |

### `-d` / `--duplicates` (verbatim semantics)

> Show only dependencies which come in multiple versions (implies `--invert`).
> When used with the `-p` flag, only shows duplicates within the subtree of the
> given package.
>
> It can be beneficial for build times and executable sizes to avoid building
> that same package multiple times. This flag can help identify the offending
> packages. You can then investigate if the package that depends on the
> duplicate with the older version can be updated to the newer version so that
> only one instance is built.

### `-f` / `--format` placeholders

| Placeholder | Value |
|-------------|-------|
| `{p}`, `{package}` | Package name. |
| `{l}`, `{license}` | Package license. |
| `{r}`, `{repository}` | Package repository URL. |
| `{f}`, `{features}` | Comma-separated list of enabled features. |
| `{lib}` | Library name as used in a `use` statement. |

Example: `cargo tree -f "{p} {f}"` prints each package with its active features,
the fastest way to find a surprising feature.

### `-e` / `--edges` kinds

`all`, `normal`, `build`, `dev`, `features`, `no-normal`, `no-build`, `no-dev`,
`no-proc-macro`. Default is `normal,build,dev`. `normal`/`build`/`dev`/`all`
cannot be mixed with the `no-*` kinds.

`cargo tree -e features` adds feature edges so you can see exactly which feature
each dependency edge activates.

## build.rs Link Directives

Build scripts emit instructions on stdout prefixed `cargo::` (the older `cargo:`
single-colon spelling still works, edition 2024 prefers `cargo::`).

### `cargo::rustc-link-lib`

```
cargo::rustc-link-lib=[KIND[:MODIFIERS]=]NAME[:RENAME]
```

> The `rustc-link-lib` instruction tells Cargo to link the given library using
> the compiler's `-l` flag. This is typically used to link a native library
> using FFI.

`KIND` is `dylib` (default), `static`, or `framework` (macOS only).

```rust
println!("cargo::rustc-link-lib=dylib=z");      // -l z       (libz.so / libz.dylib)
println!("cargo::rustc-link-lib=static=mathx"); // -l static=mathx (libmathx.a)
println!("cargo::rustc-link-lib=framework=CoreFoundation"); // macOS
```

The `-l` flag is passed only to the package's library target when one exists;
all other targets reach the symbols through the library's public API.

### `cargo::rustc-link-search`

```
cargo::rustc-link-search=[KIND=]PATH
```

> The `rustc-link-search` instruction tells Cargo to pass the `-L` flag to the
> compiler to add a directory to the library search path.

`KIND` is `dependency`, `crate`, `native`, `framework`, or `all`. Use `native`
for system C libraries.

```rust
println!("cargo::rustc-link-search=native=/usr/local/lib");
```

Paths inside `OUT_DIR` are also added to the dynamic-library search-path
environment variable. The Cargo Book discourages relying on this: "Depending on
this behavior is discouraged since this makes it difficult to use the resulting
binary."

### Other relevant build.rs directives

| Directive | Purpose |
|-----------|---------|
| `cargo::rerun-if-changed=PATH` | Re-run build.rs only when `PATH` changes. |
| `cargo::rerun-if-env-changed=VAR` | Re-run build.rs when env `VAR` changes. |
| `cargo::rustc-cfg=KEY` | Emit a `cfg` flag for conditional compilation. |
| `cargo::metadata=KEY=VALUE` | Export metadata to dependent build scripts. |
| `cargo::warning=MESSAGE` | Print a build warning. |

## The `links` Key and `DEP_*` Convention

A crate declares `links = "foo"` in `[package]` to state it links the native
library `foo`. Cargo enforces that only one crate in the graph may link a given
native library, which is what produces the duplicate-symbol error when two major
versions of a `links` crate coexist.

A `links` crate's build script may emit `cargo::metadata=KEY=VALUE`. Cargo passes
this to IMMEDIATE dependents only (not transitive) as an environment variable:

```
DEP_<LINKS_VALUE_UPPERCASE>_<KEY_UPPERCASE>=value
```

> if the package `foo` depends on `bar`, which links `baz`, then if `bar`
> generates `key=value` as part of its build script metadata, then the build
> script of `foo` will have the environment variables `DEP_BAZ_KEY=value`.

This is how a higher-level crate discovers where a `-sys` crate placed its
headers and libraries.

## `-sys` Crate Environment Variables

A `foo-sys` crate links `libfoo` and provides raw FFI declarations. Most `-sys`
crates accept env vars to locate a system-installed library instead of building
from source. There is no single standard, but the common pattern is:

| Variable | Purpose |
|----------|---------|
| `<NAME>_LIB_DIR` | Directory containing the linkable library. |
| `<NAME>_INCLUDE_DIR` | Directory containing the C headers. |
| `<NAME>_STATIC` | Set to `1` to force static linking. |
| `<NAME>_NO_VENDOR` | Disable the crate's bundled-source fallback. |
| `PKG_CONFIG_PATH` | Where `pkg-config` looks for `.pc` files. |

Examples: `OPENSSL_LIB_DIR`, `SQLITE3_LIB_DIR`, `ZSTD_SYS_USE_PKG_CONFIG`. Always
read the specific crate's documentation for its exact variable names.

## cargo update Targeting

| Command | Effect |
|---------|--------|
| `cargo update` | Update every dependency to the newest compatible version. |
| `cargo update -p <crate>` | Update only `<crate>` (and what it newly requires). |
| `cargo update -p <crate> --precise <version>` | Set `<crate>` to an exact version in the lock file. |
| `cargo update --dry-run` | Show what would change without writing `Cargo.lock`. |

Use `-p` plus `--precise` for surgical version control. Reserve bare
`cargo update` for intentional whole-tree refreshes.

## Feature Unification Rules

> When a dependency is used by multiple packages, Cargo will use the union of
> all features enabled on that dependency when building it.

This guarantees a single copy of the dependency. Features must be additive:

> enabling a feature should not disable functionality, and it should usually be
> safe to enable any combination of features.

Resolver 2 (and resolver 3, default in edition 2024) avoids unifying features in
three cases: platform-specific dependencies for non-target architectures,
build-dependencies / proc-macros versus normal dependencies, and dev-dependencies
unless test/example targets are being built.

## MSRV-Aware Resolver (Rust 1.84+)

Setting `resolver = "3"` in the workspace `Cargo.toml` and a `rust-version` in
`[package]` makes Cargo prefer dependency versions whose MSRV is compatible with
the declared `rust-version`, instead of resolving to the newest version and
failing late with `requires rustc 1.YY`.

## Reading a Linker Error Block

```
error: linking with `cc` failed: exit status: 1
  |
  = note: <SYSTEM LINKER COMMAND, very long>
  = note: /usr/bin/ld: cannot find -lfoo: No such file or directory
          collect2: error: ld returned 1 exit status
```

The actionable line is the `note:` from `ld`, not the generic `error: linking
with cc failed` header. Always scroll to the `ld` diagnostic.

## Source References

- Cargo Book, build-scripts: https://doc.rust-lang.org/cargo/reference/build-scripts.html
- Cargo Book, features: https://doc.rust-lang.org/cargo/reference/features.html
- Cargo Book, cargo tree: https://doc.rust-lang.org/cargo/commands/cargo-tree.html
- Cargo Book, manifest (links key): https://doc.rust-lang.org/cargo/reference/manifest.html
