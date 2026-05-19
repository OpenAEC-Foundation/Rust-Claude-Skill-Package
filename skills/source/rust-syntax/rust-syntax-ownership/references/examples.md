# Examples: ownership in practice

Complete, compilable examples covering every major scenario in the parent SKILL. Each example is annotated to call out the ownership decisions and the corresponding compiler behaviour.

---

## 1. The classic move

```rust
fn main() {
    let s1 = String::from("hi");
    let s2 = s1;             // ownership of the heap buffer moved from s1 to s2
    // println!("{s1}");     // E0382: borrow of moved value `s1`
    println!("{s2}");        // ok: s2 owns the buffer now
}
```

Why: `String` owns its heap buffer; only one binding can own it at a time.

---

## 2. Copy avoids the move

```rust
fn main() {
    let x: i32 = 5;
    let y = x;               // i32 is Copy; bit-copy, no move
    println!("{x} {y}");     // both valid
}
```

Why: `i32: Copy`. Copy semantics replace move semantics when the type qualifies.

---

## 3. Ownership through function arguments

```rust
fn take(s: String) {
    println!("took {s}");
}

fn main() {
    let owned = String::from("hi");
    take(owned);             // owned moved into `s`
    // println!("{owned}");  // E0382: value moved
}
```

Restoring ownership by returning:

```rust
fn take_and_give_back(s: String) -> String {
    println!("touched {s}");
    s
}

fn main() {
    let mut owned = String::from("hi");
    owned = take_and_give_back(owned);   // ownership round-trip
    println!("{owned}");                  // ok
}
```

Idiomatic alternative when the function only needs to look at the value: borrow it (see [[rust-syntax-borrowing]]).

---

## 4. `#[derive(Copy, Clone)]` requires every field to be `Copy`

Works:

```rust
#[derive(Copy, Clone, Debug)]
struct Point { x: i32, y: i32 }

fn main() {
    let p = Point { x: 1, y: 2 };
    let q = p;                   // Copy: p still valid
    println!("{p:?} {q:?}");
}
```

Fails to compile:

```rust
// #[derive(Copy, Clone)]                     // E0204
// struct WithString { tag: String }
//
// the trait `Copy` cannot be implemented for `WithString`:
// `tag` does not implement `Copy`
```

Why: `String` owns a heap buffer; copying it bit-by-bit would create two owners of the same buffer, leading to a double-free on drop. `Copy` is forbidden.

The fix: derive `Clone` only.

```rust
#[derive(Clone, Debug)]
struct WithString { tag: String }
```

---

## 5. `Copy` and `Drop` are mutually exclusive

```rust
// #[derive(Copy, Clone)]   // E0184 when combined with the Drop impl below
struct Handle(u32);

impl Drop for Handle {
    fn drop(&mut self) { /* release the resource */ }
}
```

Why: if `Handle` were both `Copy` and `Drop`, a single allocation could be freed twice (once for each "copy" going out of scope). The language forbids it (E0184).

Fix: pick one. Resource handles need `Drop` and must therefore NOT be `Copy`.

---

## 6. Calling `drop` (the free function), never `.drop()`

```rust
fn main() {
    let s = String::from("payload");
    // s.drop();         // E0040: explicit use of destructor method
    drop(s);             // free function from the prelude: ok
    // println!("{s}");  // E0382: value moved
}
```

Why: `Drop::drop(&mut self)` is callable only by the compiler. `std::mem::drop` is a free function that takes its argument by value, moves it in, and lets the normal end-of-scope drop run.

Common real-world use: release a lock early.

```rust
use std::sync::Mutex;

fn use_mutex(m: &Mutex<Vec<u8>>) {
    let guard = m.lock().unwrap();
    // ... fast critical section ...
    let len = guard.len();
    drop(guard);                       // release lock before the slow part
    // ... slow non-critical part using `len` ...
}
```

---

## 7. Drop order: locals vs fields

```rust
struct Loud(&'static str);
impl Drop for Loud {
    fn drop(&mut self) { println!("drop {}", self.0); }
}

struct Pair { a: Loud, b: Loud }

fn locals() {
    let _x = Loud("first");
    let _y = Loud("second");
}
// Locals are dropped in REVERSE declaration order:
// drop second
// drop first

fn fields() {
    let _p = Pair { a: Loud("first"), b: Loud("second") };
}
// Fields are dropped in DECLARATION order:
// drop first
// drop second
```

ALWAYS rely on these orderings when designing types with interdependent fields (e.g. a connection that should drop before the buffer it borrowed).

---

## 8. Builder consuming `self`

```rust
pub struct Request {
    method: String,
    url: String,
    headers: Vec<(String, String)>,
}

impl Request {
    pub fn new(url: impl Into<String>) -> Self {
        Self { method: "GET".into(), url: url.into(), headers: vec![] }
    }

    pub fn method(mut self, m: impl Into<String>) -> Self {
        self.method = m.into();
        self
    }

    pub fn header(mut self, k: impl Into<String>, v: impl Into<String>) -> Self {
        self.headers.push((k.into(), v.into()));
        self
    }
}

fn main() {
    let r = Request::new("https://example.com")
        .method("POST")
        .header("accept", "application/json");
    println!("{} {}", r.method, r.url);
}
```

Why: each step takes `mut self` by value, mutates a field, returns `Self`. The chain reads naturally and there is no risk of leaving a half-built `&mut` reference dangling.

---

## 9. `From` and `Into` for a domain conversion

```rust
pub struct Celsius(pub f64);
pub struct Fahrenheit(pub f64);

impl From<Celsius> for Fahrenheit {
    fn from(c: Celsius) -> Self {
        Fahrenheit(c.0 * 9.0 / 5.0 + 32.0)
    }
}

fn main() {
    let f: Fahrenheit = Celsius(100.0).into();   // uses From, via blanket Into
    let g = Fahrenheit::from(Celsius(0.0));
    println!("{} {}", f.0, g.0);
}
```

ALWAYS implement `From`; NEVER implement `Into` directly.

For fallible conversions: implement `TryFrom`, which gives you `TryInto` via the blanket.

---

## 10. `into_inner` consuming the wrapper

```rust
pub struct Wrapper<T> { inner: T }

impl<T> Wrapper<T> {
    pub fn new(x: T) -> Self { Self { inner: x } }
    pub fn into_inner(self) -> T { self.inner }   // by-value receiver consumes self
}

fn main() {
    let w = Wrapper::new(String::from("hi"));
    let s: String = w.into_inner();
    // println!("{:?}", w.inner);  // E0382: w consumed
    println!("{s}");
}
```

Why: returning the inner value by ownership requires consuming the wrapper. Use the `into_*` naming convention from the API Guidelines.

---

## 11. Partial move out of fields

```rust
struct Pair { a: String, b: String }

fn main() {
    let p = Pair { a: "A".into(), b: "B".into() };
    let a = p.a;                  // p.a moved out
    // let whole = p;             // E0382: use of partially moved value
    println!("{}", p.b);          // ok: p.b is still owned by p
    println!("{a}");
}
```

What works after a partial move:

- Individual non-moved fields: `p.b` is usable.
- Drop still runs cleanly: the partially moved struct drops only its remaining fields.

What does NOT work after a partial move:

- Using the struct as a whole: `let q = p;` fails.
- Borrowing the whole struct: `let r = &p;` fails.
- Passing the struct by value: `f(p)` fails.

---

## 12. Cannot move out of `&self` or `&mut self`

```rust
struct Buffer { data: String }

impl Buffer {
    // fn drain(&mut self) -> String {
    //     self.data           // E0507: cannot move out of `self.data` which is behind a mutable reference
    // }

    fn drain(&mut self) -> String {
        std::mem::take(&mut self.data)   // ok: replaces with String::default() ("")
    }
}

fn main() {
    let mut b = Buffer { data: "payload".into() };
    let out = b.drain();
    println!("{out}");              // "payload"
    println!("{}", b.data);         // "" (default)
}
```

ALWAYS use `mem::take` (requires `T: Default`) or `mem::replace` (any `T`) to extract owned data through a mutable reference.

---

## 13. Cannot return a reference to a local

```rust
// fn borrow_local() -> &String {        // E0106: missing lifetime; even with one, fails E0515
//     let s = String::from("hi");
//     &s
// }

fn own_it() -> String {
    String::from("hi")
}
```

Why: `s` is owned by the function and dropped at the end of the function body. A returned reference would dangle. Either return the owned value or let the caller pass in a buffer to fill.

---

## 14. Reusing the binding after move: re-init makes it usable

```rust
fn take(s: String) -> usize { s.len() }

fn main() {
    let mut s = String::from("hi");
    let n = take(s);             // s moved
    // println!("{s}");          // E0382: value moved

    s = String::from("again");   // re-init: now `s` is valid again
    println!("{n} {s}");
}
```

The compiler tracks `s` as initialized / uninitialized through control flow. Re-binding makes it usable again.

---

## 15. Closure captures: move and non-move

```rust
fn non_move_capture() {
    let s = String::from("hi");
    let cl = || println!("{s}");      // captures by reference
    cl();
    println!("{s}");                  // still usable
}

fn move_capture() {
    let s = String::from("hi");
    let cl = move || println!("{s}"); // ownership of s moved into the closure
    cl();
    // println!("{s}");               // E0382: value moved into closure
}
```

Use `move` when sending the closure to another thread (`std::thread::spawn`) or storing it past the source's scope.
