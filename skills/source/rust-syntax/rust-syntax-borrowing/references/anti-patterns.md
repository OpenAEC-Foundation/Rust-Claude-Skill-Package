# Borrowing: Anti-Patterns

Each entry: the bad pattern, why it fails (root cause), and the correct fix. Patterns sourced from official documentation, Clippy lints, and the Rust error code index.

---

## AP-1: Using `.clone()` to "fix" E0502 instead of letting NLL end the borrow

### Bad

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let r = &v[0];
    let cloned = v.clone();      // allocates + copies all elements
    v.push(*r);
    let _ = cloned.len();
}
```

### Why it fails

- The clone allocates a whole new `Vec` just so the borrow checker can "see" both `r` and `v.push(*r)`. Cost: O(n) allocation + memcpy.
- The real problem was that the immutable borrow `r` was still alive at `v.push(*r)`. Non-Lexical Lifetimes (NLL) end a borrow at its **last use**, so reading `*r` once and storing into a `let` ends the borrow naturally.

### Fix

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let first = v[0];            // copy out the i32 (i32: Copy)
    v.push(first);               // OK: no outstanding borrow
}
```

ALWAYS read out the value (for `Copy` types) or restructure scopes before reaching for `.clone()`.

---

## AP-2: Using `RefCell` to "work around" the borrow checker when a scope change would suffice

### Bad

```rust
use std::cell::RefCell;

fn main() {
    let v = RefCell::new(vec![1, 2, 3]);
    let len = v.borrow().len();
    v.borrow_mut().push(len as i32);   // works, but RefCell was unnecessary
}
```

### Why it fails

- `RefCell` adds a runtime borrow counter and the risk of runtime panics.
- This entire program could have used a plain `Vec` with NLL:

### Fix

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let len = v.len();
    v.push(len as i32);
}
```

ALWAYS reach for `RefCell` only when shared ownership (`Rc<RefCell<T>>`) or callback registries genuinely require interior mutability. NEVER use it to skip the lesson the borrow checker is trying to teach.

---

## AP-3: Holding a `RefCell` borrow across a function call that may re-borrow

### Bad

```rust
use std::cell::RefCell;

struct Reg { handlers: RefCell<Vec<Box<dyn Fn(&Reg)>>> }

impl Reg {
    fn fire(&self) {
        for h in self.handlers.borrow().iter() {   // borrow held during iteration
            h(self);                               // handler may call register/fire again -> PANIC
        }
    }
    fn register(&self, h: Box<dyn Fn(&Reg)>) {
        self.handlers.borrow_mut().push(h);        // borrow_mut while borrow alive -> PANIC
    }
}
```

### Why it fails

- The iteration holds a `Ref<'_, Vec<_>>` for the whole loop body. Any handler that calls `register` (which borrows `handlers` mutably) panics: "already borrowed".

### Fix

Drain the borrow before re-entering, or use `try_borrow_mut`:

```rust
use std::cell::RefCell;

struct Reg { handlers: RefCell<Vec<Box<dyn Fn(&Reg)>>> }

impl Reg {
    fn fire(&self) {
        let snapshot: Vec<Box<dyn Fn(&Reg)>> = std::mem::take(&mut *self.handlers.borrow_mut());
        for h in &snapshot { h(self); }
        // restore: re-extend handlers (or accept that new handlers added during fire come later)
        self.handlers.borrow_mut().extend(snapshot);
    }
    fn register(&self, h: Box<dyn Fn(&Reg)>) {
        self.handlers.borrow_mut().push(h);
    }
}
```

ALWAYS shorten `RefCell` borrow lifetimes. NEVER iterate while holding a borrow that handler code can recursively touch.

---

## AP-4: Treating `split_at_mut` as a general split-borrow tool for struct fields

### Bad

```rust
struct Pair { a: String, b: String }

impl Pair {
    fn split_mut(&mut self) -> (&mut String, &mut String) {
        // there is no `split_at_mut` for arbitrary structs.
        // Some users invent `unsafe` here. Don't.
        unsafe { (&mut *(&mut self.a as *mut _), &mut *(&mut self.b as *mut _)) }
    }
}
```

### Why it fails

- The `unsafe` cast is unnecessary and risks UB if the function is ever generalized.
- The compiler already permits disjoint-field borrows when expressed directly.

### Fix

```rust
struct Pair { a: String, b: String }

fn use_pair(p: &mut Pair) {
    let ra = &mut p.a;
    let rb = &mut p.b;       // disjoint paths: compiler permits this
    ra.push('!');
    rb.push('?');
}
```

For slices specifically, use `split_at_mut`. For struct fields, write the borrows directly or use destructuring:

```rust
fn use_pair_destructure(p: &mut Pair) {
    let Pair { a, b } = p;
    a.push('!');
    b.push('?');
}
```

ALWAYS use direct field expressions or pattern destructuring for struct split borrows. NEVER reach for `unsafe` here.

---

## AP-5: Using `Cell<T>` for non-`Copy` types and expecting `.get()` to work

### Bad

```rust
use std::cell::Cell;

fn main() {
    let s = Cell::new(String::from("hello"));
    // let inner = s.get();    // does not compile: String is not Copy
}
```

### Why it fails

- `Cell::get` requires `T: Copy`. For non-`Copy` types the API only provides `replace`, `take`, `swap`, `into_inner`.

### Fix

Either move ownership out, or use `RefCell` if you need references:

```rust
use std::cell::Cell;

fn main() {
    let s = Cell::new(String::from("hello"));
    let owned: String = s.replace(String::new());
    println!("{owned}");
}
```

```rust
use std::cell::RefCell;

fn main() {
    let s = RefCell::new(String::from("hello"));
    let borrowed = s.borrow();         // &String available
    println!("{borrowed}");
}
```

ALWAYS pick `Cell` for `Copy` or swap-only semantics. ALWAYS pick `RefCell` when you need real references to the inner value.

---

## AP-6: Holding `std::sync::MutexGuard` across `.await`

### Bad

```rust
use std::sync::Mutex;
use tokio::time::{sleep, Duration};

async fn bad(m: &Mutex<u32>) {
    let mut g = m.lock().unwrap();
    *g += 1;
    sleep(Duration::from_millis(10)).await;   // guard alive across await
    *g += 1;
}
```

### Why it fails

- The Tokio runtime may move the task to a different worker thread on the next poll. `MutexGuard` is `!Send` precisely because the OS lock must be released on the thread that took it. Compilation fails with the `holding lock across await` clippy lint (`await_holding_lock`).
- Worse: even if the guard were `Send`, holding a blocking lock across `.await` serializes all tasks contending for the same mutex on a small worker pool. Performance collapses.

### Fix

Use `tokio::sync::Mutex` whose `MutexGuard` is `Send`:

```rust
use tokio::sync::Mutex;
use tokio::time::{sleep, Duration};

async fn good(m: &Mutex<u32>) {
    let mut g = m.lock().await;
    *g += 1;
    sleep(Duration::from_millis(10)).await;
    *g += 1;
}
```

Or scope the lock so it does not span `.await`:

```rust
use std::sync::Mutex;
use tokio::time::{sleep, Duration};

async fn good_alt(m: &Mutex<u32>) {
    {
        let mut g = m.lock().unwrap();
        *g += 1;
    }   // guard dropped here
    sleep(Duration::from_millis(10)).await;
    {
        let mut g = m.lock().unwrap();
        *g += 1;
    }
}
```

ALWAYS prefer `tokio::sync::Mutex` in async code. ALWAYS confine `std::sync::Mutex` guards to non-await scopes.

---

## AP-7: Taking `&Vec<T>` or `&String` in function signatures

### Bad

```rust
fn len_v(v: &Vec<i32>) -> usize { v.len() }
fn len_s(s: &String) -> usize { s.len() }
```

### Why it fails

- The caller must own a `Vec<i32>` or `String` to call. Cannot pass a `[i32; 4]`, a `&[i32]` reference, or a `&str`.
- `clippy::ptr_arg` flags this. Loss of flexibility for zero gain.

### Fix

```rust
fn len_v(v: &[i32]) -> usize { v.len() }
fn len_s(s: &str) -> usize { s.len() }
```

ALWAYS take the unsized borrow type (`&[T]`, `&str`, `&Path`, `&dyn Trait`) in function arguments. Owned references like `&Vec<T>` and `&String` are an anti-pattern by language convention.

---

## AP-8: Trying to obtain `(&mut v[0], &mut v[1])` on a `Vec`

### Bad

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let a = &mut v[0];
    let b = &mut v[1];    // E0499: cannot borrow `v` as mutable more than once
    *a += 10;
    *b += 20;
}
```

### Why it fails

- `IndexMut::index_mut(&mut self, _)` borrows the **entire** `Vec`. Two calls take two mutable references to `v`.

### Fix

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let (head, tail) = v.split_at_mut(1);
    head[0] += 10;
    tail[0] += 20;
    println!("{v:?}");
}
```

ALWAYS use `split_at_mut`, `split_first_mut`, `iter_mut`, `chunks_mut`, etc. for disjoint mutable views into a slice.

---

## AP-9: Returning `&mut self.field` and trying to call another `&mut self` method

### Bad

```rust
struct Buf { data: Vec<u8> }

impl Buf {
    fn data_mut(&mut self) -> &mut Vec<u8> { &mut self.data }
    fn touch(&mut self) { self.data.push(0); }
}

fn main() {
    let mut b = Buf { data: vec![] };
    let d = b.data_mut();
    b.touch();             // E0499: cannot borrow `b` as mutable more than once
    d.push(1);
}
```

### Why it fails

- The `data_mut()` method extends the borrow of `b` for the entire lifetime of the returned `&mut Vec<u8>`. Calling `b.touch()` would create a second `&mut b`. NLL cannot save this: `d` is still alive at the `touch` call.

### Fix

Use the returned reference, then go back to the struct:

```rust
fn main() {
    let mut b = Buf { data: vec![] };
    {
        let d = b.data_mut();
        d.push(1);
    }   // borrow ends
    b.touch();
}
```

Or expose disjoint-field accessors if both fields are needed simultaneously.

ALWAYS shorten the lifetime of helper-returned `&mut` borrows before calling another `&mut self` method.

---

## AP-10: Implementing `Send`/`Sync` manually to suppress a non-`Send` warning

### Bad

```rust
struct MyType { r: std::cell::RefCell<u32> }

// SAFETY: I promise this is fine. (It is not.)
unsafe impl Sync for MyType {}
```

### Why it fails

- `RefCell` is `!Sync` for a reason: its runtime borrow counter is not atomic. Two threads calling `borrow_mut` simultaneously race on the counter and may both succeed, yielding two live `&mut T` in violation of the borrow rule. The result is undefined behavior.

### Fix

If you need thread-safe interior mutability, use `Mutex<T>` or `RwLock<T>`:

```rust
struct MyType { r: std::sync::Mutex<u32> }
```

NEVER write `unsafe impl Send` / `unsafe impl Sync` to silence the compiler. Only do so if you have audited the type against the soundness conditions in the Rustonomicon.

---

## AP-11: Confusing `as_ref` / `borrow` / `&` operator

### Bad

```rust
use std::collections::HashMap;

fn main() {
    let mut m: HashMap<String, u32> = HashMap::new();
    m.insert(String::from("k"), 1);

    let k = String::from("k");
    // Author thinks they need &k or k.clone() to look up:
    println!("{:?}", m.get(&k.clone()));   // unnecessary allocation
}
```

### Why it fails

- `HashMap<String, V>::get(&str)` works because `String: Borrow<str>`. There is no need to allocate a new `String` for lookup.

### Fix

```rust
use std::collections::HashMap;

fn main() {
    let mut m: HashMap<String, u32> = HashMap::new();
    m.insert(String::from("k"), 1);

    println!("{:?}", m.get("k"));   // &str lookup via Borrow
}
```

ALWAYS use `&str` (or `&[T]`) for hash-map lookups against `String` (or `Vec<T>`) keys. `Borrow` makes this zero-cost.
