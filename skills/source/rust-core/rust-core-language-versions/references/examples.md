# Examples : Editions, Channels, MSRV

Working examples. All code verified against Rust 1.85+, edition 2024 unless noted. Sources : blog.rust-lang.org and doc.rust-lang.org, verified 2026-05-19.

## 1. Minimal `Cargo.toml` per edition

### Edition 2024 (current default)

```toml
[package]
name = "my-app"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
license = "MIT OR Apache-2.0"

[dependencies]
```

### Edition 2021 (still supported)

```toml
[package]
name = "legacy-crate"
version = "0.1.0"
edition = "2021"
rust-version = "1.56"

[dependencies]
```

### Edition 2018

```toml
[package]
name = "older-crate"
version = "0.1.0"
edition = "2018"
rust-version = "1.31"

[dependencies]
```

### Edition 2015 (no `edition` field, or `edition = "2015"`)

```toml
[package]
name = "ancient-crate"
version = "0.1.0"
edition = "2015"

[dependencies]
```

## 2. `rust-toolchain.toml` examples

### Pin to a specific stable version

```toml
[toolchain]
channel = "1.85.0"
components = ["rustfmt", "clippy", "rust-src", "rust-analyzer"]
profile = "default"
```

### Pin to stable channel (auto-update on `rustup update`)

```toml
[toolchain]
channel = "stable"
components = ["rustfmt", "clippy"]
```

### Pin to nightly with specific date

```toml
[toolchain]
channel = "nightly-2025-05-15"
components = ["rustfmt", "clippy", "rust-src", "miri"]
```

### Pin including a custom target

```toml
[toolchain]
channel = "1.85.0"
components = ["rustfmt", "clippy", "rust-src"]
targets = ["wasm32-unknown-unknown", "x86_64-unknown-linux-musl"]
```

## 3. MSRV-aware resolver configuration

### Enable in `.cargo/config.toml`

```toml
[resolver]
incompatible-rust-versions = "fallback"
```

This requires Cargo 1.84+. Effect : when resolving dependencies, prefer older versions of crates if newer versions require a higher Rust than your declared `rust-version`.

### Disable explicitly (default behavior)

```toml
[resolver]
incompatible-rust-versions = "allow"
```

### Per-crate `Cargo.toml` declaring MSRV

```toml
[package]
name = "my-lib"
version = "1.0.0"
edition = "2024"
rust-version = "1.85"
license = "MIT OR Apache-2.0"

[dependencies]
serde = "1"
tokio = { version = "1", features = ["full"] }
```

## 4. Workspace with edition + MSRV inheritance

### Root `Cargo.toml`

```toml
[workspace]
resolver = "3"
members = ["crate-a", "crate-b", "crate-c"]

[workspace.package]
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
license = "MIT OR Apache-2.0"
authors = ["Your Name <you@example.com>"]

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
anyhow = "1"
```

### Member `crate-a/Cargo.toml`

```toml
[package]
name = "crate-a"
version.workspace = true
edition.workspace = true
rust-version.workspace = true
license.workspace = true
authors.workspace = true

[dependencies]
serde = { workspace = true }
anyhow = { workspace = true }
```

## 5. Edition migration log

Realistic migration of a 2021-edition crate to 2024.

### Before

```toml
# Cargo.toml
[package]
name = "mylib"
version = "0.3.2"
edition = "2021"
rust-version = "1.65"
```

```rust
// src/lib.rs
extern "C" {
    fn libc_strlen(s: *const u8) -> usize;
}

#[no_mangle]
pub extern "C" fn add(a: i32, b: i32) -> i32 {
    a + b
}

pub fn callsite() {
    unsafe {
        let n = libc_strlen(b"hello\0".as_ptr());
        println!("{n}");
    }
}
```

### Step 1 : run `cargo fix --edition`

```bash
$ cargo fix --edition
    Checking mylib v0.3.2
    Migrating src/lib.rs from 2021 edition to 2024
warning: extern blocks should be unsafe
   --> src/lib.rs:2:1
warning: `#[no_mangle]` attribute should be marked unsafe
   --> src/lib.rs:6:1
    Finished `dev` profile [unoptimized + debuginfo] target(s)
```

### After `cargo fix --edition`

```rust
// src/lib.rs (rewritten by cargo fix)
unsafe extern "C" {
    fn libc_strlen(s: *const u8) -> usize;
}

#[unsafe(no_mangle)]
pub extern "C" fn add(a: i32, b: i32) -> i32 {
    a + b
}

pub fn callsite() {
    unsafe {
        let n = libc_strlen(b"hello\0".as_ptr());
        println!("{n}");
    }
}
```

### Step 2 : bump edition + MSRV in `Cargo.toml`

```toml
[package]
name = "mylib"
version = "0.3.2"
edition = "2024"
rust-version = "1.85"
```

### Step 3 : verify

```bash
$ cargo build --all-targets
   Compiling mylib v0.3.2
    Finished `dev` profile [unoptimized + debuginfo] target(s)
$ cargo test
   Compiling mylib v0.3.2
    Finished `test` profile [unoptimized + debuginfo] target(s)
     Running unittests src/lib.rs
test result: ok. 0 passed; 0 failed
```

## 6. Channel switching examples

### One-off nightly invocation

```bash
# Build with nightly without changing default
cargo +nightly build

# Or via rustup run
rustup run nightly cargo build
```

### Permanently switch default

```bash
rustup default 1.85.0
# now `cargo build` uses 1.85.0 everywhere
```

### Install and use beta to test against next release

```bash
rustup toolchain install beta
cargo +beta build
cargo +beta test
```

### Project-local override via `rust-toolchain.toml`

```toml
# rust-toolchain.toml at repo root
[toolchain]
channel = "1.85.0"
```

```bash
$ rustup default stable   # stable is currently 1.87
$ cd path/to/project       # rust-toolchain.toml says 1.85.0
$ rustc --version
rustc 1.85.0 (4d91de4e4 2025-02-17)   # the project's pinned version
```

## 7. Async closures (1.85+)

```rust
// Rust 1.85+, edition 2024 (or 2021/2018/2015 — feature is not edition-gated)
async fn run_each<F, Fut>(items: Vec<String>, mut f: F)
where
    F: AsyncFnMut(String) -> (),
{
    for item in items {
        f(item).await;
    }
}

#[tokio::main]
async fn main() {
    let items = vec!["a".to_string(), "b".to_string()];
    run_each(items, async |s| {
        println!("processing {s}");
    }).await;
}
```

Source : Rust 1.85.0 release blog https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/.

## 8. Trait upcasting (1.86+)

```rust
// Rust 1.86+
trait Animal {
    fn name(&self) -> &str;
}

trait Dog: Animal {
    fn bark(&self) -> &str;
}

fn pet(animal: &dyn Animal) {
    println!("petting {}", animal.name());
}

fn run(dog: &dyn Dog) {
    // 1.86 allows direct upcast from &dyn Dog to &dyn Animal
    pet(dog);
    println!("the dog says {}", dog.bark());
}
```

Source : Rust 1.86.0 release blog https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/.

## 9. `asm!` jumps (1.87+)

```rust
// Rust 1.87+, requires unsafe
use std::arch::asm;

unsafe fn might_jump() {
    let mut x: u64 = 5;
    unsafe {
        asm!(
            "cmp {x}, 10",
            "jge 2f",
            "mov {x}, 99",
            "2:",
            x = inout(reg) x,
        );
    }
    println!("x = {x}");
}
```

Source : Rust 1.87.0 release blog https://blog.rust-lang.org/2025/05/15/Rust-1.87.0/.

## 10. CI matrix for MSRV verification

`.github/workflows/msrv.yml` :

```yaml
name: MSRV
on: [push, pull_request]
jobs:
  msrv:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        rust: ["1.85.0", "stable", "beta"]
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@master
        with:
          toolchain: ${{ matrix.rust }}
      - run: cargo build --all-targets
      - run: cargo test
```

ALWAYS include the declared MSRV in CI. Without it, MSRV claims drift silently as contributors add 1.86-only features without bumping `rust-version`.
