# Memory Model: Anti-Patterns

Each entry: the bad pattern, why it fails (root cause), and the correct fix. Patterns sourced from official documentation, Clippy lints, and the Rust error code index.

---

## AP-1: Slapping `.clone()` on everything to "fix" the borrow checker

### Bad

```rust
fn process(name: String) -> usize { name.len() }

fn main() {
    let name = String::from("freek");
    let _a = process(name.clone());
    let _b = process(name.clone());
    let _c = process(name.clone());
    println!("{name}");
}
```

### Why it fails

- Every `.clone()` on a `String` allocates a new heap buffer and copies the bytes. This is O(n) work and an allocation each time, all to satisfy the borrow checker for an operation that needs no ownership.
- Clippy's `redundant_clone` lint flags these in obvious cases (`https://rust-lang.github.io/rust-clippy/master/#redundant_clone`).
- The deeper cost: cloning hides the real design question ("does this function need ownership?"). If the answer is no, the function signature should change.

### Fix

```rust
fn process(name: &str) -> usize { name.len() }

fn main() {
    let name = String::from("freek");
    let _a = process(&name);
    let _b = process(&name);
    let _c = process(&name);
    println!("{name}");
}
```

ALWAYS look at the callee first. If it only reads, take `&T` (or `&str` for `String`, `&[T]` for `Vec<T>`). Reach for clone() only when you genuinely need two independent owners or the type is cheap to clone (`Arc<T>`, primitive `Copy`).

---

## AP-2: Wrapping a counter in `Arc<Mutex<T>>` when an atomic suffices

### Bad

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0u64));
    let mut hs = vec![];
    for _ in 0..1000 {
        let c = Arc::clone(&counter);
        hs.push(thread::spawn(move || {
            let mut n = c.lock().unwrap();
            *n += 1;
        }));
    }
    for h in hs { h.join().unwrap(); }
    println!("{}", *counter.lock().unwrap());
}
```

### Why it fails

- `Mutex::lock` performs a syscall on contention, parks the thread, wakes it, and serializes all writers behind a single lock.
- For an `u64` counter, **an atomic `fetch_add` is a single CPU instruction**. No syscall, no parking, no contention beyond the cache line.
- Under heavy contention, the `Mutex` version is orders of magnitude slower and consumes far more CPU.
- The `Arc<Mutex<u64>>` pattern is so common it has a name: "lock-where-you-could-atomic". It is a smell.

### Fix

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};
use std::thread;

fn main() {
    let counter = Arc::new(AtomicU64::new(0));
    let mut hs = vec![];
    for _ in 0..1000 {
        let c = Arc::clone(&counter);
        hs.push(thread::spawn(move || {
            c.fetch_add(1, Ordering::Relaxed);
        }));
    }
    for h in hs { h.join().unwrap(); }
    println!("{}", counter.load(Ordering::Relaxed));
}
```

ALWAYS check whether your shared state is a single primitive (`bool`, `u8`-`u64`, `usize`, pointer). If yes, `AtomicX` is the cheapest correct tool. Use `Mutex<T>` only when you need a multi-step transaction or the value is non-trivial.

Source: `https://doc.rust-lang.org/std/sync/atomic/index.html`

---

## AP-3: Trying to send `Rc<T>` across threads

### Bad

```rust
use std::rc::Rc;
use std::thread;

fn main() {
    let data = Rc::new(vec![1, 2, 3]);
    // Compile error: `Rc<Vec<i32>>` cannot be sent between threads safely
    // `the trait `Send` is not implemented for `Rc<Vec<i32>>``
    // thread::spawn(move || println!("{:?}", data));
}
```

### Why it fails

- `Rc<T>` uses **non-atomic** refcount increments. If two threads `clone` an `Rc` concurrently, the refcount would race and either leak memory or cause use-after-free.
- The compiler refuses to compile this because `Rc<T>` has an explicit negative `Send` impl (`impl<T: ?Sized> !Send for Rc<T>`).
- This is **not** a workaround opportunity. It is a design signal: you have shared state crossing thread boundaries, so you need atomic refcount.

### Fix

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3]);
    let d = Arc::clone(&data);
    thread::spawn(move || println!("{:?}", d)).join().unwrap();
}
```

NEVER reach for `unsafe impl Send for Rc<...>`. NEVER convert via raw pointers to "smuggle" the `Rc` across threads. The fix is `Arc`.

Source: `https://doc.rust-lang.org/std/rc/struct.Rc.html`

---

## AP-4: Calling `.drop()` directly

### Bad

```rust
struct Resource;
impl Drop for Resource {
    fn drop(&mut self) { println!("dropping"); }
}

fn main() {
    let r = Resource;
    // r.drop();   // E0040: explicit use of destructor method
}
```

### Why it fails

- `Drop::drop` takes `&mut self`, not `self`. If you could call it directly, the value would still exist afterward and **be dropped again** at end of scope, causing a double drop (use-after-free for heap-owning types).
- The compiler rejects direct calls with **E0040** specifically to prevent this.
- The misconception comes from imagining `drop()` as a "release" operation; in Rust it is the **destructor**, and the language owns the call-site.

### Fix

```rust
struct Resource;
impl Drop for Resource {
    fn drop(&mut self) { println!("dropping"); }
}

fn main() {
    let r = Resource;
    drop(r);   // std::mem::drop, takes the value, ensures single drop
    println!("after drop");
}
```

ALWAYS use `std::mem::drop(value)` (in the prelude as `drop`) for early disposal. NEVER write `.drop()`.

Source: `https://doc.rust-lang.org/std/ops/trait.Drop.html` and `https://doc.rust-lang.org/error_codes/E0040.html`

---

## AP-5: Returning a reference to a function-local value (E0515)

### Bad

```rust
fn make_name() -> &String {     // E0515
    let s = String::from("oops");
    &s
}
```

### Why it fails

- `s` is a local; it goes out of scope at the end of `make_name` and is dropped.
- The returned `&String` would point at freed memory, the textbook dangling reference.
- The compiler emits **E0515: cannot return reference to local variable**.
- This is the most common shape of "I thought I needed a reference but actually I need ownership".

### Fix

```rust
fn make_name() -> String {      // return ownership
    String::from("ok")
}

fn main() {
    let n = make_name();
    println!("{n}");
}
```

If you absolutely need a reference, the data must live somewhere outside this function (a `'static` constant, a caller-provided buffer, a heap allocation behind `Box::leak` for `'static` ref).

NEVER add `'static` to a borrowed return type to force-fit the lifetime. Either return owned or restructure so the data lives where the caller can borrow it.

Source: `https://doc.rust-lang.org/error_codes/E0515.html`

---

## AP-6: Panicking inside `Drop::drop`

### Bad

```rust
struct Critical;

impl Drop for Critical {
    fn drop(&mut self) {
        if some_condition() {
            panic!("cleanup failed");   // BAD
        }
    }
}
# fn some_condition() -> bool { false }
```

### Why it fails

- `Drop::drop` is called during unwinding from a previous panic.
- If `drop` panics while unwinding, this is a **double panic**.
- The runtime cannot meaningfully recover: it **aborts the entire process**, bypassing any further cleanup.
- This turns a recoverable panic into a hard process kill, which is far worse for service stability.

### Fix

```rust
struct Critical;

impl Drop for Critical {
    fn drop(&mut self) {
        if some_condition() {
            // log the problem, do not panic
            eprintln!("cleanup detected a problem; continuing");
        }
    }
}
# fn some_condition() -> bool { false }
```

- Drop implementations should **log or set a flag**, not panic.
- If you must signal a hard failure, do it through a typed channel during normal operation, not in the destructor.
- You can detect "are we already panicking?" via `std::thread::panicking()` if you need different behavior in the unwind path.

Source: `https://doc.rust-lang.org/std/ops/trait.Drop.html`

---

## AP-7: Implementing `Copy` on a heap-owning type

### Bad

```rust
// #[derive(Copy, Clone)]
// struct Owned {
//     data: Vec<u8>,    // Vec<u8> implements Drop, not Copy
// }
```

### Why it fails

- `Copy` requires all fields to be `Copy`. `Vec<T>` owns a heap allocation and implements `Drop` to free it.
- The Rust Reference is explicit: "Copy can only be implemented for types which do not implement Drop, and whose fields are all Copy."
- If the compiler allowed this, an implicit copy would create two `Vec`s pointing at the same heap buffer; dropping both would call `free` twice (double-free, undefined behavior).

### Fix

```rust
#[derive(Clone)]            // Clone only; deep copies the Vec
struct Owned {
    data: Vec<u8>,
}
```

ALWAYS use `Clone` for heap-owning types. `Copy` is for **bit-by-bit duplicable** values only (integers, floats, references, raw pointers, plain old data).

Source: `https://doc.rust-lang.org/reference/special-types-and-traits.html`

---

## AP-8: Holding a `RefCell` borrow across an unrelated method call

### Bad

```rust
use std::cell::RefCell;

struct Cache {
    inner: RefCell<Vec<i32>>,
}

impl Cache {
    fn refresh(&self) {
        let r = self.inner.borrow();
        // ... long body that calls other methods ...
        self.update();         // PANIC if update() also borrows inner
        println!("{}", r[0]);
    }
    fn update(&self) {
        let _w = self.inner.borrow_mut();   // panics: already borrowed
    }
}
```

### Why it fails

- `RefCell` uses **runtime** borrow tracking.
- The borrow guard `r` is alive until the end of `refresh`. Any code path that calls `borrow_mut()` while `r` is alive will panic at runtime.
- This is a class of bug that **the borrow checker cannot prevent** because `RefCell` opts you out of compile-time tracking.

### Fix

```rust
use std::cell::RefCell;

struct Cache {
    inner: RefCell<Vec<i32>>,
}

impl Cache {
    fn refresh(&self) {
        let first = {
            let r = self.inner.borrow();
            r[0]                          // copy out what we need; drop r
        };
        self.update();
        println!("{first}");
    }
    fn update(&self) {
        let _w = self.inner.borrow_mut();
    }
}
```

ALWAYS keep `RefCell` borrows in the **smallest possible scope**. Copy the data out, drop the guard, then call other methods. NEVER hold a guard across an unknown call.

If you find yourself doing this a lot, that is a signal to redesign around `&mut self` or `Cell` (for `Copy` values).

Source: `https://doc.rust-lang.org/std/cell/struct.RefCell.html`
