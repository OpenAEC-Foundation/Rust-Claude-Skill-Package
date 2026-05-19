# Trait Bound Errors: Worked Examples

Every example is a complete program. Targets Rust 1.85+, edition 2024. Each pair shows the rejected version commented out and the accepted fix.

## E0277: Generic Missing a Bound

```rust
// edition 2024
trait Greet {
    fn hello(&self) -> String;
}

struct Robot;
impl Greet for Robot {
    fn hello(&self) -> String { "beep".to_string() }
}

// REJECTED: body calls g.hello() but G has no bound
// fn announce<G>(g: G) {
//     println!("{}", g.hello()); // E0277: `G: Greet` is not satisfied
// }

// ACCEPTED: the signature declares the requirement the body needs
fn announce<G: Greet>(g: G) {
    println!("{}", g.hello());
}

fn main() {
    announce(Robot);
}
```

## E0277: Derive the Missing Trait

```rust
// REJECTED: Point is printed with {:?} but does not implement Debug
// struct Point { x: i32, y: i32 }
// fn main() {
//     let p = Point { x: 1, y: 2 };
//     println!("{:?}", p); // E0277: `Point: Debug` is not satisfied
// }

// ACCEPTED: derive supplies the Debug impl
#[derive(Debug)]
struct Point { x: i32, y: i32 }

fn main() {
    let p = Point { x: 1, y: 2 };
    println!("{:?}", p);
}
```

## E0277: Newtype Wrapper for a Foreign Type

The orphan rule forbids `impl ForeignTrait for ForeignType`. Wrap the foreign type in a local struct.

```rust
use std::fmt;

// We cannot write `impl fmt::Display for Vec<i32>` (both are foreign).
// REJECTED: impl fmt::Display for Vec<i32> { ... } // orphan-rule error

// ACCEPTED: a local newtype we own, so we may impl Display on it
struct IntList(Vec<i32>);

impl fmt::Display for IntList {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        let parts: Vec<String> = self.0.iter().map(|n| n.to_string()).collect();
        write!(f, "[{}]", parts.join(", "))
    }
}

fn main() {
    let list = IntList(vec![1, 2, 3]);
    println!("{}", list); // [1, 2, 3]
}
```

## E0277: Blanket Impl Prerequisite

```rust
use std::fmt;

struct Temperature(f64);

// REJECTED: ToString is not implemented for Temperature
// fn label(t: Temperature) -> String {
//     t.to_string() // E0277: `Temperature: ToString` is not satisfied
// }

// ACCEPTED: ToString has a blanket impl `impl<T: Display> ToString for T`.
// Implementing Display satisfies the blanket impl, so ToString appears.
impl fmt::Display for Temperature {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{} degrees", self.0)
    }
}

fn label(t: Temperature) -> String {
    t.to_string() // works: ToString came from the blanket impl
}

fn main() {
    println!("{}", label(Temperature(21.5)));
}
```

## E0599: Trait Not in Scope

```rust
// REJECTED: Write defines write_all and flush, but it is not imported
// fn dump(buf: &mut Vec<u8>) -> std::io::Result<()> {
//     buf.write_all(b"hello") // E0599: no method named `write_all`
// }

// ACCEPTED: bringing the trait into scope makes its methods callable
use std::io::Write;

fn dump(buf: &mut Vec<u8>) -> std::io::Result<()> {
    buf.write_all(b"hello")?;
    buf.flush()
}

fn main() -> std::io::Result<()> {
    let mut buf = Vec::new();
    dump(&mut buf)?;
    Ok(())
}
```

## E0599: Method Needs &mut self

```rust
fn main() {
    // REJECTED: push takes &mut self, but `v` is not mutable
    // let v = vec![1, 2];
    // v.push(3); // E0599-adjacent: cannot borrow `v` as mutable

    // ACCEPTED: declare the binding as mut
    let mut v = vec![1, 2];
    v.push(3);
    println!("{:?}", v); // [1, 2, 3]
}
```

## E0220: Wrong Associated Type Name

```rust
trait Container {
    type Item; // the trait declares `Item`, nothing else
    fn get(&self) -> Self::Item;
}

struct OneInt;
impl Container for OneInt {
    type Item = i32;
    fn get(&self) -> i32 { 42 }
}

// REJECTED: `Element` is not an associated type of Container
// fn first<C: Container<Element = i32>>(c: C) -> i32 { c.get() } // E0220

// ACCEPTED: use the exact declared name `Item`
fn first<C: Container<Item = i32>>(c: C) -> i32 {
    c.get()
}

fn main() {
    println!("{}", first(OneInt));
}
```

## E0220: Associated Type Used but Not Declared

```rust
// REJECTED: Self::Output is referenced but never declared
// trait Transform {
//     type Input;
//     fn apply(&self, x: Self::Input) -> Self::Output; // E0220: `Output` not found
// }

// ACCEPTED: declare every associated type before referencing it
trait Transform {
    type Input;
    type Output;
    fn apply(&self, x: Self::Input) -> Self::Output;
}

struct Doubler;
impl Transform for Doubler {
    type Input = i32;
    type Output = i32;
    fn apply(&self, x: i32) -> i32 { x * 2 }
}

fn main() {
    println!("{}", Doubler.apply(21));
}
```

## E0308: Heterogeneous Collection Needs a Trait Object

```rust
trait Shape {
    fn area(&self) -> f64;
}

struct Circle { r: f64 }
struct Rect { w: f64, h: f64 }

impl Shape for Circle {
    fn area(&self) -> f64 { std::f64::consts::PI * self.r * self.r }
}
impl Shape for Rect {
    fn area(&self) -> f64 { self.w * self.h }
}

fn main() {
    // REJECTED: an array needs one element type; Circle != Rect
    // let shapes = [Circle { r: 1.0 }, Rect { w: 2.0, h: 3.0 }]; // E0308

    // ACCEPTED: erase the concrete types behind a trait object
    let shapes: Vec<Box<dyn Shape>> = vec![
        Box::new(Circle { r: 1.0 }),
        Box::new(Rect { w: 2.0, h: 3.0 }),
    ];
    let total: f64 = shapes.iter().map(|s| s.area()).sum();
    println!("{total:.2}");
}
```

## E0308: impl Trait Return Unification

```rust
// REJECTED: the two branches return different concrete iterator types
// fn pick(flag: bool) -> impl Iterator<Item = i32> {
//     if flag {
//         (0..3).into_iter()        // type A
//     } else {
//         vec![9].into_iter()       // type B  → E0308
//     }
// }

// ACCEPTED: box the iterator so both branches share `Box<dyn Iterator>`
fn pick(flag: bool) -> Box<dyn Iterator<Item = i32>> {
    if flag {
        Box::new(0..3)
    } else {
        Box::new(vec![9].into_iter())
    }
}

fn main() {
    let collected: Vec<i32> = pick(true).collect();
    println!("{collected:?}");
}
```

## E0282: Inference Has No Anchor

```rust
fn main() {
    // REJECTED: nothing pins the element type of the Vec
    // let v = Vec::new(); // E0282: type annotations needed

    // ACCEPTED option 1: annotate the binding
    let v: Vec<i32> = Vec::new();
    println!("{}", v.len());

    // ACCEPTED option 2: turbofish on the constructor
    let w = Vec::<i32>::new();
    println!("{}", w.len());

    // ACCEPTED option 3: turbofish on collect
    let squares = (1..5).map(|n| n * n).collect::<Vec<i32>>();
    println!("{squares:?}");

    // ACCEPTED option 4: a later use pins the type, no annotation needed
    let mut later = Vec::new();
    later.push(7i32); // inference now knows T = i32
    println!("{later:?}");
}
```

## E0282: Fully-Qualified Syntax for Ambiguity

```rust
trait Source { fn value() -> i32; }
trait Backup { fn value() -> i32; }

struct Store;
impl Source for Store { fn value() -> i32 { 1 } }
impl Backup for Store { fn value() -> i32 { 2 } }

fn main() {
    // REJECTED: which `value` is meant? ambiguity
    // let n = Store::value(); // ambiguity error

    // ACCEPTED: fully-qualified syntax names the trait
    let primary = <Store as Source>::value();
    let fallback = <Store as Backup>::value();
    println!("{primary} {fallback}"); // 1 2
}
```
