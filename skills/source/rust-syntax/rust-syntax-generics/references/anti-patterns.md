# Generics : Anti-patterns

Six common mistakes Claude should refuse to emit, with the root cause and the fix. Each anti-pattern is sourced from real GitHub issue patterns and from the Rust API Guidelines (https://rust-lang.github.io/api-guidelines/).

---

## AP-001 : Over-constraining with `T: 'static`

### Bad

```rust
fn store<T: 'static>(value: T) -> Box<T> {
    Box::new(value)
}
```

### Why it fails

`T: 'static` reads "any references inside `T` outlive the program". It locks the API to types that hold no short-lived borrows. Callers cannot pass `&'a str`, `&'a [u8]`, or any owned struct that borrows from a local. The vast majority of `Box::new` callers do not need this restriction.

Beginners reach for `'static` because the compiler suggests it in an error message about a missing lifetime. The suggestion is correct but the **best** fix is rarely `'static` ; it is usually a named lifetime parameter or removing the borrow entirely.

### Fix

Drop the bound. `Box::new` does not require `T: 'static`. The standard library writes it as `fn new(x: T) -> Box<T>` with no bound.

```rust
fn store<T>(value: T) -> Box<T> {
    Box::new(value)
}
```

If you really do need `'static` (e.g., sending the value to another thread that may outlive the caller), then keep it but DOCUMENT WHY in a doc comment.

---

## AP-002 : Explicit `T: Sized` bound

### Bad

```rust
fn print<T: std::fmt::Display + Sized>(value: T) {
    println!("{value}");
}
```

### Why it fails

Every type parameter has an **implicit** `T: Sized` bound. Writing it explicitly is redundant and signals confusion about how the language works. From the Rust Reference (`special-types-and-traits`) : "Type parameters (except `Self` in traits) are `Sized` by default."

Clippy lints this as `clippy::needless_borrow` adjacent warnings ; reviewers will flag it.

### Fix

Drop the redundant bound.

```rust
fn print<T: std::fmt::Display>(value: T) {
    println!("{value}");
}
```

If you genuinely want to accept unsized types like `str` or `[u8]`, write `T: ?Sized`. NEVER write `T: Sized` explicitly.

---

## AP-003 : Repeating the same bound in `struct` AND `impl`

### Bad

```rust
struct Container<T: Clone + Send> {
    items: Vec<T>,
}

impl<T: Clone + Send> Container<T> {
    fn duplicate(&self) -> Vec<T> {
        self.items.clone()
    }
}
```

### Why it fails

Bounds on a `struct` declaration leak into every impl block by becoming **mandatory**: every `impl<T> Container<T>` must repeat them, and every callsite pays the type-system cost regardless of whether the method needs the bound. From the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/future-proofing.html#data-structures-do-not-duplicate-derived-trait-bounds-c-struct-bounds): "Generic data structures should not use trait bounds that can be derived or do not otherwise add semantic value." DRY violation also makes refactoring error-prone: if you change `Clone` to something else, you must update both sites.

### Fix

Put bounds ONLY on impl blocks that actually need them. Leave the `struct` declaration free of bounds whenever possible.

```rust
struct Container<T> {
    items: Vec<T>,
}

impl<T> Container<T> {
    fn new() -> Self { Self { items: Vec::new() } }
    fn push(&mut self, value: T) { self.items.push(value); }
}

impl<T: Clone> Container<T> {
    fn duplicate(&self) -> Vec<T> {
        self.items.clone()
    }
}
```

This is the pattern `HashMap<K, V>` uses : the struct has no bounds, but methods requiring `K: Eq + Hash` only show up on a bounded impl.

---

## AP-004 : Generics where a concrete type would suffice

### Bad

```rust
fn log_message<S: AsRef<str>>(msg: S) {
    println!("[LOG] {}", msg.as_ref());
}
```

### Why it fails

Every distinct caller-type produces a new monomorphized copy. Calling `log_message(String::from("hi"))`, `log_message("hi")`, and `log_message(&Cow::Borrowed("hi"))` from one binary emits three copies of `log_message`. For a function whose hot path is `println!`, this trades compile time and binary size for no measurable runtime benefit.

The `AsRef<str>` bound is appropriate for APIs that go through a fast path on `&str` (zero conversion cost). For a function that already takes a slow path (`println!`, `format!`, allocation), accept `&str` directly.

### Fix

```rust
fn log_message(msg: &str) {
    println!("[LOG] {msg}");
}
```

Callers can write `log_message(&my_string)` or `log_message("hi")`. The deref coercion handles the conversion. One symbol in the binary, no monomorphization cost.

ALWAYS reach for `&str` / `&[u8]` / `&Path` over generic `AsRef<...>` unless (a) the function is a true zero-cost pass-through, or (b) the function is `inline`-able and the caller passes through to other generic code. NEVER use generics in `fn main`, in test harnesses, or in cold paths.

---

## AP-005 : Trying to use unstable generic const expressions

### Bad

```rust
fn pad<const N: usize>(arr: [u8; N]) -> [u8; N + 1] {
    let mut out = [0; N + 1];                    // E0658: generic_const_exprs
    out[..N].copy_from_slice(&arr);
    out
}
```

### Why it fails

Generic const expressions (using `N + 1`, `N * 2`, etc. as const generic argument values) require the `feature(generic_const_exprs)` flag, which is **nightly-only** and **unstable** as of Rust 1.87 (May 2025). Stable Rust accepts const generic parameters in array types only when the value is **exactly** the parameter name, a literal, or a `const` item.

Beginners often write this in stable code after seeing examples from nightly Rust or from the `nalgebra` crate (which uses workarounds via traits + associated constants).

### Fix : workaround with traits

Either compute the size at runtime (`Vec` instead of array) :

```rust
fn pad<const N: usize>(arr: [u8; N]) -> Vec<u8> {
    let mut out = Vec::with_capacity(N + 1);
    out.extend_from_slice(&arr);
    out.push(0);
    out
}
```

Or declare both as separate const params with an explicit relationship enforced by the caller :

```rust
fn pad<const N: usize, const M: usize>(arr: [u8; N]) -> [u8; M] {
    assert_eq!(M, N + 1, "M must equal N + 1");
    let mut out = [0; M];
    out[..N].copy_from_slice(&arr);
    out
}
```

ALWAYS check release-notes/std for stabilization status before suggesting generic const expressions. NEVER emit `[T; N + 1]` patterns in stable code.

---

## AP-006 : Mixing inline and `where`-clause bounds on the same parameter

### Bad

```rust
fn process<T: Display>(value: T)
where
    T: Clone,
{
    println!("{}", value.clone());
}
```

### Why it fails

This style fragments bounds across two locations: the reader must consult both `<T: Display>` and the `where T: Clone` clause to understand the full constraint set on `T`. The compiler accepts this (semantically equivalent to `T: Display + Clone`) but it violates readability conventions in the Rust API Guidelines and is flagged by `rustfmt` in some configurations as ambiguous.

When a third bound is added later, where does it go? Inconsistency leaks into the codebase.

### Fix

Pick ONE style per parameter:

```rust
// Style A : inline (good for ≤ 2 simple bounds)
fn process<T: Display + Clone>(value: T) {
    println!("{}", value.clone());
}

// Style B : where (good for many bounds or associated-type bounds)
fn process<T>(value: T)
where
    T: Display + Clone,
{
    println!("{}", value.clone());
}
```

Decision rule : if the bound set is two or fewer simple traits, use inline. If three or more, or any involves an associated type (`T: Iterator<Item = U>`), switch the whole signature to `where`. ALWAYS keep all bounds for one parameter in one location.
