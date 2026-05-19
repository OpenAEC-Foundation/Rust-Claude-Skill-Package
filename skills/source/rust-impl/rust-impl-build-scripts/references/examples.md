# build.rs : complete examples

Five complete, copy-paste-runnable examples of `build.rs` covering the most common production scenarios. Every example is self-contained : `Cargo.toml` snippet + `build.rs` + relevant `src/` glue.

All scripts assume Rust 1.85+ and edition 2024. Verified against [Cargo build-scripts][cargo-build]. Last verified : 2026-05-19.

---

## Example 1 : pure code generation (no native deps)

Use case : you have a small DSL or schema file (here `data/protocol.txt`) and want to emit Rust constants from it at build time.

### Cargo.toml

```toml
[package]
name    = "codegen-demo"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
```

(No `[build-dependencies]` needed: the script only uses `std`.)

### build.rs

```rust
use std::env;
use std::fs;
use std::path::PathBuf;

fn main() {
    println!("cargo::rerun-if-changed=build.rs");
    println!("cargo::rerun-if-changed=data/protocol.txt");

    let out_dir = PathBuf::from(env::var_os("OUT_DIR").expect("OUT_DIR not set"));
    let spec    = fs::read_to_string("data/protocol.txt")
        .expect("failed to read data/protocol.txt");

    let mut generated = String::from("// AUTO-GENERATED. DO NOT EDIT.\n");
    for (i, line) in spec.lines().enumerate() {
        let name  = format!("OP_{i}");
        let value = line.trim();
        generated.push_str(&format!("pub const {name}: &str = {value:?};\n"));
    }

    fs::write(out_dir.join("ops.rs"), generated)
        .expect("failed to write ops.rs");
}
```

### src/lib.rs

```rust
include!(concat!(env!("OUT_DIR"), "/ops.rs"));

#[cfg(test)]
mod tests {
    use super::*;
    #[test] fn first_op_present() { assert!(!OP_0.is_empty()); }
}
```

### data/protocol.txt

```
hello
world
ping
```

---

## Example 2 : compile and link a C helper (`cc` crate)

Use case : a small C file shipped with the crate that exposes one function.

### Cargo.toml

```toml
[package]
name    = "cc-demo"
version = "0.1.0"
edition = "2024"
links   = "cchelper"          # claim ownership of native lib name

[build-dependencies]
cc = "1"
```

### build.rs

```rust
fn main() {
    println!("cargo::rerun-if-changed=src/helper.c");
    println!("cargo::rerun-if-changed=src/helper.h");

    cc::Build::new()
        .file("src/helper.c")
        .include("src")
        .compile("cchelper");
    // cc emits `cargo::rustc-link-lib=static=cchelper`
    // and `cargo::rustc-link-search=native=<OUT_DIR>` for us.
}
```

### src/helper.h

```c
#ifndef CCHELPER_H
#define CCHELPER_H
int cchelper_add(int a, int b);
#endif
```

### src/helper.c

```c
#include "helper.h"
int cchelper_add(int a, int b) { return a + b; }
```

### src/lib.rs

```rust
unsafe extern "C" {
    fn cchelper_add(a: i32, b: i32) -> i32;
}

pub fn add(a: i32, b: i32) -> i32 {
    // SAFETY: cchelper_add is pure arithmetic; no preconditions.
    unsafe { cchelper_add(a, b) }
}
```

See [[rust-impl-ffi-bindgen]] for the wider `extern "C"` / `#[repr(C)]` discussion.

---

## Example 3 : bindgen wrapper for a system library

Use case : wrap `libz` (zlib) by running `bindgen` on its header at build time.

### Cargo.toml

```toml
[package]
name    = "zlib-wrap"
version = "0.1.0"
edition = "2024"
links   = "z"

[build-dependencies]
bindgen    = "0.71"
pkg-config = "0.3"
```

### wrapper.h

```c
#include <zlib.h>
```

### build.rs

```rust
use std::env;
use std::path::PathBuf;

fn main() {
    println!("cargo::rerun-if-changed=wrapper.h");

    // Discover zlib via pkg-config; this also emits the
    // necessary rustc-link-lib + rustc-link-search lines.
    let zlib = pkg_config::Config::new()
        .atleast_version("1.2")
        .probe("zlib")
        .expect("zlib not found via pkg-config");

    let mut builder = bindgen::Builder::default()
        .header("wrapper.h")
        // Auto-emit rerun-if-changed for every #include'd header.
        .parse_callbacks(Box::new(bindgen::CargoCallbacks::new()));

    for path in &zlib.include_paths {
        builder = builder.clang_arg(format!("-I{}", path.display()));
    }

    let bindings = builder
        .generate()
        .expect("bindgen failed");

    let out_dir = PathBuf::from(env::var_os("OUT_DIR").unwrap());
    bindings
        .write_to_file(out_dir.join("bindings.rs"))
        .expect("could not write bindings.rs");
}
```

### src/lib.rs

```rust
#![allow(non_camel_case_types, non_snake_case, non_upper_case_globals)]
include!(concat!(env!("OUT_DIR"), "/bindings.rs"));
```

ALWAYS use `bindgen::CargoCallbacks::new()` so transitive header changes invalidate the cached bindings. Without it, editing `zlib.h` does NOT rebuild your crate.

---

## Example 4 : platform / feature detection via `rustc-cfg`

Use case : enable an optimised SIMD path on `x86_64` and `aarch64`, but only when SIMD is actually requested via env var.

### Cargo.toml

```toml
[package]
name    = "feature-detect"
version = "0.1.0"
edition = "2024"
```

### build.rs

```rust
use std::env;

fn main() {
    println!("cargo::rerun-if-changed=build.rs");
    println!("cargo::rerun-if-env-changed=MYCRATE_FORCE_SIMD");

    // Register every cfg we may emit (Rust 1.80+ lints unexpected cfgs).
    println!("cargo::rustc-check-cfg=cfg(has_simd)");
    println!("cargo::rustc-check-cfg=cfg(target_supports_simd)");

    let arch = env::var("CARGO_CFG_TARGET_ARCH").unwrap();
    let supports_simd = matches!(arch.as_str(), "x86_64" | "aarch64");
    if supports_simd {
        println!("cargo::rustc-cfg=target_supports_simd");
    }

    let forced = env::var("MYCRATE_FORCE_SIMD").is_ok();
    if supports_simd && forced {
        println!("cargo::rustc-cfg=has_simd");
        println!("cargo::warning=SIMD path enabled via MYCRATE_FORCE_SIMD");
    }
}
```

### src/lib.rs

```rust
#[cfg(has_simd)]      mod simd;
#[cfg(not(has_simd))] mod scalar;

#[cfg(has_simd)]      pub use simd::sum;
#[cfg(not(has_simd))] pub use scalar::sum;
```

---

## Example 5 : embed git commit + build time

Use case : a CLI that wants `--version` to show `1.2.3 (abc1234, built 2026-05-19)`.

### Cargo.toml

```toml
[package]
name    = "vermeta"
version = "1.2.3"
edition = "2024"
```

### build.rs

```rust
use std::process::Command;
use std::time::{SystemTime, UNIX_EPOCH};

fn main() {
    // Trigger a rebuild when HEAD or the current branch ref changes.
    println!("cargo::rerun-if-changed=.git/HEAD");
    println!("cargo::rerun-if-changed=.git/refs/heads");

    let git_sha = Command::new("git")
        .args(["rev-parse", "--short=12", "HEAD"])
        .output()
        .ok()
        .and_then(|o| (o.status.success()).then(|| o.stdout))
        .and_then(|b| String::from_utf8(b).ok())
        .map(|s| s.trim().to_string())
        .unwrap_or_else(|| "unknown".to_string());

    let unix_secs = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .map(|d| d.as_secs())
        .unwrap_or(0);

    println!("cargo::rustc-env=GIT_COMMIT={git_sha}");
    println!("cargo::rustc-env=BUILD_UNIX_TIME={unix_secs}");
}
```

### src/main.rs

```rust
fn main() {
    println!(
        "vermeta {ver} ({sha}, built {ts})",
        ver = env!("CARGO_PKG_VERSION"),
        sha = env!("GIT_COMMIT"),
        ts  = env!("BUILD_UNIX_TIME"),
    );
}
```

---

## Combined example : everything at once

A real-world `-sys` crate often combines patterns 2, 3, 4 and 5. The skeleton :

```rust
use std::env;
use std::path::PathBuf;

fn main() {
    // 1. Watchlist
    println!("cargo::rerun-if-changed=wrapper.h");
    println!("cargo::rerun-if-changed=src/glue.c");
    println!("cargo::rerun-if-env-changed=MYLIB_PREFIX");

    // 2. Register custom cfg
    println!("cargo::rustc-check-cfg=cfg(mylib_has_v2_api)");

    // 3. Locate the native lib (system or vendored)
    let prefix = env::var("MYLIB_PREFIX").ok();
    let lib_info = if let Some(p) = prefix {
        manual_probe(&p)
    } else {
        pkg_config::probe_library("mylib").expect("mylib not found")
    };

    // 4. Build glue
    cc::Build::new()
        .file("src/glue.c")
        .includes(&lib_info.include_paths)
        .compile("mylibglue");

    // 5. Generate bindings
    let out_dir = PathBuf::from(env::var_os("OUT_DIR").unwrap());
    let mut builder = bindgen::Builder::default()
        .header("wrapper.h")
        .parse_callbacks(Box::new(bindgen::CargoCallbacks::new()));
    for inc in &lib_info.include_paths {
        builder = builder.clang_arg(format!("-I{}", inc.display()));
    }
    builder.generate().unwrap()
        .write_to_file(out_dir.join("bindings.rs"))
        .unwrap();

    // 6. Conditional cfg based on probe
    if lib_info.version.starts_with("2.") {
        println!("cargo::rustc-cfg=mylib_has_v2_api");
    }
}

struct LibInfo {
    include_paths: Vec<PathBuf>,
    version:       String,
}

fn manual_probe(_prefix: &str) -> LibInfo {
    // ... read prefix/lib + prefix/include manually,
    //     emit rustc-link-search=native=... and rustc-link-lib=...
    unimplemented!()
}
```

[cargo-build]: https://doc.rust-lang.org/cargo/reference/build-scripts.html
