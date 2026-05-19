# Anti-Patterns: Build and Link Errors

Each anti-pattern lists the WRONG approach, WHY it fails, and the CORRECT fix.
These come from real Rust build-debugging sessions and the Cargo Book's
guidance. Targets Rust 1.85+, edition 2024.

## AP-1: Routine `cargo clean` for Every Build Error

### Wrong

```bash
# Any build error -> reflexively wipe the cache
cargo clean && cargo build
```

### Why it fails

`cargo clean` deletes the entire `target/` directory and forces a full rebuild
of every dependency. It is slow (minutes on a large workspace) and, critically,
it does NOT fix linker errors, missing libraries, version conflicts, or MSRV
mismatches. The error returns after the rebuild. Clean masks the absence of a
diagnosis: it makes the developer believe progress happened when nothing
changed.

### Correct

Diagnose first. Read the `note:` lines, run `cargo tree -d` for version
conflicts, check whether a `-dev` package is installed. Reserve `cargo clean`
for genuine cache corruption (`incremental compilation cache is corrupt`, a
`target/` copied between incompatible toolchains).

## AP-2: Ignoring `cargo tree -d` When a Duplicate-Symbol Error Appears

### Wrong

```
error: symbol `X` is already defined
```

Response: randomly bump dependencies, or add `[patch]` entries by guesswork,
without ever inspecting the graph.

### Why it fails

A duplicate-symbol error means a specific crate exists at two versions in the
tree. Without `cargo tree -d` you do not know WHICH crate, and without
`cargo tree -i <crate>` you do not know which dependency pulls the old version.
Guessing changes unrelated dependencies and can introduce new conflicts while
leaving the original one in place.

### Correct

```bash
cargo tree -d              # identify the duplicated crate
cargo tree -i <crate>      # identify who depends on the old version
```

Then update precisely the lagging dependency. Diagnosis precedes any change.

## AP-3: Globally Bumping All Dependencies to Fix One Conflict

### Wrong

```bash
# One crate conflicts -> update everything
cargo update
```

### Why it fails

A bare `cargo update` rewrites `Cargo.lock` for every dependency in the graph.
A single version conflict does not justify changing dozens of unrelated crates.
The blast radius is huge: new minor versions can introduce regressions,
behavior changes, or fresh conflicts, and the actual cause becomes impossible to
isolate in the diff.

### Correct

```bash
cargo update -p <lagging-crate>                       # update only what is needed
cargo update -p <crate> --precise <version>           # or set an exact version
```

Targeted updates keep the change reviewable and the lock-file diff minimal.

## AP-4: Pinning `=x.y.z` to Dodge a Version Conflict

### Wrong

```toml
[dependencies]
serde = "=1.0.188"     # locked exactly to silence a conflict
```

### Why it fails

An exact `=` requirement over-constrains resolution. It blocks every future
patch and minor release of the crate, including security fixes, and it
propagates: any other crate in the graph that needs a newer compatible `serde`
now fails to resolve. The conflict is not solved, it is frozen in place and made
contagious.

### Correct

Use a normal caret requirement (`serde = "1"`) and fix the real conflict by
updating the dependency that lags. If a hard override is genuinely required,
use `[patch.crates-io]` in the workspace root, which is explicit, centralized,
and removable, rather than scattering `=` pins through member manifests.

## AP-5: Assuming a Missing `-dev` Package Is a Rust Bug

### Wrong

```
/usr/bin/ld: cannot find -lssl
```

Response: file a Cargo issue, downgrade Rust, or spend hours editing `build.rs`.

### Why it fails

`cannot find -lssl` means the linkable artifact (`libssl.so` symlink and
headers) is not installed. On most Linux distributions the runtime library and
the development files ship in separate packages. The runtime `libssl3` can be
present while `libssl-dev` is absent. This is a system-packaging gap; rustc,
Cargo, and the crate are all behaving correctly.

### Correct

Install the development package:

```bash
sudo apt install libssl-dev          # Debian / Ubuntu
sudo dnf install openssl-devel       # Fedora
```

Confirm with `pkg-config --libs openssl` or `ls /usr/lib/x86_64-linux-gnu/libssl*`.
Document the OS package requirement in the project README.

## AP-6: Setting `LD_LIBRARY_PATH` at Runtime Instead of Fixing Link Config

### Wrong

```bash
# Binary fails to start: "error while loading shared libraries: libfoo.so"
LD_LIBRARY_PATH=/opt/foo/lib ./myapp
```

...and then baking that into every launch script and CI job.

### Why it fails

`LD_LIBRARY_PATH` is a runtime band-aid that papers over an incorrect build
configuration. The binary is not self-describing: anyone who runs it without the
exact environment variable gets a load failure. It breaks `cargo run`, breaks
deployment, breaks other users, and hides the fact that the link configuration
was wrong. The Cargo Book explicitly discourages depending on the build script's
implicit dynamic-library-path behavior for this reason.

### Correct

Fix the linkage at build time:

- For a system library, install it in a standard location and link it normally
  via `cargo::rustc-link-lib`, so the dynamic loader finds it without help.
- For a non-standard location, set the RPATH at build time so the path is
  embedded in the binary, for example via a linker arg in `.cargo/config.toml`:
  ```toml
  [target.x86_64-unknown-linux-gnu]
  rustflags = ["-C", "link-args=-Wl,-rpath,/opt/foo/lib"]
  ```
- Prefer static linking (`cargo::rustc-link-lib=static=foo` or a `-sys` crate's
  `bundled` feature) when the goal is a self-contained binary.

The resulting binary runs anywhere without an environment-variable ritual.
