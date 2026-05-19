# rust-core-stdlib-overview : anti-patterns

Common mistakes when using the Rust standard library, and the correct replacements. Each anti-pattern is sourced from the Rust documentation, the Clippy lint database, or `std` source comments.

---

## 1. Reaching for `linked-hash-map` or `LinkedList` when `Vec` or `VecDeque` is the right tool

Anti-pattern:

```rust
use std::collections::LinkedList;

let mut list: LinkedList<i32> = LinkedList::new();
list.push_back(1);
list.push_back(2);
list.push_back(3);
// O(n) traversal, terrible cache locality.
```

Why it fails: `LinkedList<T>` allocates every node separately. Cache locality is dramatically worse than `Vec<T>` and `VecDeque<T>`, and almost every operation people reach for (push, pop, iterate) is faster on `Vec` or `VecDeque`. The `std::collections::LinkedList` documentation itself states: "It is almost always better to use `Vec` or `VecDeque` because array-based containers are generally faster, more memory efficient, and make better use of CPU cache."

Fix: use `Vec<T>` for sequences; use `VecDeque<T>` when you need O(1) push and pop on both ends. ALWAYS prefer cache-friendly containers; use `LinkedList` only when you provably need O(1) splicing of large lists and have measured the alternative.

---

## 2. Using `std::sync::Mutex` inside async code

Anti-pattern:

```rust
use std::sync::Mutex;
use std::sync::Arc;

async fn handle(state: Arc<Mutex<Vec<u32>>>) {
    let mut guard = state.lock().unwrap();
    guard.push(1);
    some_async_call().await; // BAD: guard held across .await
}
```

Why it fails: `std::sync::Mutex` is a blocking OS mutex. Holding the `MutexGuard` across `.await` blocks the runtime worker thread for the entire suspended duration; if all workers are blocked the runtime deadlocks. The Tokio documentation flags this as a runtime-killer.

Fix: use `tokio::sync::Mutex` (or `tokio::sync::RwLock`) when the lock must be held across `.await`. If the critical section is purely synchronous and short, you may still use `std::sync::Mutex`, but ALWAYS drop the guard before any `.await`. See [[rust-core-async-runtime]] and [[rust-impl-async-tokio]].

---

## 3. Taking `&PathBuf` (or `&String`) instead of `&Path` (or `&str`)

Anti-pattern:

```rust
fn read_config(path: &PathBuf) -> std::io::Result<String> {
    std::fs::read_to_string(path)
}
```

Why it fails: callers must construct an owned `PathBuf` even when they have a `&Path`, `&str`, or string literal. The function gains no flexibility from the owned type because it does not mutate or store the path. Clippy lints this as `clippy::ptr_arg`.

Fix:

```rust
use std::path::Path;

fn read_config<P: AsRef<Path>>(path: P) -> std::io::Result<String> {
    std::fs::read_to_string(path)
}
// or simply:
fn read_config(path: &Path) -> std::io::Result<String> {
    std::fs::read_to_string(path)
}
```

ALWAYS accept the borrowed unsized type (`&Path`, `&str`, `&[T]`) in function signatures unless you genuinely need ownership. ALWAYS return owned types (`PathBuf`, `String`, `Vec<T>`) when producing fresh data.

---

## 4. Using blocking `std::fs` inside an async runtime

Anti-pattern:

```rust
#[tokio::main]
async fn main() {
    let contents = std::fs::read_to_string("/etc/hosts").unwrap();
    // BAD: blocks the Tokio worker thread for the duration of the syscall.
    println!("{contents}");
}
```

Why it fails: `std::fs::read_to_string` issues blocking syscalls. On a Tokio worker thread it stalls one of N workers; under load the whole runtime degrades or deadlocks if every worker is doing blocking I/O simultaneously.

Fix: use `tokio::fs::read_to_string` (or `async_std::fs`, or `smol::fs`), which dispatches to a blocking-friendly thread pool. For one-off legacy code, wrap with `tokio::task::spawn_blocking`:

```rust
let contents = tokio::task::spawn_blocking(|| {
    std::fs::read_to_string("/etc/hosts")
}).await??;
```

ALWAYS treat every `std::fs`, `std::net`, `std::process`, `std::thread::sleep`, and `std::sync::Mutex::lock` call as a blocking call when reasoning about async code.

---

## 5. Assuming `HashMap` iteration order is stable

Anti-pattern:

```rust
use std::collections::HashMap;

let mut m = HashMap::new();
m.insert("a", 1);
m.insert("b", 2);
m.insert("c", 3);

// BAD: serialise in insertion order? Iteration order? Both wrong.
let serialised: Vec<String> = m.iter().map(|(k, v)| format!("{k}={v}")).collect();
let expected = vec!["a=1".to_string(), "b=2".to_string(), "c=3".to_string()];
assert_eq!(serialised, expected); // FLAKES across runs and platforms
```

Why it fails: `HashMap` uses `RandomState` (seeded from the OS RNG) for hash-DoS resilience. Iteration order is deliberately randomised between programs, between insertion sequences, and is not guaranteed stable even within a single run after rehashing. The `std::collections::HashMap` documentation states: "The iteration order of HashMap and HashSet is randomly seeded and may change between executions."

Fix: choose the right container for the requirement.

- For sorted order: use `BTreeMap`.
- For insertion order: use the `indexmap` crate (`IndexMap`) ; not in `std`.
- For sorted output of a `HashMap`: collect into a `Vec` and sort:

```rust
let mut entries: Vec<_> = m.into_iter().collect();
entries.sort_by(|a, b| a.0.cmp(&b.0));
```

NEVER write tests, hashes, or serialisations that rely on `HashMap` iteration order. ALWAYS document the threat model when you replace `RandomState` with a deterministic hasher (e.g. for fuzzing reproduction or trusted-key benchmarks).

---

## 6. Using `SystemTime` to measure elapsed durations

Anti-pattern:

```rust
use std::time::SystemTime;

let start = SystemTime::now();
do_work();
let elapsed = SystemTime::now().duration_since(start).unwrap();
// BAD: SystemTime can jump backwards (NTP, manual clock change).
```

Why it fails: `SystemTime` is wall-clock time. It can move backwards when the system clock is adjusted by NTP, by the user, or by virtualisation. `duration_since` returns `Err(SystemTimeError)` when the new time precedes the old one, and `.unwrap()` then panics.

Fix: use `Instant` for elapsed durations. `Instant` is monotonic and is guaranteed to never go backwards.

```rust
use std::time::Instant;

let start = Instant::now();
do_work();
let elapsed = start.elapsed();
```

ALWAYS use `Instant` for measuring durations or timeouts. Use `SystemTime` only when you genuinely need wall-clock time (logging timestamps, file mtimes, communicating with external systems).

---

## 7. Calling `stdout()` repeatedly inside a tight loop without locking

Anti-pattern:

```rust
use std::io::{self, Write};

for i in 0..1_000_000 {
    writeln!(io::stdout(), "{i}").unwrap();
    // BAD: each io::stdout() call acquires the global stdout lock.
}
```

Why it fails: `io::stdout()` returns a fresh handle that acquires the global stdout lock on each `write`. In a tight loop this serialises every line through repeated lock acquisition.

Fix: acquire the lock once with `.lock()` and write to the held guard:

```rust
use std::io::{self, Write};

let stdout = io::stdout();
let mut out = stdout.lock();
for i in 0..1_000_000 {
    writeln!(out, "{i}").unwrap();
}
```

ALWAYS use `.lock()` (or wrap in a `BufWriter`) when writing many small chunks to stdout, stderr, or stdin.

---

## 8. Forgetting that `process::exit` skips destructors

Anti-pattern:

```rust
use std::process;

fn main() {
    let _file = std::fs::File::create("/tmp/state.lock").unwrap();
    // ... do work, maybe panic ...
    process::exit(1);
    // BAD: the File destructor does NOT run; the OS releases the fd,
    // but any Drop logic (e.g. write a footer, release a lock file)
    // is skipped.
}
```

Why it fails: `process::exit` is implemented as `libc::exit`. It terminates the process immediately without unwinding the stack, so no `Drop` impls run for values still on the stack. Any cleanup logic (releasing distributed locks, flushing buffered writes, removing a temp directory) is skipped.

Fix: return a `Result` from `main` (or use `std::process::ExitCode`) so the stack unwinds normally and `Drop` runs:

```rust
use std::process::ExitCode;

fn main() -> ExitCode {
    if let Err(e) = real_main() {
        eprintln!("error: {e}");
        return ExitCode::FAILURE;
    }
    ExitCode::SUCCESS
}
```

ALWAYS prefer returning from `main` over calling `process::exit`. Reserve `process::exit` for genuine emergency shutdown where running destructors is harmful (e.g. a corrupted heap detected at runtime).

---

## 9. Using `RandomState` (or any `HashMap`) under `#![no_std]`

Anti-pattern:

```rust
#![no_std]
extern crate alloc;

use alloc::collections::BTreeMap; // OK
use std::collections::HashMap;     // FAILS: std not available
```

Why it fails: `HashMap` lives in `std::collections` (not in `alloc`) because its default hasher `RandomState` needs the OS RNG for hash-DoS resilience. Under `#![no_std]`, `std` is not available.

Fix: depend on the `hashbrown` crate directly (which is the implementation `std::HashMap` uses) and supply a deterministic hasher:

```rust
// Cargo.toml: hashbrown = { version = "0.14", default-features = false }
use hashbrown::HashMap;
use core::hash::BuildHasherDefault;
// Pick a no-std-compatible hasher (e.g. ahash with no_std feature, or
// rustc_hash::FxHasher).
```

ALWAYS document the threat model when you remove DoS resilience; if attacker-controlled keys can reach the map, a non-random hasher is a vulnerability. See [[rust-impl-no-std]].

---

## 10. Mutating `env` variables concurrently (undefined behavior since 1.85)

Anti-pattern:

```rust
use std::env;
use std::thread;

fn main() {
    thread::spawn(|| {
        env::set_var("FOO", "bar"); // BAD: concurrent setenv is UB
    });
    let _ = env::var("FOO");
}
```

Why it fails: POSIX `setenv` and `getenv` are not thread-safe. Concurrent calls to `env::set_var` or `env::remove_var` from multiple threads (or concurrent `set_var` and `var`) race on a global, mutable C string table. Since Rust 1.85, `env::set_var` and `env::remove_var` are marked `unsafe` for this reason.

Fix: set environment variables ONLY at process start, before any other thread is spawned. NEVER mutate the environment after threads exist. If you need per-thread configuration, use thread-local storage (`thread_local!`) or pass values explicitly.

```rust
fn main() {
    unsafe {
        // Safe because no other threads exist yet.
        std::env::set_var("FOO", "bar");
    }
    // ... now spawn threads ...
}
```

ALWAYS treat process environment as immutable after the main thread has spawned anything else.
