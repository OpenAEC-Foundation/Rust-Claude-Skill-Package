# Smart Pointers: Anti-Patterns

Real failure modes seen in the wild, with WHY each fails and the correct replacement. Verified against the standard library and the Rust Reference for Rust 1.85+, edition 2024.

---

## 1. `Arc<Mutex<T>>` when an atomic suffices

```rust
// BAD: shared counter with full mutex
use std::sync::{Arc, Mutex};
let counter = Arc::new(Mutex::new(0_usize));
```

**Why it fails**: `Mutex` serialises ALL access (including reads), allocates a `MutexGuard`, and risks poisoning. For a single primitive integer, this is roughly an order of magnitude more expensive than the correct primitive and adds failure modes (poison, holding-across-await) for nothing.

**Fix**: use `AtomicUsize` (or `AtomicU64`, `AtomicBool`, etc.). One CAS per increment, no guard, no poison.

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
let counter = Arc::new(AtomicUsize::new(0));
counter.fetch_add(1, Ordering::Relaxed);
```

Source: https://doc.rust-lang.org/std/sync/atomic/index.html

---

## 2. `Rc<T>` sent to another thread

```rust
// BAD: does not compile, and the design smell remains even if it did
use std::rc::Rc;
let r = Rc::new(0_u32);
std::thread::spawn(move || println!("{r}")); // E0277: Rc<u32> is not Send
```

**Why it fails**: `Rc<T>: !Send`. The refcount is non-atomic; sharing across threads would race and double-free or leak. The compile error is the easy case; harder is when `Rc` is buried inside a struct and you only discover the constraint at the thread boundary.

**Fix**: use `Arc<T>` from the start when the value may ever cross threads. Retrofitting from `Rc` to `Arc` later is invasive (every clone, every field type changes).

```rust
use std::sync::Arc;
let r = Arc::new(0_u32);
std::thread::spawn(move || println!("{r}"));
```

---

## 3. Holding a `RefCell` guard across a function call that re-enters

```rust
// BAD: runtime panic "already borrowed"
use std::cell::RefCell;
let r = RefCell::new(0_u32);

fn re_enter(r: &RefCell<u32>) { *r.borrow_mut() += 1; }

let g = r.borrow();          // Ref alive
re_enter(&r);                // BORROW BORROW panic: cannot borrow_mut while Ref outstanding
```

**Why it fails**: `RefCell` tracks borrow state at runtime. A live `Ref` blocks `borrow_mut()`; a live `RefMut` blocks both. Functions that re-enter the same cell (directly or via callbacks) panic with "already borrowed" or "already mutably borrowed".

**Fix**: limit the guard's scope to the smallest possible expression. Drop before calling out. For genuinely re-entrant code use `try_borrow()` / `try_borrow_mut()` and handle the `Err` branch.

```rust
let value = *r.borrow();    // borrow drops immediately
re_enter(&r);               // now safe to mutate
```

Source: https://doc.rust-lang.org/std/cell/struct.RefCell.html

---

## 4. `static mut` (or `lazy_static!`) for a lazy global instead of `OnceLock` / `LazyLock`

```rust
// BAD: edition 2024 hard error; even pre-2024 it is fragile
static mut CONFIG: Option<String> = None;
unsafe { CONFIG = Some("init".into()); }
let s: &str = unsafe { CONFIG.as_deref().unwrap_or("") };  // forbidden in 2024
```

**Why it fails**: edition 2024 raises `static_mut_refs` to a hard error: taking a shared or exclusive reference to a `static mut` is unsound under aliasing rules and now refused. Even before 2024, multiple threads racing the initialization caused UB; `lazy_static!` was the workaround.

**Fix**: use `OnceLock<T>` (1.70+) for thread-safe init-once or `LazyLock<T>` (1.80+) for deref-style statics. Std-native, lock-free after init, no `unsafe`.

```rust
use std::sync::OnceLock;
static CFG: OnceLock<String> = OnceLock::new();
fn cfg() -> &'static String {
    CFG.get_or_init(|| "init".to_string())
}
```

Source: https://doc.rust-lang.org/edition-guide/rust-2024/static-mut-references.html

---

## 5. `Box<T>` for a small `Copy` value that fits in a register

```rust
// BAD: heap allocation for a u32
let n: Box<u32> = Box::new(5);
let m: Box<bool> = Box::new(true);
```

**Why it fails**: `Box` allocates on the heap. For a value smaller than a pointer (like `u32`, `bool`, `char`), you pay one allocator round-trip, one deref per read, and one deallocation, in exchange for nothing. The Book is explicit on the stack-vs-heap cost difference.

**Fix**: store the value by value on the stack. Use `Box<T>` only when `T` is recursive, very large, a trait object, or genuinely needs heap ownership.

```rust
let n: u32 = 5;
let m: bool = true;
```

Source: https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html

---

## 6. `Rc<RefCell<Node>>` cycle without `Weak<T>` (memory leak)

```rust
// BAD: parent and child both Rc -> cycle -> leak
use std::rc::Rc;
use std::cell::RefCell;

struct Node {
    parent: RefCell<Option<Rc<Node>>>,      // strong back-edge: LEAK
    children: RefCell<Vec<Rc<Node>>>,
}
```

**Why it fails**: `Rc` drops the value only when the strong count reaches zero. Two nodes pointing at each other with `Rc` each contribute to the other's strong count, so neither count ever reaches zero. Memory leaks silently for the rest of the program.

**Fix**: make the back-edge `Weak<T>`. Forward edges stay `Rc<T>`.

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    parent: RefCell<Weak<Node>>,            // non-owning back-edge
    children: RefCell<Vec<Rc<Node>>>,       // owning forward-edge
}
```

The same fix applies to `Arc` graphs: use `std::sync::Weak<T>`.

Source: https://doc.rust-lang.org/book/ch15-06-reference-cycles.html

---

## 7. `Arc<RefCell<T>>` (refuses to compile, attempt to bypass via `unsafe` is UB)

```rust
// BAD: RefCell is !Sync, cannot live in Arc when shared across threads
use std::sync::Arc;
use std::cell::RefCell;
let _ = Arc::new(RefCell::new(0)); // compiles, but cannot Send-and-share across threads
```

**Why it fails**: `RefCell<T>: !Sync`. The compile-time check catches the cross-thread move; some users then reach for `unsafe impl Sync` to silence the compiler, producing data races on the borrow flag and UB.

**Fix**: use `Arc<Mutex<T>>` or `Arc<RwLock<T>>` for multi-thread interior mutability. The lock provides both the borrow check and the memory barrier `RefCell` lacks.

```rust
use std::sync::{Arc, Mutex};
let shared = Arc::new(Mutex::new(0_u32));
```

Source: https://doc.rust-lang.org/std/cell/struct.RefCell.html, https://doc.rust-lang.org/std/sync/struct.Mutex.html

---

## 8. Holding a `std::sync::MutexGuard` across `.await`

```rust
// BAD: deadlock or runtime panic with Tokio multi-thread runtime
use std::sync::Mutex;
let m = Mutex::new(0_u32);
async fn bug(m: &Mutex<u32>) {
    let mut g = m.lock().unwrap();
    *g += some_async_value().await;     // BAD: guard held across await
}
async fn some_async_value() -> u32 { 1 }
```

**Why it fails**: `std::sync::MutexGuard` is `!Send`. Holding it across `.await` makes the future `!Send`, breaking `tokio::spawn` (which requires `Send`). Even if you avoid that error (single-thread runtime), the runtime may park the task, leaving the lock held while other tasks block.

**Fix**: either compute the awaited value before locking, or use `tokio::sync::Mutex` whose guard is `Send`. See [[rust-impl-concurrency]] and [[rust-syntax-async-await]].

```rust
use tokio::sync::Mutex;
async fn good(m: &Mutex<u32>) {
    let v = some_async_value().await;
    let mut g = m.lock().await;
    *g += v;
}
async fn some_async_value() -> u32 { 1 }
```

Source: https://docs.rs/tokio/latest/tokio/sync/struct.Mutex.html

---

## 9. `Arc<Mutex<T>>` when many readers and rare writers exist

```rust
// SUBOPTIMAL: every reader serialises on Mutex
use std::sync::{Arc, Mutex};
let cache: Arc<Mutex<std::collections::HashMap<String, String>>> = Arc::new(Mutex::new(Default::default()));
```

**Why it fails**: `Mutex` serialises all access, including reads. With 16 reader threads, 15 are blocked every nanosecond. Throughput collapses.

**Fix**: use `Arc<RwLock<T>>`. Readers run concurrently; the writer takes exclusive access. Benchmark to confirm; under heavy contention `RwLock` can lose to `Mutex` due to writer starvation logic, but the read-mostly case is usually a clear win.

```rust
use std::sync::{Arc, RwLock};
let cache: Arc<RwLock<std::collections::HashMap<String, String>>> = Arc::new(RwLock::new(Default::default()));
```

Source: https://doc.rust-lang.org/std/sync/struct.RwLock.html

---

## 10. `lazy_static!` or `once_cell` crate in new code (Rust 1.80+)

```rust
// SUBOPTIMAL on 1.80+: external crate for what std provides
use once_cell::sync::Lazy;
static GREETING: Lazy<String> = Lazy::new(|| "hi".into());
```

**Why it fails**: not technically a bug, but it adds a dependency for functionality the standard library now ships. New code on 1.80+ should prefer `std::sync::LazyLock` (multi-thread) or `std::cell::LazyCell` (single-thread); 1.70+ has `OnceLock` / `OnceCell`.

**Fix**: use the std primitives.

```rust
use std::sync::LazyLock;
static GREETING: LazyLock<String> = LazyLock::new(|| "hi".into());
```

Source: https://blog.rust-lang.org/2024/07/25/Rust-1.80.0/

---

## 11. `Box<dyn Trait>` everywhere instead of generics

```rust
// SUBOPTIMAL: dynamic dispatch when static dispatch is cheap and clean
fn process(items: Vec<Box<dyn Iterator<Item = i32>>>) -> i32 {
    items.into_iter().flatten().sum()
}
```

**Why it fails**: every call goes through the vtable. Inlining is blocked. Each `Box` is a heap allocation. For homogeneous workloads this gives up substantial performance for no expressivity gain.

**Fix**: prefer generics (`impl Trait` / `<T: Trait>`) unless you genuinely need a heterogeneous collection or runtime-pluggable behavior.

```rust
fn process<I: Iterator<Item = i32>>(items: Vec<I>) -> i32 {
    items.into_iter().flatten().sum()
}
```

Use `Box<dyn Trait>` when: (a) you need a heterogeneous collection of different concrete types, (b) the function signature would otherwise leak many generic parameters, or (c) you are crossing an FFI / plugin boundary.

Source: https://doc.rust-lang.org/book/ch17-02-trait-objects.html

---

## 12. Calling `Pin::into_inner_unchecked` to "escape" pin restrictions

```rust
// BAD: unsound for !Unpin types
use std::pin::Pin;
let mut b = Box::pin(SomeUnpinType { /* ... */ });
let inner: &mut SomeUnpinType = unsafe { Pin::into_inner_unchecked(b.as_mut()) };
```

**Why it fails**: `into_inner_unchecked` exists for the rare case when the caller can statically prove the unpin invariant is preserved. For `!Unpin` types (self-referential futures, generators with internal pointers), bypassing pin and then moving the value is undefined behavior; the internal pointers become dangling.

**Fix**: stay within the safe pin API. Use `Pin::as_mut`, `Pin::as_ref`, and pin-projection (via the `pin-project-lite` crate or hand-written `unsafe` projection). See [[rust-syntax-async-await]]/references/pinning.md.

Source: https://doc.rust-lang.org/std/pin/struct.Pin.html#method.into_inner_unchecked

---

## Summary table

| Anti-pattern | Replacement |
|--------------|-------------|
| `Arc<Mutex<primitive>>` | `Arc<AtomicX>` |
| `Rc<T>` across threads | `Arc<T>` |
| `RefCell` guard across calls | shorter scope or `try_borrow*` |
| `static mut` lazy global | `OnceLock<T>` or `LazyLock<T>` |
| `Box<small_copy>` | by-value on the stack |
| `Rc<RefCell<Node>>` cycle | `Weak<T>` on back-edge |
| `Arc<RefCell<T>>` | `Arc<Mutex<T>>` or `Arc<RwLock<T>>` |
| `std::sync::Mutex` across `.await` | `tokio::sync::Mutex` |
| `Arc<Mutex<T>>` read-heavy | `Arc<RwLock<T>>` |
| `lazy_static!` / `once_cell` on 1.80+ | std `LazyLock` / `LazyCell` |
| `Box<dyn Trait>` everywhere | generics |
| `Pin::into_inner_unchecked` to escape | pin-projection |
