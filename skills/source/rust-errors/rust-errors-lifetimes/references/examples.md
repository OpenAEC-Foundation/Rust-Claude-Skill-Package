# rust-errors-lifetimes: reference: failing-then-fixed examples

Every example is a minimal failing case followed by the verified fix. All code targets Rust 1.85+, edition 2024.

---

## E0106: missing lifetime specifier

### Struct field is a reference

```rust
// FAILS E0106: a reference field needs a lifetime parameter
struct Parser { input: &str }
```

```rust
// CORRECT: declare 'a on the struct, use &'a str
struct Parser<'a> { input: &'a str }
```

### Enum and type alias

```rust
// CORRECT forms
enum Token<'a> { Word(&'a str), Number(u64) }
type StrRef<'a> = &'a str;
```

### Function with two input lifetimes

```rust
// FAILS E0106: two input lifetimes, no &self, elision rule 2 cannot fire
fn longest(a: &str, b: &str) -> &str {
    if a.len() > b.len() { a } else { b }
}
```

```rust
// CORRECT: one named lifetime ties both inputs to the output
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() > b.len() { a } else { b }
}
```

### Method: elision rule 3 fires, no annotation needed

```rust
// CORRECT: &self receiver supplies the output lifetime automatically
impl<'a> Parser<'a> {
    fn first_word(&self) -> &str {
        self.input.split_whitespace().next().unwrap_or("")
    }
}
```

### Anonymous lifetime `'_` to silence the elided-lifetime warning

```rust
// CORRECT: the lifetime is forced; '_ documents "borrowed, elided"
impl<'a> Parser<'a> {
    fn as_token(&self) -> Token<'_> { Token::Word(self.input) }
}
```

---

## Elision-doesn't-fire decision tree

```
Function returns a reference, output lifetime elided?
├─ Exactly one input reference (counting all elided)?
│   └─ YES -> rule 2 assigns it; no annotation needed
├─ Receiver is &self or &mut self?
│   └─ YES -> rule 3 assigns self's lifetime; no annotation needed
└─ Neither: two or more input references, no &self
    └─ E0106. You must:
        ├─ tie inputs+output to one named 'a, OR
        ├─ pick which input the output borrows and name only that, OR
        └─ if the output borrows nothing, return owned (no lifetime at all)
```

If the function returns a reference that borrows from **none** of the inputs, the honest fix is usually to return an owned value, there is no valid lifetime to assign.

---

## E0623 / E0495: unrelated input and output lifetimes

### The defect

```rust
// FAILS: returns &'in_, signature promises &'out, no link between them
fn first<'in_, 'out, T>(x: &'in_ T) -> &'out T { x }
```

### Fix A: outlives bound

```rust
// CORRECT: 'in_ must outlive 'out, so shortening &'in_ to &'out is sound
fn first<'in_: 'out, 'out, T>(x: &'in_ T) -> &'out T { x }
```

### Fix B: unify to one lifetime (preferred)

```rust
// CORRECT: one lifetime, simplest, no outlives bound to read
fn first<'a, T>(x: &'a T) -> &'a T { x }
```

### Realistic E0623: selecting from one of two struct lifetimes

```rust
struct Ctx<'cfg, 'data> {
    config: &'cfg str,
    data: &'data str,
}

// FAILS E0623: return borrows 'data but signature elision picked 'cfg
impl<'cfg, 'data> Ctx<'cfg, 'data> {
    fn data(&self) -> &str { self.data } // elision rule 3 picks the &self lifetime,
                                         // which is neither 'cfg nor 'data directly
}
```

```rust
// CORRECT: name the exact lifetime the return borrows
impl<'cfg, 'data> Ctx<'cfg, 'data> {
    fn data(&self) -> &'data str { self.data }
}
```

### E0495 in closure context: HRTB is the fix

```rust
// FAILS: 'a is fixed by the caller once; cannot accept refs of differing lifetimes
fn run<'a, F: Fn(&'a str) -> usize>(f: F) {
    let local = String::from("x");
    let _ = f(&local);
    let _ = f("literal");
}
```

```rust
// CORRECT: HRTB lets f accept a &str of ANY lifetime
fn run<F: for<'s> Fn(&'s str) -> usize>(f: F) {
    let local = String::from("x");
    let _ = f(&local);
    let _ = f("literal");
}
```

---

## E0700: hidden type captures a lifetime not in bounds

```rust
use std::cell::Cell;
trait Trait<'a> {}
impl<'a, 'b> Trait<'b> for Cell<&'a u32> {}

// FAILS E0700: returns Cell<&'x u32>; bound only mentions 'y
fn foo<'x, 'y>(x: Cell<&'x u32>) -> impl Trait<'y> where 'x: 'y { x }
```

```rust
// CORRECT (classic): add the hidden lifetime as an outlives bound
fn foo<'x, 'y>(x: Cell<&'x u32>) -> impl Trait<'y> + 'x where 'x: 'y { x }
```

```rust
// CORRECT (edition 2024, explicit precise capturing)
fn foo<'x, 'y>(x: Cell<&'x u32>) -> impl Trait<'y> + use<'x, 'y>
where 'x: 'y { x }
```

---

## E0759: RPIT / dyn Trait return implicitly needs 'static

```rust
use std::fmt::Debug;

// FAILS: `impl Debug` return implies a 'static bound, but x is borrowed
fn show(x: &i32) -> impl Debug { x }

// FAILS: Box<dyn Debug> also implies 'static
fn boxed(x: &i32) -> Box<dyn Debug> { Box::new(x) }
```

```rust
// CORRECT: let the return type borrow with '_
fn show(x: &i32) -> impl Debug + '_ { x }
fn boxed(x: &i32) -> Box<dyn Debug + '_> { Box::new(x) }

// CORRECT: equivalent with a named lifetime
fn show2<'a>(x: &'a i32) -> impl Debug + 'a { x }
fn boxed2<'a>(x: &'a i32) -> Box<dyn Debug + 'a> { Box::new(x) }
```

```rust
// CORRECT only when the data genuinely is static, do not force this on callers
fn show_static(x: &'static i32) -> impl Debug + 'static { x }
```

---

## E0515: cannot return reference to local variable

### Return the owned value

```rust
// FAILS E0515: x is dropped at }, &x would dangle
fn make() -> &'static i32 { let x = 0; &x }
```

```rust
// CORRECT: return ownership of the value itself
fn make() -> i32 { let x = 0; x }
```

### Return an owning iterator

```rust
// FAILS E0515: v.iter() borrows v, but v is dropped at }
fn nums<'a>() -> std::slice::Iter<'a, i32> {
    let v = vec![1, 2, 3];
    v.iter()
}
```

```rust
// CORRECT: into_iter() consumes v, the iterator owns the data
fn nums() -> std::vec::IntoIter<i32> {
    let v = vec![1, 2, 3];
    v.into_iter()
}
```

### Caller passes the buffer

```rust
// CORRECT: the caller owns `buf`, the function only borrows it,
// so the returned &str lives exactly as long as the caller's buffer
fn label<'a>(buf: &'a mut String, n: u32) -> &'a str {
    buf.clear();
    buf.push_str("item-");
    buf.push_str(&n.to_string());
    buf.as_str()
}

fn use_it() {
    let mut buf = String::new();
    let s = label(&mut buf, 7);
    println!("{s}");
}
```

---

## Edition 2024 RPIT capture: before and after

### Simple case: `cargo fix --edition` handles it automatically

```rust
// Rust 2021 source: `impl Sized` did NOT capture 'a
fn g<'a>(x: &'a ()) -> impl Sized { *x }
```

```rust
// After `cargo fix --edition`: explicit use<> preserves the 2021 narrow capture
fn g<'a>(x: &'a ()) -> impl Sized + use<> { *x }
```

Under edition 2024 with no `use<>`, `impl Sized` would now capture `'a` (as if `use<'_>`), making the opaque type more constrained, which can break callers that previously relied on the looser type.

### APIT case: `impl_trait_overcaptures` cannot auto-fix this

```rust
// Rust 2021 source with argument-position impl Trait
fn h<'a>(x: &'a (), y: impl Sized) -> impl Sized { (*x, y) }
```

```rust
// Manual fix: name the APIT parameter so it can be listed in use<...>
#![deny(impl_trait_overcaptures)]
fn h<'a, T: Sized>(x: &'a (), y: T) -> impl Sized + use<T> { (*x, y) }
```

The APIT parameter `impl Sized` is anonymous; `use<...>` can only list **named** generics, so the migration requires turning `y: impl Sized` into `y: T` with a named `T`.

### Replacing the old `Captures` trick

```rust
// OLD pre-2024 idiom: the Captures helper trait
pub trait Captures<T: ?Sized> {}
impl<T: ?Sized, U: ?Sized> Captures<T> for U {}

fn old<'a, T>(x: &'a (), y: T) -> impl Sized + Captures<(&'a (), T)> { (x, y) }
```

```rust
// NEW, works on all editions: precise capturing replaces the trick
fn modern<'a, T>(x: &'a (), y: T) -> impl Sized + use<'a, T> { (x, y) }

// Edition 2024 only: the default already captures everything, no bound needed
fn modern_2024<'a, T>(x: &'a (), y: T) -> impl Sized { (x, y) }
```
