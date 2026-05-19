# Anti-patterns: ownership mistakes and their root causes

Every entry follows the same structure: the wrong code, the WHY it fails, and the correct fix. These are the patterns that cause the most ownership-related compile errors and code-review comments in real Rust codebases.

---

## 1. `.clone()` to silence the borrow checker

**Wrong:**

```rust
fn longest<'a>(strs: &Vec<String>) -> String {
    let mut best = strs[0].clone();          // clone #1
    for s in strs {
        if s.len() > best.len() {
            best = s.clone();                // clone #2 in a hot loop
        }
    }
    best
}
```

**Why it fails (as design, not as compilation):**

- Every `.clone()` on `String` is a fresh heap allocation plus a memcpy of the buffer.
- Clippy's `clippy::redundant_clone` lint specifically catches the pattern "clone a value that is about to be moved or dropped". It is flagged because the author cloned to "make the borrow checker happy" rather than to express genuine duplicate-ownership intent.

**Right:**

```rust
fn longest(strs: &[String]) -> &str {
    let mut best = strs[0].as_str();
    for s in strs {
        if s.len() > best.len() {
            best = s.as_str();
        }
    }
    best
}
```

ALWAYS borrow first. ALWAYS restructure before cloning. NEVER use `.clone()` as a borrow-checker workaround. See also [Clippy : redundant_clone](https://rust-lang.github.io/rust-clippy/master/index.html#/redundant_clone).

---

## 2. `#[derive(Copy, Clone)]` on a struct containing `String`

**Wrong:**

```rust
#[derive(Copy, Clone)]    // E0204
struct User {
    id: u64,
    name: String,         // String is NOT Copy
}
```

**Compiler:**

```
error[E0204]: the trait `Copy` cannot be implemented for this type
 --> src/lib.rs:1:10
  |
1 | #[derive(Copy, Clone)]
  |          ^^^^
  |
note: this field does not implement `Copy`
 --> src/lib.rs:4:5
  |
4 |     name: String,
  |     ^^^^^^^^^^^^
```

**Why it fails:**

- `Copy` requires **all fields** to be `Copy`.
- `String` owns a heap allocation and is therefore NOT `Copy`. Bit-copying a `String` would create two owners of the same heap buffer, which would double-free on drop. The language forbids it.

**Right:**

```rust
#[derive(Clone)]
struct User {
    id: u64,
    name: String,
}
```

Keep `Clone` for explicit deep copies; drop `Copy`.

---

## 3. Moving out of `&self` (or `&mut self`)

**Wrong:**

```rust
struct Bag { items: Vec<String> }

impl Bag {
    fn drain(&mut self) -> Vec<String> {
        self.items          // E0507: cannot move out of `self.items`
                            // which is behind a mutable reference
    }
}
```

**Why it fails:**

- A mutable reference grants the right to mutate, NOT the right to leave the borrowed memory in an uninitialized state.
- If you moved `self.items` out, the rest of `self` would still need to be valid (the caller still has the `&mut Bag`), but `self.items` would be uninitialized.

**Right (using `mem::take`):**

```rust
use std::mem;

impl Bag {
    fn drain(&mut self) -> Vec<String> {
        mem::take(&mut self.items)   // replaces with Vec::new()
    }
}
```

`mem::take` leaves `T::default()` behind, so the struct remains fully initialised. ALWAYS prefer `mem::take` / `mem::replace` for this pattern. NEVER attempt to move out of `&mut self` directly.

---

## 4. Calling `.drop()` instead of `drop()`

**Wrong:**

```rust
let s = String::from("hi");
s.drop();          // E0040: explicit use of destructor method
```

**Compiler:**

```
error[E0040]: explicit use of destructor method
 --> src/main.rs:2:7
  |
2 |     s.drop();
  |       ^^^^ explicit destructor calls not allowed
  |
help: consider using `drop` function
  |
2 |     drop(s);
  |     ~~~~~ ~
```

**Why it fails:**

- `Drop::drop(&mut self)` is implicitly private at the call site. The compiler reserves the right to call it during scope exit; allowing user calls would let code "drop" a value and then keep using it.

**Right:**

```rust
let s = String::from("hi");
drop(s);           // free function from the prelude
```

`std::mem::drop` takes its argument **by value**, moves it in, and lets the normal end-of-function drop run. After the call, `s` is moved and may not be used.

---

## 5. Returning a reference to a function-local value

**Wrong:**

```rust
fn make() -> &str {            // E0106 (lifetime), but the underlying issue is...
    let s = String::from("hi");
    &s                          // E0515: cannot return reference to local variable `s`
}
```

**Why it fails:**

- `s` is owned by the function frame and dropped when `make` returns.
- A returned `&str` would point at freed memory, which is exactly what Rust prevents at compile time.

**Right (return owned):**

```rust
fn make() -> String {
    String::from("hi")
}
```

**Right (accept a buffer):**

```rust
fn fill(buf: &mut String) {
    buf.push_str("hi");
}
```

**Right (`'static` literal):**

```rust
fn fixed() -> &'static str {
    "hi"             // string literal lives in the binary, `'static` lifetime
}
```

ALWAYS return owned values from functions when the data is constructed locally. NEVER try to wriggle a reference out of a local.

---

## 6. Re-using a moved binding

**Wrong:**

```rust
fn take(s: String) { println!("{s}"); }

fn main() {
    let s = String::from("hi");
    take(s);
    take(s);          // E0382: use of moved value `s`
}
```

**Why it fails:**

- The first `take(s)` moves ownership into the function. After that point, the binding `s` is invalid.
- The compiler tracks the move statically; even if both `take` calls happen unconditionally, the second use is a compile error.

**Right (clone for genuine duplicate ownership):**

```rust
fn main() {
    let s = String::from("hi");
    take(s.clone());
    take(s);          // moves the original (NOT a clone) on the last use
}
```

**Right (borrow if the function only reads):**

```rust
fn show(s: &str) { println!("{s}"); }

fn main() {
    let s = String::from("hi");
    show(&s);
    show(&s);         // both borrows are fine
}
```

ALWAYS prefer the borrow form when the callee does not need ownership.

---

## 7. Implementing `Drop` on a `Copy` type (E0184)

**Wrong:**

```rust
#[derive(Copy, Clone)]
struct Handle(u32);

impl Drop for Handle {        // E0184
    fn drop(&mut self) { /* release */ }
}
```

**Compiler:**

```
error[E0184]: the trait `Copy` may not be implemented for this type;
              the type has a destructor
```

**Why it fails:**

- A type that is `Copy` is duplicated by memcpy. Every "copy" would, on drop, run the destructor on the **same** underlying resource. Double-release.
- `Copy + Drop` is a contradiction the language explicitly forbids.

**Right:**

Resource handles need `Drop`. Drop `Copy`. Keep `Clone` only if duplication is genuinely meaningful (it usually is not for resource handles; in many cases neither `Copy` nor `Clone` is correct).

```rust
struct Handle(u32);

impl Drop for Handle {
    fn drop(&mut self) { /* release */ }
}
```

---

## 8. Partial-move panic: thinking the whole struct is broken

**Wrong understanding:**

```rust
struct Pair { a: String, b: String }
let p = Pair { a: "A".into(), b: "B".into() };
let a = p.a;

// User thinks: "p is moved, I can no longer use anything"
// and starts cloning b prematurely.
```

**Why it's wrong:**

- Rust tracks per-field move state. After `let a = p.a;`, only `p.a` is moved.
- `p.b` is still owned by `p` and still usable as `p.b`.
- The struct as a whole cannot be moved or borrowed, but individual non-moved fields can.

**Right:**

```rust
let p = Pair { a: "A".into(), b: "B".into() };
let a = p.a;
println!("{}", p.b);   // no clone needed
```

When you genuinely need the struct usable as a whole, use `mem::take` instead of a direct move.

---

## 9. Implementing `Into` directly (conflicts with the blanket)

**Wrong:**

```rust
struct Celsius(f64);
struct Fahrenheit(f64);

impl Into<Fahrenheit> for Celsius {       // conflicts with `impl<T, U> Into<U> for T where U: From<T>`
    fn into(self) -> Fahrenheit { Fahrenheit(self.0 * 9.0 / 5.0 + 32.0) }
}
```

**Why it fails:**

- `std::convert::Into` has a blanket impl: `impl<T, U> Into<U> for T where U: From<T>`. Implementing `Into` directly clashes with this blanket as soon as a `From` impl exists, or precludes it from being added later without breaking changes.
- The convention is: define the conversion in `From`, take `Into` for free.

**Right:**

```rust
impl From<Celsius> for Fahrenheit {
    fn from(c: Celsius) -> Self { Fahrenheit(c.0 * 9.0 / 5.0 + 32.0) }
}

// `Into<Fahrenheit> for Celsius` exists automatically via the blanket.
```

ALWAYS implement `From`. NEVER implement `Into` directly.

---

## 10. Builder with `&mut self -> &mut Self` returning a borrow you cannot finish

**Wrong pattern:**

```rust
pub struct Builder { /* ... */ }

impl Builder {
    pub fn add(&mut self, x: i32) -> &mut Self { /* ... */ self }
    pub fn build(self) -> Built { /* consume */ todo!() }
}

let b = Builder::default()
    .add(1)
    .add(2)
    .build();   // error: cannot move out of `*Builder` because it is borrowed
```

**Why it fails:**

- The chain `Builder::default().add(1)` produces a `&mut Builder` borrowed from a temporary.
- Then `.build()` tries to consume `Builder` by value, but the value is behind a mutable reference. E0507.

**Right (consuming `self`):**

```rust
impl Builder {
    pub fn add(mut self, x: i32) -> Self { /* ... */ self }
    pub fn build(self) -> Built { todo!() }
}

let b = Builder::default()
    .add(1)
    .add(2)
    .build();   // ok: each step returns Self by value
```

ALWAYS prefer `mut self -> Self` builders when the chain ends in a consuming `build()`. NEVER mix `&mut self -> &mut Self` chains with a final `self`-consuming step on the same temporary.

---

## 11. Cloning an `Arc<T>` for the inner `T`'s sake

**Wrong understanding:**

```rust
use std::sync::Arc;

let big = Arc::new(huge_dataset());
let copy = big.clone();      // user thinks this deep-copies the dataset
```

**Why it's a misconception:**

- `Arc::clone` (and `Rc::clone`) **only bumps the atomic refcount**. The inner `T` is shared, never duplicated.
- This is the whole point of `Arc`: cheap shared ownership.

**To make intent explicit:**

```rust
let copy = Arc::clone(&big);     // clearly a refcount bump
```

To actually deep-copy the inner `T` (rarely what you want), call `T::clone` explicitly through `(*big).clone()`, but at that point you usually want an owned `T` and `Arc` is the wrong tool.

---

## 12. Forgetting `mem::take` when extracting through `&mut`

This is the inverse of anti-pattern #3: the user knows they cannot move out of `&mut self`, so they `.clone()` to compensate.

**Wrong (unnecessary clone):**

```rust
struct Buffer { data: Vec<u8> }

impl Buffer {
    fn drain(&mut self) -> Vec<u8> {
        let out = self.data.clone();   // allocates a duplicate
        self.data.clear();
        out
    }
}
```

**Why it's wrong:**

- The duplicate allocation is pointless. The original `self.data` is cleared immediately after.

**Right:**

```rust
use std::mem;

impl Buffer {
    fn drain(&mut self) -> Vec<u8> {
        mem::take(&mut self.data)   // zero-copy: hand out the buffer, leave Vec::new() behind
    }
}
```

ALWAYS use `mem::take` to extract an owned value out of a `&mut`-borrowed field when you also want to reset the field to its default.
