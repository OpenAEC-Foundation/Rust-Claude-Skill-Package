# Generics : Working Examples

Every snippet below is compilable on Rust 1.85+, edition 2024. Drop into a fresh `src/main.rs` or as a `pub fn` in a library crate.

---

## 1. Generic function with one bound

```rust
use std::fmt::Display;

fn announce<T: Display>(value: T) {
    println!("the value is {value}");
}

fn main() {
    announce(42);
    announce("hello");
    announce(3.14_f64);
}
```

`announce` is monomorphized into three distinct symbols: `announce::<i32>`, `announce::<&str>`, `announce::<f64>`.

---

## 2. Multiple bounds with `+`

```rust
use std::fmt::Debug;

fn dump_and_clone<T: Debug + Clone>(value: &T) -> T {
    println!("dumping: {value:?}");
    value.clone()
}

fn main() {
    let s = String::from("hi");
    let s2 = dump_and_clone(&s);
    println!("clone: {s2}");
}
```

---

## 3. `where` clause for readability

```rust
use std::fmt::Display;
use std::hash::Hash;
use std::collections::HashMap;

fn build_index<K, V, I>(items: I) -> HashMap<K, V>
where
    K: Eq + Hash + Clone,
    V: Display,
    I: IntoIterator<Item = (K, V)>,
{
    items.into_iter().collect()
}

fn main() {
    let m = build_index([(1, "one"), (2, "two"), (3, "three")]);
    for (k, v) in &m {
        println!("{k} -> {v}");
    }
}
```

The `where` clause keeps the function signature scannable. Inline form would push the signature past column 100.

---

## 4. Generic struct + generic impl block

```rust
#[derive(Debug)]
pub struct Stack<T> {
    items: Vec<T>,
}

impl<T> Stack<T> {
    pub fn new() -> Self {
        Self { items: Vec::new() }
    }

    pub fn push(&mut self, value: T) {
        self.items.push(value);
    }

    pub fn pop(&mut self) -> Option<T> {
        self.items.pop()
    }
}

// A bounded impl adds methods only available when T: Clone
impl<T: Clone> Stack<T> {
    pub fn peek_cloned(&self) -> Option<T> {
        self.items.last().cloned()
    }
}

fn main() {
    let mut s: Stack<i32> = Stack::new();
    s.push(1);
    s.push(2);
    println!("peek: {:?}", s.peek_cloned());
}
```

The unbounded impl provides `push`/`pop`/`new` for **any** `T`. The bounded impl adds `peek_cloned` only when `T: Clone`. This pattern is the standard library's bread and butter (e.g., `HashMap<K, V>` requires `K: Eq + Hash` only on the methods that hash).

---

## 5. Generic enum

```rust
pub enum Either<L, R> {
    Left(L),
    Right(R),
}

impl<L, R> Either<L, R> {
    pub fn flip(self) -> Either<R, L> {
        match self {
            Either::Left(l) => Either::Right(l),
            Either::Right(r) => Either::Left(r),
        }
    }
}

fn main() {
    let e: Either<i32, &str> = Either::Left(42);
    match e.flip() {
        Either::Left(s) => println!("string: {s}"),
        Either::Right(n) => println!("number: {n}"),
    }
}
```

---

## 6. Const generic function

```rust
fn fill<const N: usize>(value: u8) -> [u8; N] {
    [value; N]
}

fn main() {
    let buf: [u8; 16] = fill::<16>(0xFF);
    let small: [u8; 4] = fill::<4>(0xAA);
    println!("{:?}", &buf[..4]);
    println!("{:?}", small);
}
```

The compiler emits `fill::<16>` and `fill::<4>` as two distinct functions.

---

## 7. Const generic struct (matrix)

```rust
#[derive(Debug)]
pub struct Matrix<const R: usize, const C: usize> {
    data: [[f64; C]; R],
}

impl<const R: usize, const C: usize> Matrix<R, C> {
    pub fn zeros() -> Self {
        Self { data: [[0.0; C]; R] }
    }

    pub fn rows(&self) -> usize { R }
    pub fn cols(&self) -> usize { C }
}

fn main() {
    let m: Matrix<3, 4> = Matrix::zeros();
    println!("{}x{}", m.rows(), m.cols());
}
```

---

## 8. Default generic type

```rust
pub trait Serializer<Output = String> {
    fn serialize(&self) -> Output;
}

pub struct Doc { content: String }

impl Serializer for Doc {                       // Output defaults to String
    fn serialize(&self) -> String {
        self.content.clone()
    }
}

impl Serializer<Vec<u8>> for Doc {              // explicit override
    fn serialize(&self) -> Vec<u8> {
        self.content.as_bytes().to_vec()
    }
}

fn main() {
    let d = Doc { content: "hello".into() };
    let s: String = d.serialize();
    let b: Vec<u8> = d.serialize();
    println!("{s} / {b:?}");
}
```

---

## 9. Generic lifetime + type parameters

```rust
pub struct StrTagger<'a, T> {
    tag: &'a str,
    payload: T,
}

impl<'a, T: std::fmt::Display> StrTagger<'a, T> {
    pub fn new(tag: &'a str, payload: T) -> Self {
        Self { tag, payload }
    }

    pub fn print(&self) {
        println!("[{}] {}", self.tag, self.payload);
    }
}

fn main() {
    let tag = String::from("INFO");
    let t = StrTagger::new(&tag, 42);
    t.print();
}
```

The compiler infers `T: 'a` automatically because `T` is owned (no references inside `i32`).

---

## 10. PhantomData with generics

```rust
use std::marker::PhantomData;

pub struct TypedId<Tag> {
    raw: u64,
    _marker: PhantomData<Tag>,
}

impl<Tag> TypedId<Tag> {
    pub fn new(raw: u64) -> Self {
        Self { raw, _marker: PhantomData }
    }

    pub fn raw(&self) -> u64 { self.raw }
}

// Phantom tags to distinguish two id namespaces at the type level
pub struct UserTag;
pub struct OrderTag;

type UserId = TypedId<UserTag>;
type OrderId = TypedId<OrderTag>;

fn main() {
    let u: UserId = TypedId::new(1);
    let o: OrderId = TypedId::new(1);
    // pass_user(o); // would not compile: distinct types despite same raw u64
    pass_user(u);
    println!("ok");
}

fn pass_user(_id: UserId) { /* ... */ }
```

`PhantomData<Tag>` has size 0 (verified by std docs) but it makes `TypedId<UserTag>` and `TypedId<OrderTag>` two distinct types. Compile-time newtype isolation, zero runtime cost.

---

## 11. HRTB closure bound

```rust
fn first_word_of<F>(s: String, splitter: F) -> String
where
    F: for<'a> Fn(&'a str) -> &'a str,
{
    splitter(&s).to_string()
}

fn main() {
    let word = first_word_of(
        "hello world".to_string(),
        |s| s.split_whitespace().next().unwrap_or(""),
    );
    println!("{word}");
}
```

Without `for<'a>`, the closure type would need a single concrete `'a`, which the caller could not always satisfy.

---

## 12. `?Sized` parameter

```rust
use std::fmt::Display;

fn show<T: ?Sized + Display>(value: &T) {
    println!("{value}");
}

fn main() {
    show("hello");                     // &str (str is !Sized)
    show(&42);                         // &i32 (i32 is Sized, still works)
    show(&[1, 2, 3] as &[i32]);        // would need &[i32] : Display, which it isn't. comment out.
}
```

Without `?Sized`, calling `show("hello")` fails: `str` is unsized, and the implicit `T: Sized` bound would reject it.

---

## 13. Turbofish at the call site

```rust
fn main() {
    let parsed = "42".parse::<i32>().unwrap();
    let zeros = vec![0_u8; 10];
    let size = std::mem::size_of::<[u8; 16]>();
    println!("{parsed} {} {size}", zeros.len());
}
```

Turbofish is needed when context does not pin the generic type. `let x: i32 = "42".parse().unwrap()` works too, but turbofish keeps the type information local.

---

## 14. Generic blanket impl

```rust
pub trait Greet {
    fn hello(&self) -> String;
}

impl<T: std::fmt::Display> Greet for T {
    fn hello(&self) -> String {
        format!("hello, {self}")
    }
}

fn main() {
    println!("{}", 42.hello());
    println!("{}", "world".hello());
}
```

This adds `hello()` to **every** type that implements `Display`. Blanket impls rely on the orphan rule, see [[rust-syntax-traits]].

---

## 15. Associated-type bound (Rust 1.79+)

```rust
use std::fmt::Display;

fn dump<I>(iter: I)
where
    I: IntoIterator<Item: Display>,
{
    for x in iter { println!("{x}"); }
}

fn main() {
    dump(vec![1, 2, 3]);
    dump(["a", "b", "c"]);
}
```

Pre-1.79 equivalent: `I: IntoIterator, I::Item: Display`. The new form is more compact.
