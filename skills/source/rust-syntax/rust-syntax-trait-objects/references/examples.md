# Examples: working `dyn Trait` patterns

All examples target Rust 1.85+, edition 2024. Every snippet compiles standalone unless noted.

## 1. Heterogeneous collection

The canonical use of `dyn Trait`: storing different concrete types in one `Vec`.

```rust
trait Drawable {
    fn draw(&self);
    fn area(&self) -> f64;
}

struct Circle { radius: f64 }
struct Square { side: f64 }
struct Triangle { base: f64, height: f64 }

impl Drawable for Circle {
    fn draw(&self) { println!("circle r={}", self.radius); }
    fn area(&self) -> f64 { std::f64::consts::PI * self.radius * self.radius }
}
impl Drawable for Square {
    fn draw(&self) { println!("square s={}", self.side); }
    fn area(&self) -> f64 { self.side * self.side }
}
impl Drawable for Triangle {
    fn draw(&self) { println!("triangle b={} h={}", self.base, self.height); }
    fn area(&self) -> f64 { 0.5 * self.base * self.height }
}

fn main() {
    let shapes: Vec<Box<dyn Drawable>> = vec![
        Box::new(Circle { radius: 1.0 }),
        Box::new(Square { side: 2.0 }),
        Box::new(Triangle { base: 3.0, height: 4.0 }),
    ];

    let total: f64 = shapes.iter().map(|s| s.area()).sum();
    println!("total area = {total}");
}
```

## 2. `&dyn Trait` argument: no allocation

Use `&dyn` when the function only borrows.

```rust
fn report(d: &dyn Drawable) {
    d.draw();
    println!("area = {}", d.area());
}

let c = Circle { radius: 1.0 };
report(&c);          // implicit coercion &Circle -> &dyn Drawable
report(&Square { side: 2.0 });
```

## 3. `impl Trait` argument: monomorphized

When each callsite has exactly one concrete type and inlining matters.

```rust
fn report_static(d: impl Drawable) {
    d.draw();
}

report_static(Circle { radius: 1.0 });
report_static(Square { side: 2.0 });
// Compiler generates two specialized copies of report_static. Hot loops inline freely.
```

## 4. Return position : `impl Trait` for one type, `Box<dyn Trait>` for many

```rust
// All branches return the SAME concrete type (the closure type). impl Trait works.
fn make_adder_static(x: i32) -> impl Fn(i32) -> i32 {
    move |y| x + y
}

// Branches return DIFFERENT types. impl Trait would fail (E0308). Use Box<dyn>.
fn make_op(name: &str) -> Box<dyn Fn(i32, i32) -> i32> {
    match name {
        "add" => Box::new(|a, b| a + b),
        "mul" => Box::new(|a, b| a * b),
        _ => Box::new(|_, _| 0),
    }
}
```

## 5. Opt-out non-dispatchable method with `where Self: Sized`

```rust
trait Store {
    fn save(&self, data: &[u8]);                    // dispatchable
    fn load(&self) -> Vec<u8>;                       // dispatchable

    // generic method : NOT dispatched via vtable but callable on concrete types
    fn save_json<T: serde::Serialize>(&self, v: &T)
    where Self: Sized
    {
        let bytes = serde_json::to_vec(v).expect("serialize");
        self.save(&bytes);
    }
}

fn dispatch(s: &dyn Store) {
    s.save(&[1, 2, 3]); // OK : dispatchable
    let _ = s.load();   // OK
    // s.save_json(&"hi"); // ERROR : not callable through &dyn Store
}

fn typed<S: Store>(s: &S) {
    s.save_json(&"hi"); // OK : Self is concrete S, S: Sized
}
```

## 6. Trait upcasting (Rust 1.86+)

Direct implicit coercion from `&dyn Sub` to `&dyn Super`. No `as_super()` helper required.

```rust
trait Animal {
    fn name(&self) -> &str;
}

trait Dog: Animal {
    fn bark(&self);
}

struct Labrador { id: u32 }
impl Animal for Labrador { fn name(&self) -> &str { "Buddy" } }
impl Dog for Labrador { fn bark(&self) { println!("woof from {}", self.id); } }

fn announce(a: &dyn Animal) {
    println!("animal name = {}", a.name());
}

fn use_dog(d: &dyn Dog) {
    d.bark();
    announce(d);              // 1.86+ : implicit upcast &dyn Dog -> &dyn Animal
    let a: &dyn Animal = d;   // explicit form also works
    announce(a);
}

fn main() {
    use_dog(&Labrador { id: 42 });
}
```

Works for `Box`, `Arc`, `Rc`, and raw pointers as well :

```rust
fn into_animal(b: Box<dyn Dog>) -> Box<dyn Animal> { b } // upcast on owned box
```

## 7. Precise capturing in trait definitions (Rust 1.87+)

The `+ use<...>` bound enumerates which generics the returned `impl Trait` captures.

```rust
trait Producer {
    // Captures only 'a and Self, NOT any extra in-scope generic
    fn items<'a>(&'a self) -> impl Iterator<Item = u32> + use<'a, Self>;
}

struct Repo<T: Copy + Into<u32>> { inner: Vec<T> }

impl<T: Copy + Into<u32>> Producer for Repo<T> {
    fn items<'a>(&'a self) -> impl Iterator<Item = u32> + use<'a, Self> {
        self.inner.iter().copied().map(Into::into)
    }
}

fn main() {
    let r = Repo::<u8> { inner: vec![1u8, 2, 3] };
    for x in r.items() { println!("{x}"); }
}
```

Without `+ use<>` in edition 2024, RPITIT captures ALL in-scope generics implicitly, which can over-constrain callers. The `impl_trait_overcaptures` lint flags these and `cargo fix --edition` inserts the bound automatically.

## 8. Pointer shape comparison benchmark hint

The cost of `dyn Trait` is one indirect call per method invocation, no inlining across that call. The cost of `impl Trait` is binary-size growth from monomorphization. Choose based on workload, not preference.

```rust
trait Op { fn apply(&self, x: u64) -> u64; }

struct Add(u64);
impl Op for Add { fn apply(&self, x: u64) -> u64 { x + self.0 } }

// Hot loop, single concrete type : impl Trait wins
fn hot_static<O: Op>(op: &O, xs: &[u64]) -> u64 {
    xs.iter().map(|&x| op.apply(x)).sum()
}

// Hot loop, heterogeneous : dyn Trait is necessary
fn hot_dyn(ops: &[Box<dyn Op>], xs: &[u64]) -> u64 {
    let mut total = 0;
    for (i, &x) in xs.iter().enumerate() {
        total += ops[i % ops.len()].apply(x);
    }
    total
}
```

Inspect generated code with `cargo asm` or `cargo-show-asm` to confirm inlining in the static version and the indirect call in the dynamic version.

## 9. Lifetime-bounded `dyn Trait`

When the trait object borrows from external data, ALWAYS spell the lifetime explicitly.

```rust
trait Provider<'a> {
    fn get(&self) -> &'a str;
}

struct Wrap<'a> { s: &'a str }
impl<'a> Provider<'a> for Wrap<'a> {
    fn get(&self) -> &'a str { self.s }
}

fn print<'a>(p: &(dyn Provider<'a> + 'a)) {
    println!("{}", p.get());
}

fn main() {
    let s = String::from("hello");
    let w = Wrap { s: &s };
    print(&w);
}
```

The `dyn Provider<'a> + 'a` bound makes the trait object's lifetime explicit; relying on default `+ 'static` would force `String::leak()` or similar.

## 10. `Pin<Box<dyn Future>>` for type-erased async tasks

When you must store a heterogeneous collection of futures (different async fns), erase them through `Box<dyn Future>` + `Pin`.

```rust
use std::future::Future;
use std::pin::Pin;

type DynFuture = Pin<Box<dyn Future<Output = u32> + Send + 'static>>;

fn make_future(x: u32) -> DynFuture {
    Box::pin(async move { x * 2 })
}

#[tokio::main]
async fn main() {
    let futs: Vec<DynFuture> = vec![make_future(1), make_future(2), make_future(3)];
    for f in futs {
        let v = f.await;
        println!("{v}");
    }
}
```

This is the standard workaround for async traits / heterogeneous async collections until dyn-compatible AFIT lands.
