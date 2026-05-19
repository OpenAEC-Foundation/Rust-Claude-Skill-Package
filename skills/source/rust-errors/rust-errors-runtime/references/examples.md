# Runtime Panic Examples

Reproductions and deterministic fixes for each panic class. Every snippet
targets Rust 1.85+, edition 2024.

## Index Out of Bounds

### Reproduce

```rust
fn main() {
    let v = vec![10, 20, 30];
    let i = 5; // imagine this came from user input
    let x = v[i]; // PANIC: index out of bounds: the len is 3 but the index is 5
    println!("{x}");
}
```

### Fix: use `.get`

```rust
fn main() {
    let v = vec![10, 20, 30];
    let i = 5;
    match v.get(i) {
        Some(x) => println!("got {x}"),
        None => println!("index {i} is out of range (len {})", v.len()),
    }
}
```

For a function that should report the failure to its caller:

```rust
fn element_at(v: &[i32], i: usize) -> Result<i32, String> {
    v.get(i)
        .copied()
        .ok_or_else(|| format!("index {i} out of range, len {}", v.len()))
}
```

## unwrap on None

### Reproduce

```rust
fn main() {
    let parsed: Option<i32> = "not-a-number".parse().ok();
    let n = parsed.unwrap(); // PANIC: called `Option::unwrap()` on a `None` value
    println!("{n}");
}
```

### Fix: handle the `None` arm

```rust
fn main() {
    let n: i32 = "not-a-number".parse().unwrap_or(0);
    println!("{n}"); // 0, no panic

    // Or branch explicitly:
    match "42".parse::<i32>() {
        Ok(v) => println!("parsed {v}"),
        Err(e) => eprintln!("parse failed: {e}"),
    }
}
```

## unwrap on Err

### Reproduce

```rust
use std::fs;

fn main() {
    let contents = fs::read_to_string("missing.txt").unwrap();
    // PANIC: called `Result::unwrap()` on an `Err` value: Os { code: 2, ... }
    println!("{contents}");
}
```

### Fix: propagate with `?`

```rust
use std::fs;
use std::io;

fn load() -> io::Result<String> {
    let contents = fs::read_to_string("missing.txt")?; // returns the Err
    Ok(contents)
}

fn main() {
    match load() {
        Ok(text) => println!("{text}"),
        Err(e) => eprintln!("could not load file: {e}"),
    }
}
```

When a panic IS intended, document the invariant with `.expect`:

```rust
let config = std::env::var("APP_CONFIG")
    .expect("APP_CONFIG must be set by the launcher; this is a deployment bug");
```

## Integer Overflow

### Reproduce (dev profile panics, release wraps)

```rust
fn main() {
    let a: u8 = 200;
    let b: u8 = 100;
    let sum = a + b; // dev: PANIC "attempt to add with overflow"
                     // release: silently wraps to 44
    println!("{sum}");
}
```

### Fix: explicit checked arithmetic

```rust
fn main() {
    let a: u8 = 200;
    let b: u8 = 100;

    match a.checked_add(b) {
        Some(sum) => println!("sum = {sum}"),
        None => println!("sum overflows u8"),
    }

    let capped = a.saturating_add(b); // 255, clamped
    let wrapped = a.wrapping_add(b);  // 44, intentional wrap
    let (val, overflowed) = a.overflowing_add(b); // (44, true)
    println!("{capped} {wrapped} {val} {overflowed}");
}
```

### Force overflow panics in release

```toml
# Cargo.toml
[profile.release]
overflow-checks = true
```

## Division by Zero

### Reproduce

```rust
fn main() {
    let n = 10;
    let d = 0;
    let q = n / d; // PANIC in every build: attempt to divide by zero
    println!("{q}");
}
```

### Fix: guard or use checked_div

```rust
fn safe_div(n: i32, d: i32) -> Option<i32> {
    n.checked_div(d) // None when d == 0
}

fn main() {
    match safe_div(10, 0) {
        Some(q) => println!("quotient {q}"),
        None => println!("divisor was zero"),
    }

    // Floating point does NOT panic:
    let f = 10.0_f64 / 0.0; // inf, no panic
    println!("{f} is_infinite={}", f.is_infinite());
}
```

## Reading a Backtrace

```text
$ RUST_BACKTRACE=1 cargo run
thread 'main' panicked at src/main.rs:4:13:
index out of bounds: the len is 3 but the index is 5
stack backtrace:
   0: rust_begin_unwind
   1: core::panicking::panic_fmt
   2: core::panicking::panic_bounds_check
   3: myapp::main          <-- FIRST frame in your crate: the panic site
   4: core::ops::function::FnOnce::call_once
```

Skip the `core`/`std` machinery frames at the top. Frame 3, the first one
naming your crate, points at the panicking line. The panic header
(`src/main.rs:4:13`) also gives the exact location.

## catch_unwind at an FFI Boundary

```rust
use std::panic::{catch_unwind, AssertUnwindSafe};

fn risky_work(input: i32) -> i32 {
    assert!(input >= 0, "input must be non-negative");
    input * 2
}

/// Called from C. A Rust panic must never unwind into C.
#[unsafe(no_mangle)]
pub extern "C" fn compute(input: i32) -> i32 {
    let result = catch_unwind(AssertUnwindSafe(|| risky_work(input)));
    match result {
        Ok(value) => value,
        Err(_payload) => -1, // signal failure to the C caller
    }
}
```

With `panic = "abort"` the closure's panic kills the process before
`catch_unwind` can return `Err`. Keep `panic = "unwind"` when an FFI guard is
required.

## Clean Exit Without Skipping Drop

```rust
use std::process::ExitCode;

struct Resource;
impl Drop for Resource {
    fn drop(&mut self) {
        println!("Resource cleaned up");
    }
}

fn main() -> ExitCode {
    let _r = Resource;
    if std::env::args().count() < 2 {
        // Returning runs Drop for _r. process::exit(1) here would NOT.
        eprintln!("missing argument");
        return ExitCode::FAILURE;
    }
    ExitCode::SUCCESS
}
```
