# GAT Working Examples

Every snippet below compiles on Rust 1.85+, edition 2024, without external dependencies unless explicitly noted.

---

## Example 1: WindowsMut (lending iterator over mutable slice windows)

```rust
pub trait LendingIterator {
    type Item<'a> where Self: 'a;
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}

pub struct WindowsMut<'s, T> {
    slice: &'s mut [T],
    size: usize,
    start: usize,
}

impl<'s, T> WindowsMut<'s, T> {
    pub fn new(slice: &'s mut [T], size: usize) -> Self {
        assert!(size > 0, "window size must be > 0");
        Self { slice, size, start: 0 }
    }
}

impl<'s, T> LendingIterator for WindowsMut<'s, T> {
    type Item<'a> = &'a mut [T] where Self: 'a;

    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>> {
        if self.start + self.size > self.slice.len() {
            return None;
        }
        let out = &mut self.slice[self.start..self.start + self.size];
        self.start += 1;
        Some(out)
    }
}

fn main() {
    let mut data = [1u32, 2, 3, 4, 5];
    let mut iter = WindowsMut::new(&mut data, 3);
    while let Some(window) = iter.next() {
        for v in window.iter_mut() { *v *= 10; }
    }
    println!("{data:?}");   // each element multiplied once per overlap
}
```

**Why this needs a GAT**: `Iterator::Item` is a single type per impl. `&mut [T]` would need a `'self` lifetime that simply does not exist on `Iterator`. With `LendingIterator::Item<'a>`, each call gets its own borrow scope.

---

## Example 2: Callback registry parameterised by lifetime

```rust
pub trait Callback {
    type Arg<'a>;
    fn call<'a>(&mut self, arg: Self::Arg<'a>);
}

pub struct LineLogger { lines: u32 }

impl Callback for LineLogger {
    type Arg<'a> = &'a str;
    fn call<'a>(&mut self, arg: Self::Arg<'a>) {
        self.lines += 1;
        println!("[{}] {arg}", self.lines);
    }
}

pub fn dispatch<C: Callback>(cb: &mut C, payload: &str)
where
    // We promise that the payload borrow shape matches the callback's Arg<'_>.
    for<'a> &'a str: Into<C::Arg<'a>>,
{
    cb.call(payload.into());
}

fn main() {
    let mut cb = LineLogger { lines: 0 };
    dispatch(&mut cb, "hello");
    dispatch(&mut cb, "world");
}
```

**Why this needs a GAT**: Each `call` borrows from a buffer with a different lifetime. A regular `type Arg = &'??? str;` cannot name the per-call lifetime; a GAT can.

---

## Example 3: Pointer family (the higher-kinded-type substitute)

```rust
use std::ops::Deref;
use std::rc::Rc;
use std::sync::Arc;

pub trait PointerFamily {
    type Pointer<T>: Deref<Target = T>;
    fn wrap<T>(value: T) -> Self::Pointer<T>;
}

pub struct BoxFamily;
impl PointerFamily for BoxFamily {
    type Pointer<T> = Box<T>;
    fn wrap<T>(value: T) -> Self::Pointer<T> { Box::new(value) }
}

pub struct RcFamily;
impl PointerFamily for RcFamily {
    type Pointer<T> = Rc<T>;
    fn wrap<T>(value: T) -> Self::Pointer<T> { Rc::new(value) }
}

pub struct ArcFamily;
impl PointerFamily for ArcFamily {
    type Pointer<T> = Arc<T>;
    fn wrap<T>(value: T) -> Self::Pointer<T> { Arc::new(value) }
}

pub fn double<F: PointerFamily>(x: i32) -> F::Pointer<i32> {
    F::wrap(x * 2)
}

fn main() {
    let a = double::<BoxFamily>(21);
    let b = double::<RcFamily>(21);
    let c = double::<ArcFamily>(21);
    println!("{} {} {}", *a, *b, *c);
}
```

**Why this needs a GAT**: Without a type GAT we cannot abstract over "the pointer constructor". A regular associated type would have to commit to one pointer per impl, not a family indexed by `T`.

---

## Example 4: `for<'a>` HRTB on a GAT bound

```rust
pub trait LendingIterator {
    type Item<'a> where Self: 'a;
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}

pub fn dump<I>(mut iter: I)
where
    I: LendingIterator,
    for<'a> I::Item<'a>: std::fmt::Debug,
{
    while let Some(item) = iter.next() {
        println!("{item:?}");
    }
}
```

**Why this needs `for<'a>`**: The function signature has no `'a` in scope. The HRTB introduces a universally quantified lifetime so the bound `I::Item<'a>: Debug` can refer to one.

---

## Example 5: GAT with a trait bound on the output

```rust
use std::fmt::Display;

pub trait Display1 {
    type Item<'a>: Display + 'a where Self: 'a;
    fn item<'a>(&'a self) -> Self::Item<'a>;
}

pub struct StaticGreeter { msg: String }
impl Display1 for StaticGreeter {
    type Item<'a> = &'a str where Self: 'a;
    fn item<'a>(&'a self) -> Self::Item<'a> { &self.msg }
}

fn main() {
    let g = StaticGreeter { msg: "hi".into() };
    println!("{}", g.item());
}
```

**Why the `+ 'a` is necessary**: It tells the borrow checker that the produced `Item<'a>` does not outlive `'a`. Without it, the compiler cannot prove the impl-side `&'a str` satisfies the trait's contract for all `'a`.

---

## Example 6: GAT in async-style streaming (avoiding `LendingIterator` name)

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait LendingStream {
    type Item<'a> where Self: 'a;
    fn poll_next<'a>(self: Pin<&'a mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item<'a>>>;
}
```

This is the lending equivalent of `futures::Stream`. Each polled item may borrow from the stream itself for the duration of the borrow `'a`.

**Note**: The standard `futures::Stream` trait is NOT a lending stream. Use this pattern only when you specifically need each polled item to borrow from the stream.

---

## Example 7: Negative example - regular associated type is enough

If the associated type does NOT need to vary per call, a plain associated type is correct:

```rust
pub trait Source {
    type Item;                 // <-- not a GAT, and that is fine
    fn snapshot(&self) -> Self::Item;
}

impl Source for Counter {
    type Item = u32;
    fn snapshot(&self) -> u32 { self.value }
}
# struct Counter { value: u32 }
```

ALWAYS choose the plain associated type unless a per-call lifetime or type parameter is actually needed. Adding `<'a>` "in case it's useful" costs `dyn`-compatibility and forces every downstream user to write HRTBs.

---

## Example 8: Repeating `where Self: 'a` on the impl

```rust
pub trait Borrowed {
    type Slice<'a> where Self: 'a;
    fn as_slice<'a>(&'a self) -> Self::Slice<'a>;
}

pub struct Owned { bytes: Vec<u8> }
impl Borrowed for Owned {
    type Slice<'a> = &'a [u8] where Self: 'a;   // <-- repeat the where verbatim
    fn as_slice<'a>(&'a self) -> Self::Slice<'a> { &self.bytes }
}
```

Forgetting the impl-side `where Self: 'a` is a frequent E0309 cause. The trait definition is not sufficient; every impl must restate it.

---

## Example 9: Type GAT used without `'a` at all

```rust
pub trait Builder {
    type Built<T>;
    fn build<T>(value: T) -> Self::Built<T>;
}

pub struct VecBuilder;
impl Builder for VecBuilder {
    type Built<T> = Vec<T>;
    fn build<T>(value: T) -> Self::Built<T> { vec![value] }
}

fn main() {
    let v: Vec<i32> = VecBuilder::build(42);
    println!("{v:?}");
}
```

Type-only GATs are simpler than lifetime GATs: no `where Self: 'a` requirement, and the impl-side definition does not need a `where` clause unless a trait bound is involved.

---

## Cross-references

- [[rust-syntax-traits]] — regular trait mechanics and associated types
- [[rust-syntax-generics]] — generic parameters in functions and types
- [[rust-syntax-lifetimes]] — lifetime flow, `'_`, elision rules, HRTB
- [[rust-syntax-trait-objects]] — the E0038 dyn-compatibility rules, including the "no GAT" requirement
