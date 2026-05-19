# Memory Model: Working Examples

All examples compile against Rust 1.85+, edition 2024. Code verified against official documentation; references inline.

---

## Example 1: Move semantics in action

```rust
fn takes_ownership(s: String) {
    println!("got: {s}");
} // s dropped here

fn main() {
    let s1 = String::from("hello");
    takes_ownership(s1);
    // println!("{s1}"); // E0382: value borrowed here after move
}
```

What happened: `s1` was moved into `takes_ownership`. The function owns the `String` now and drops it at the end of the function body.

Source: `https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html`

---

## Example 2: Copy vs Clone for owned types

```rust
fn main() {
    // Copy type
    let x: i32 = 5;
    let y = x;            // implicit bit-copy
    println!("x = {x}, y = {y}");   // both valid

    // Non-Copy type: must clone explicitly
    let s1 = String::from("hi");
    let s2 = s1.clone();  // explicit deep copy
    println!("s1 = {s1}, s2 = {s2}");  // both valid

    // Without clone, s1 would be moved
    let s3 = String::from("bye");
    let s4 = s3;
    // println!("{s3}");  // E0382
    println!("s4 = {s4}");
}
```

Source: `https://doc.rust-lang.org/std/marker/trait.Copy.html`

---

## Example 3: Borrowing instead of cloning

```rust
fn word_count(text: &str) -> usize {
    text.split_whitespace().count()
}

fn main() {
    let s = String::from("ownership is not a problem");
    let n = word_count(&s);   // borrow, do not clone
    println!("words: {n}, original still here: {s}");
}
```

Why `&str` not `String`: borrowing is free; cloning a `String` allocates. ALWAYS borrow when the callee only needs to read.

Source: `https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html`

---

## Example 4: Drop runs at end of scope

```rust
struct Resource(&'static str);

impl Drop for Resource {
    fn drop(&mut self) {
        println!("dropping {}", self.0);
    }
}

fn main() {
    let _a = Resource("A");
    let _b = Resource("B");
    println!("end of main");
}
// Prints:
// end of main
// dropping B
// dropping A
```

Local variables are dropped in **reverse declaration order**. `B` was declared after `A`, so `B` drops first.

Source: `https://doc.rust-lang.org/std/ops/trait.Drop.html`

---

## Example 5: Struct field drop order

```rust
struct Inner(&'static str);

impl Drop for Inner {
    fn drop(&mut self) {
        println!("dropping field {}", self.0);
    }
}

struct Outer {
    one: Inner,
    two: Inner,
}

fn main() {
    let _o = Outer { one: Inner("one"), two: Inner("two") };
}
// Prints:
// dropping field one
// dropping field two
```

Struct fields drop in **declaration order** (first to last). Locals drop in reverse declaration order. These two rules together are predictable and stable.

Source: `https://doc.rust-lang.org/reference/destructors.html`

---

## Example 6: Explicit early drop with `std::mem::drop`

```rust
fn main() {
    let s = String::from("scarce resource");
    println!("using: {s}");
    drop(s);              // s is dropped here, not at end of main
    // println!("{s}");   // E0382: value used after drop
    println!("after early drop");
}
```

`drop` is in the prelude. Calling `s.drop()` directly is E0040.

Source: `https://doc.rust-lang.org/std/mem/fn.drop.html`

---

## Example 7: Box for heap allocation

```rust
// Recursive type, only possible behind a pointer
enum List {
    Cons(i32, Box<List>),
    Nil,
}

fn main() {
    let list = List::Cons(1, Box::new(List::Cons(2, Box::new(List::Nil))));
    // Box<T> deallocates the heap memory on drop.
    drop(list);
}
```

A `struct` containing itself must do so through `Box`, `Rc`, or `Arc` because otherwise the type would have infinite size.

Source: `https://doc.rust-lang.org/std/boxed/struct.Box.html`

---

## Example 8: Rc for single-threaded shared ownership

```rust
use std::rc::Rc;

fn main() {
    let data = Rc::new(vec![1, 2, 3]);
    let a = Rc::clone(&data);
    let b = Rc::clone(&data);
    println!("strong count = {}", Rc::strong_count(&data));  // 3
    println!("a[0] = {}, b[1] = {}", a[0], b[1]);
}
```

Both `Rc::clone(&data)` and `data.clone()` are valid. The associated-function form makes "I am cloning the pointer, not the inner Vec" visually explicit.

Source: `https://doc.rust-lang.org/std/rc/struct.Rc.html`

---

## Example 9: Rc is !Send (won't compile)

```rust
use std::rc::Rc;
use std::thread;

fn main() {
    let data = Rc::new(vec![1, 2, 3]);
    // Compile error: `Rc<Vec<i32>>` cannot be sent between threads safely
    // thread::spawn(move || println!("{:?}", data)).join().unwrap();
}
```

This is the compiler protecting you. The fix is `Arc`, not `unsafe`.

Source: `https://doc.rust-lang.org/std/rc/struct.Rc.html`

---

## Example 10: Arc for thread-safe shared ownership

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3]);
    let mut handles = vec![];
    for i in 0..3 {
        let data = Arc::clone(&data);
        handles.push(thread::spawn(move || {
            println!("thread {i}: data[0] = {}", data[0]);
        }));
    }
    for h in handles { h.join().unwrap(); }
}
```

`Arc<T>` is `Send + Sync` when `T: Send + Sync`. Cloning `Arc` is cheap (one atomic increment); cloning the inner `Vec` would deep-copy.

Source: `https://doc.rust-lang.org/std/sync/struct.Arc.html`

---

## Example 11: Arc with interior mutability

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0u64));
    let mut handles = vec![];
    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            let mut n = counter.lock().unwrap();
            *n += 1;
        }));
    }
    for h in handles { h.join().unwrap(); }
    println!("final = {}", *counter.lock().unwrap());  // 10
}
```

`Arc<T>` alone is read-only across threads. To mutate, combine with `Mutex<T>`, `RwLock<T>`, or `AtomicX`.

Source: `https://doc.rust-lang.org/std/sync/struct.Arc.html`

---

## Example 12: AtomicU64 instead of Mutex<u64>

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};
use std::thread;

fn main() {
    let counter = Arc::new(AtomicU64::new(0));
    let mut handles = vec![];
    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            counter.fetch_add(1, Ordering::Relaxed);
        }));
    }
    for h in handles { h.join().unwrap(); }
    println!("final = {}", counter.load(Ordering::Relaxed));  // 10
}
```

This is **measurably faster** than `Arc<Mutex<u64>>` under contention. ALWAYS prefer atomic primitives when the value fits.

Source: `https://doc.rust-lang.org/std/sync/atomic/index.html`

---

## Example 13: Cell for single-threaded copy mutation

```rust
use std::cell::Cell;

struct Counter {
    n: Cell<u32>,
}

impl Counter {
    fn increment(&self) {           // note: &self, not &mut self
        self.n.set(self.n.get() + 1);
    }
}

fn main() {
    let c = Counter { n: Cell::new(0) };
    c.increment();
    c.increment();
    println!("n = {}", c.n.get());  // 2
}
```

`Cell<u32>` lets us mutate through `&self`. No runtime cost; the type just hides the mutation from the borrow checker.

Source: `https://doc.rust-lang.org/std/cell/struct.Cell.html`

---

## Example 14: RefCell with runtime borrow checking

```rust
use std::cell::RefCell;

fn main() {
    let data = RefCell::new(vec![1, 2, 3]);

    {
        let mut w = data.borrow_mut();
        w.push(4);
    } // w dropped, mutable borrow released

    let r = data.borrow();
    println!("{:?}", *r);  // [1, 2, 3, 4]
}
```

The next example shows the runtime panic:

```rust
use std::cell::RefCell;

fn main() {
    let data = RefCell::new(0);
    let _r1 = data.borrow();
    let _r2 = data.borrow_mut();   // PANIC: already borrowed
}
```

Use `try_borrow_mut()` to get a `Result` instead of panicking.

Source: `https://doc.rust-lang.org/std/cell/struct.RefCell.html`

---

## Example 15: NonZeroU32 niche optimization

```rust
use std::mem::size_of;
use std::num::NonZeroU32;

fn main() {
    assert_eq!(size_of::<u32>(), 4);
    assert_eq!(size_of::<Option<u32>>(), 8);          // 4 bytes + padding for tag
    assert_eq!(size_of::<NonZeroU32>(), 4);
    assert_eq!(size_of::<Option<NonZeroU32>>(), 4);   // niche uses the "0" bit pattern
}
```

`size_of::<Option<&T>>() == size_of::<&T>()` for the same reason: references are non-null, so `None` reuses the null bit pattern.

Source: `https://doc.rust-lang.org/std/num/struct.NonZeroU32.html`

---

## Example 16: Drop runs during panic unwind

```rust
struct Guard;

impl Drop for Guard {
    fn drop(&mut self) {
        println!("Guard dropped (cleanup ran)");
    }
}

fn might_panic() {
    let _g = Guard;
    panic!("boom");
} // _g is still dropped on unwind

fn main() {
    let result = std::panic::catch_unwind(|| might_panic());
    println!("caught panic? {}", result.is_err());
}
// Prints:
// Guard dropped (cleanup ran)
// caught panic? true
```

This is the RAII guarantee that makes `MutexGuard`, `File`, and `Box` correct. ALWAYS encode cleanup in `Drop`, never in a separate `close()` that callers must remember.

Source: `https://doc.rust-lang.org/std/ops/trait.Drop.html`

---

## Example 17: Returning a reference to a local fails

```rust
// fn local_ref() -> &String {           // E0515
//     let s = String::from("oops");
//     &s
// } // s dropped here; reference would dangle

fn local_owned() -> String {
    let s = String::from("ok");
    s   // ownership moves to caller
}

fn main() {
    let s = local_owned();
    println!("{s}");
}
```

The fix is **return ownership**, not "extend the lifetime". This is the most common shape of E0515 ("returns a value referencing data owned by the current function").

Source: `https://doc.rust-lang.org/error_codes/E0515.html`
