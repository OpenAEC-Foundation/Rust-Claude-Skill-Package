# Anti-patterns: trait objects

Real failure modes observed in production Rust code. Each anti-pattern lists the symptom, the root cause, and the fix verified against the Rust Reference and 1.85+ release notes.

## AP-1 : `Box<dyn Trait>` for a single concrete type

**Symptom**: A function returns `Box<dyn Trait>` even though all call sites produce the same concrete type, costing a heap allocation per call.

```rust
// ANTI
fn build_logger() -> Box<dyn std::io::Write> {
    Box::new(std::io::stdout())
}
```

**Root cause**: Habit imported from object-oriented languages where "return an interface" is idiomatic. Rust expresses this with `impl Trait` at near-zero cost.

**Fix**:

```rust
// CORRECT
fn build_logger() -> impl std::io::Write {
    std::io::stdout()
}
```

Use `Box<dyn>` ONLY when different branches return different concrete types or the value must outlive its concrete type's scope.

## AP-2 : Generic method on a trait you want to be dyn-compatible

**Symptom**: E0038 with "the trait `X` cannot be made into an object" when adding a generic method.

```rust
// ANTI
trait Store {
    fn save<T: Serialize>(&self, v: T); // generic method
}

fn dispatch(s: &dyn Store) {} // ERROR : E0038
```

**Root cause**: A vtable has a fixed shape per (Trait, Type) pair. A generic method would need a separate vtable entry per type instantiation, which is impossible.

**Fix A**: Make the method non-dispatchable with `where Self: Sized`:

```rust
trait Store {
    fn save_bytes(&self, b: &[u8]);                    // dispatchable
    fn save<T: Serialize>(&self, v: T) where Self: Sized {
        let b = serde_json::to_vec(&v).unwrap();
        self.save_bytes(&b);
    }
}
```

**Fix B**: Take `&dyn Serialize` or similar at the trait boundary, push the generic-ness to the caller:

```rust
trait Store { fn save(&self, v: &dyn erased_serde::Serialize); }
```

## AP-3 : Pre-1.86 upcasting workaround in 1.86+ code

**Symptom**: Manual `as_animal()` method on every subtrait, cluttering the trait surface.

```rust
// ANTI : pre-1.86 workaround retained
trait Dog: Animal {
    fn bark(&self);
    fn as_animal(&self) -> &dyn Animal;  // dead weight in 1.86+
}
```

**Root cause**: Direct upcasting from `&dyn Sub` to `&dyn Super` was unstable before Rust 1.86. The workaround was an explicit conversion method on each subtrait. Stabilized in 1.86 (`https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/`).

**Fix**: Drop the workaround and use implicit upcasting:

```rust
trait Dog: Animal {
    fn bark(&self);
}

fn use_dog(d: &dyn Dog) {
    let a: &dyn Animal = d; // 1.86+ implicit coercion
}
```

## AP-4 : `dyn Trait` on a hot path

**Symptom**: A microbenchmarked function shows 2x to 5x slowdown vs the same function with `impl Trait`. Profile shows indirect-call hotspot.

```rust
// ANTI : hot loop with vtable indirection
fn sum_apply(op: &dyn Fn(u64) -> u64, xs: &[u64]) -> u64 {
    xs.iter().map(|&x| op(x)).sum()
}
```

**Root cause**: Each call goes through the vtable, blocking the compiler from inlining and from optimization passes like loop unrolling and SIMD vectorization.

**Fix**: Use a generic argument so monomorphization specializes the hot path:

```rust
fn sum_apply<F: Fn(u64) -> u64>(op: F, xs: &[u64]) -> u64 {
    xs.iter().map(|&x| op(x)).sum()
}
```

Reserve `dyn` for genuine heterogeneity or non-hot dispatch.

## AP-5 : `Box<dyn Trait>` where `&dyn Trait` would suffice

**Symptom**: A short-lived callsite allocates and frees a `Box` for every trait-object value.

```rust
// ANTI : Box allocated just to pass to a function that borrows
fn render(d: Box<dyn Drawable>) { d.draw(); }

let c = Circle { radius: 1.0 };
render(Box::new(c));  // unnecessary allocation
```

**Root cause**: Confusion about ownership requirements. Borrowed `&dyn Drawable` works when the callee does not need to outlive the call.

**Fix**:

```rust
fn render(d: &dyn Drawable) { d.draw(); }

let c = Circle { radius: 1.0 };
render(&c);  // no allocation, two stack words
```

## AP-6 : Default `dyn Trait + 'static` causing `'static` infection

**Symptom**: Storing a `Box<dyn Trait>` inside a struct forces all inputs to be `'static`, breaking callers that pass borrowed data.

```rust
// ANTI : implicit 'static bound
struct Holder {
    inner: Box<dyn Drawable>,  // means Box<dyn Drawable + 'static>
}
```

**Root cause**: Default trait-object lifetime in a struct is `'static`. Source: `https://doc.rust-lang.org/reference/lifetime-elision.html#default-trait-object-lifetimes`.

**Fix**: Spell the lifetime explicitly:

```rust
struct Holder<'a> {
    inner: Box<dyn Drawable + 'a>,
}
```

This propagates the borrow into the struct's lifetime and avoids forcing callers to leak or own data.

## AP-7 : `dyn Trait` where `enum` is simpler

**Symptom**: A finite, known set of types is type-erased through `Box<dyn Trait>` although the closed nature is known at compile time.

```rust
// ANTI : closed-world dyn dispatch
let shapes: Vec<Box<dyn Drawable>> = vec![
    Box::new(Circle { radius: 1.0 }),
    Box::new(Square { side: 2.0 }),
    Box::new(Triangle { base: 3.0, height: 4.0 }),
];
```

**Root cause**: When the set of variants is closed and known, an `enum` provides type-erased storage without heap allocation, vtable indirection, or the dyn-compatibility constraints. This is the "sum type" approach.

**Fix**:

```rust
enum Shape { Circle(f64), Square(f64), Triangle(f64, f64) }

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => std::f64::consts::PI * r * r,
            Shape::Square(s) => s * s,
            Shape::Triangle(b, h) => 0.5 * b * h,
        }
    }
}

let shapes: Vec<Shape> = vec![Shape::Circle(1.0), Shape::Square(2.0)];
```

Open-world (plugin systems, user-extensible registries) still warrants `dyn`. Closed-world should always be enum.

## AP-8 : Adding `Self: Sized` to the trait header instead of per-method

**Symptom**: A trait with `: Sized` supertrait cannot be made into a trait object at all.

```rust
// ANTI : whole trait is not dyn-compatible
trait Store: Sized {
    fn save(&self, b: &[u8]);
}

fn dispatch(s: &dyn Store) {} // ERROR : E0038 Rule 2 violated
```

**Root cause**: Putting `Self: Sized` on the trait header (via supertrait) excludes the trait from object construction. The author probably wanted the bound only on a few specific methods.

**Fix**: Move the `Sized` bound to the methods that need it:

```rust
trait Store {
    fn save(&self, b: &[u8]);  // dispatchable

    fn save_typed<T: Serialize>(&self, v: T) where Self: Sized {
        // only callable on concrete types, not via &dyn Store
    }
}
```

## AP-9 : RPITIT capturing implicitly in edition 2024 without `use<>`

**Symptom**: In edition 2024, `impl Trait` in a trait return position captures every in-scope generic, including ones the body does not use. Callers face spurious lifetime constraints.

```rust
// ANTI : edition 2024, no use<> bound
trait Service<Context> {
    fn run(&self) -> impl Future<Output = ()>;
    // Captures Context implicitly. If Context: 'a, the future is 'a-bound.
}
```

**Root cause**: Edition-2024 RPIT lifetime capture rule applies inside traits as of 1.87. The default is to capture everything in scope.

**Fix**: Add an explicit `use<>` bound listing only the generics the body actually captures:

```rust
trait Service<Context> {
    fn run(&self) -> impl Future<Output = ()> + use<Self>;
}
```

The `impl_trait_overcaptures` lint catches these; `cargo fix --edition` inserts the bound automatically.

## AP-10 : Forgetting the wide-pointer cost in tight memory

**Symptom**: A struct contains `Box<dyn Trait>` and grows by an extra pointer compared to a typed `Box<Concrete>`.

**Root cause**: `Box<dyn Trait>` is a fat pointer : data pointer plus vtable pointer. `Box<Concrete>` is a single pointer.

**Fix**: When memory is tight (embedded, cache-pressure-sensitive code) and the trait set is small, prefer an `enum` (closed-world) or a concrete `Box<Concrete>` (single-type case). Use `dyn` only when type erasure is genuinely required.

## AP-11 : Async fn in trait without dyn-compatibility shim

**Symptom**: E0038 about a trait with `async fn` not being dyn-compatible.

```rust
// ANTI
trait Worker {
    async fn run(&self); // AFIT, NOT dyn-compatible
}

fn dispatch(w: &dyn Worker) {} // ERROR
```

**Root cause**: AFIT (stabilized in 1.75) returns an anonymous Future per impl. The Future's type differs per impl, so no fixed vtable entry can describe it.

**Fix A**: Use the `trait-variant` crate to generate a dyn-compatible variant.

**Fix B**: Manually type-erase the future:

```rust
use std::future::Future;
use std::pin::Pin;

trait Worker {
    fn run(&self) -> Pin<Box<dyn Future<Output = ()> + Send + '_>>;
}
```

This is verbose but dyn-compatible. Track Rust release notes for native dyn-compatible AFIT.
