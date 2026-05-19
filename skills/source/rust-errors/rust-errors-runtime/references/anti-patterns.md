# Runtime Panic Anti-Patterns

Each entry: the anti-pattern, WHY it fails, and the deterministic fix. Verified
against the Rust standard library, the Cargo Book, and the clippy lint
catalogue (Rust 1.85+, edition 2024).

## 1. `.unwrap()` on a genuinely fallible path in production code

```rust
// ANTI-PATTERN
let config = std::fs::read_to_string("config.toml").unwrap();
```

WHY IT FAILS: `read_to_string` fails on a missing file, a permissions error, or
a bad path, all normal operational conditions. `.unwrap()` turns each into a
process-killing panic with no recovery and a message that loses the path
context. The clippy `unwrap_used` restriction lint flags this.

FIX: propagate the error so the caller decides.

```rust
fn load_config(path: &str) -> std::io::Result<String> {
    std::fs::read_to_string(path)
}
```

If a panic IS intended, use `.expect("why this cannot fail")` so the message
documents the assumption. Keep `.unwrap()` for tests and throwaway prototypes
only.

## 2. Indexing `v[i]` when `i` comes from input

```rust
// ANTI-PATTERN
fn nth_word(words: &[&str], i: usize) -> &str {
    words[i] // PANIC when i >= words.len()
}
```

WHY IT FAILS: `v[i]` panics with `index out of bounds` for any `i >= len`. When
`i` originates from a user, a file, or a network message, the caller controls
whether your program crashes. This is a denial-of-service vector.

FIX: use `.get(i)`, which returns `Option`, and surface the failure.

```rust
fn nth_word<'a>(words: &'a [&'a str], i: usize) -> Option<&'a str> {
    words.get(i).copied()
}
```

## 3. Relying on unwind across an FFI boundary without `catch_unwind`

```rust
// ANTI-PATTERN
#[unsafe(no_mangle)]
pub extern "C" fn parse(ptr: *const u8, len: usize) -> i32 {
    let slice = unsafe { std::slice::from_raw_parts(ptr, len) };
    slice[0] as i32 // a panic here unwinds into C
}
```

WHY IT FAILS: an unwinding panic that crosses an `extern "C"` boundary into C
code is undefined behavior. Since Rust 1.81 the runtime aborts at the boundary
rather than risking UB, but either way the program dies and C never sees a
clean error.

FIX: wrap the body in `catch_unwind` and convert a panic into an error code.
Use `extern "C-unwind"` only when the C side genuinely supports unwinding.

```rust
use std::panic::{catch_unwind, AssertUnwindSafe};

#[unsafe(no_mangle)]
pub extern "C" fn parse(ptr: *const u8, len: usize) -> i32 {
    catch_unwind(AssertUnwindSafe(|| {
        let slice = unsafe { std::slice::from_raw_parts(ptr, len) };
        slice.first().copied().map(i32::from).unwrap_or(-1)
    }))
    .unwrap_or(-1)
}
```

## 4. Assuming release builds panic on integer overflow

```rust
// ANTI-PATTERN: "the dev build panicked on overflow, so release is safe too"
let total: u32 = price * quantity; // release: WRAPS silently to a wrong value
```

WHY IT FAILS: `overflow-checks` defaults to `true` in dev and `false` in
release. In a release build `price * quantity` wraps in two's complement and
produces a wrong number with no panic and no warning. Money, sizes, and offsets
become corrupt silently.

FIX: use checked arithmetic where overflow is possible, or force the panic in
release.

```rust
let total = price
    .checked_mul(quantity)
    .ok_or("order total overflows u32")?;
```

```toml
# Or, to keep overflow panics in release builds:
[profile.release]
overflow-checks = true
```

## 5. `catch_unwind` used as general error handling instead of `Result`

```rust
// ANTI-PATTERN
let outcome = std::panic::catch_unwind(|| {
    let n: i32 = read_user_input().parse().unwrap(); // panic used as control flow
    n * 2
});
```

WHY IT FAILS: `catch_unwind` is for FFI boundaries and thread isolation, not
for recoverable errors. Using it as try/catch is slow, loses the typed error,
cannot catch anything under `panic = "abort"`, and the standard library
explicitly states it is not a general try/catch mechanism. Dropping the `Err`
payload can itself panic.

FIX: return a typed `Result` and propagate with `?`.

```rust
fn doubled() -> Result<i32, std::num::ParseIntError> {
    let n: i32 = read_user_input().parse()?;
    Ok(n * 2)
}
```

## 6. `process::exit` mid-function skipping local Drop

```rust
// ANTI-PATTERN
fn run() {
    let _guard = TempDir::new(); // expects Drop to delete the directory
    if something_wrong() {
        std::process::exit(1); // _guard is NOT dropped, temp dir leaks
    }
}
```

WHY IT FAILS: `process::exit` terminates the process without running the
destructors of local variables still on the stack. Cleanup tied to `Drop`
(temp files, lock release, flushing buffered writers, database commits) is
silently skipped.

FIX: return a value out of `main` (or up the call stack) so the stack unwinds
normally and every `Drop` runs.

```rust
use std::process::ExitCode;

fn run() -> ExitCode {
    let _guard = TempDir::new();
    if something_wrong() {
        return ExitCode::FAILURE; // _guard dropped here, temp dir removed
    }
    ExitCode::SUCCESS
}

fn main() -> ExitCode {
    run()
}
```

## 7. `panic!` inside a `Drop` implementation

```rust
// ANTI-PATTERN
impl Drop for Connection {
    fn drop(&mut self) {
        self.close().expect("close must succeed"); // panics if close fails
    }
}
```

WHY IT FAILS: if a `Drop` runs while the stack is already unwinding from
another panic, a second panic makes the runtime abort the whole process
immediately. There is no recovery and no further cleanup.

FIX: never panic in `Drop`. Log a cleanup failure and continue.

```rust
impl Drop for Connection {
    fn drop(&mut self) {
        if let Err(e) = self.close() {
            eprintln!("warning: failed to close connection: {e}");
        }
    }
}
```
