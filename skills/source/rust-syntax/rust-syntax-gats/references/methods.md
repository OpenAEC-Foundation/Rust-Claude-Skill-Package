# GAT Syntax Reference (verbatim from official docs)

Authoritative source: https://doc.rust-lang.org/reference/items/associated-items.html and https://blog.rust-lang.org/2022/11/03/Rust-1.65.0/. Quoted material is reproduced under fair-use for instructional purposes.

---

## 1. Generic Associated Type declaration grammar

From the Rust Reference, an associated type item inside a trait body has the form:

```text
type IDENTIFIER GenericParams? ( : TypeParamBounds? )? WhereClause? ( = Type )? ;
```

`GenericParams` accepts lifetime, type, and const parameters. Before Rust 1.65 the `GenericParams` slot was effectively unusable for stable code (gated under the `generic_associated_types` feature). Since 1.65 it is plain stable Rust.

[Source: Rust Reference: associated-items](https://doc.rust-lang.org/reference/items/associated-items.html)

---

## 2. Stabilization quote (Rust 1.65, 2022-11-03)

> "After many, many years, generic associated types have been stabilized! In short, this feature allows you to have generics (type, lifetime, or const) on associated types. Note that we're only scratching the surface here with GATs; for a fuller explanation, see the announcement blog post."

[Source: Rust 1.65 release notes](https://blog.rust-lang.org/2022/11/03/Rust-1.65.0/)

The release notes show the canonical example:

```rust
trait LendingIterator {
    type Item<'a> where Self: 'a;

    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}
```

[Source: Rust 1.65 release notes](https://blog.rust-lang.org/2022/11/03/Rust-1.65.0/)

---

## 3. The three flavours of generic parameter

### 3.1 Lifetime GAT

```rust
trait Trait {
    type Out<'a> where Self: 'a;            // declaration
}

impl Trait for Owner {
    type Out<'a> = &'a Field where Self: 'a; // definition
}
```

Use case: associated type that borrows from `self` or from a method argument, where the borrow lifetime varies per call.

### 3.2 Type GAT

```rust
trait Container {
    type Wrap<T>;                            // declaration
}

impl Container for Bucket {
    type Wrap<T> = Vec<T>;                   // definition (T may be unused on RHS too)
}
```

Use case: family of types indexed by a caller-supplied type parameter. Often used for callback registries, type-level menus, and the "pointer family" pattern.

### 3.3 Const GAT

```rust
trait FixedBuf {
    type Buf<const N: usize>;
}

impl FixedBuf for HostBuf {
    type Buf<const N: usize> = [u8; N];
}
```

Use case: fixed-size buffer family indexed by length. Less common than the lifetime/type forms.

### 3.4 Combined

GATs may carry any mix of lifetime, type, and const parameters:

```rust
trait Mixed {
    type Item<'a, T, const N: usize> where Self: 'a;
}
```

The parameter order MUST be: lifetimes first, then types, then const generics. This is the same ordering rule as on functions and on the trait itself.

---

## 4. Bounds on a GAT output

A GAT may carry trait bounds on its produced type:

```rust
trait Stream {
    type Item<'a>: Display + 'a where Self: 'a;
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}
```

The bound `: Display + 'a` constrains `Self::Item<'a>` itself. Anything that bounds an ordinary associated type works on a GAT, with the extra constraint that the bound must be valid for every choice of the GAT's parameters.

[Source: Rust Reference: associated-items](https://doc.rust-lang.org/reference/items/associated-items.html)

---

## 5. The `where` clause on a GAT

`where` clauses on a GAT are a key part of the design that landed in 1.65. They restrict when the GAT may be used or implemented:

```rust
trait LendingIterator {
    type Item<'a> where Self: 'a;        // <-- crucial
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}
```

The clause `where Self: 'a` reads: "this GAT may only be used in contexts where `Self` outlives `'a`". It is the type-system encoding of the soundness requirement that, if `Self::Item<'a>` borrows from `self`, then `self` must live at least as long as the borrow.

ALWAYS repeat the `where` clause verbatim on both the trait declaration and every impl-side definition. The compiler does NOT infer it.

[Source: Rust 1.65 release notes](https://blog.rust-lang.org/2022/11/03/Rust-1.65.0/)

---

## 6. Use site: project the GAT

To name `Item<'a>` from outside the trait, write `Self::Item<'a>` (inside the trait or its impl) or `<T as Trait>::Item<'a>` (from a generic context):

```rust
fn first_item<I: LendingIterator>(iter: &mut I) -> Option<I::Item<'_>> {
    iter.next()
}
```

The `'_` is anonymous-lifetime sugar for "let the compiler pick".

For fully generic constraints over all lifetimes, use a Higher-Ranked Trait Bound (HRTB):

```rust
fn show<I>(mut iter: I)
where
    I: LendingIterator,
    for<'a> I::Item<'a>: std::fmt::Debug,
{
    while let Some(item) = iter.next() {
        println!("{item:?}");
    }
}
```

`for<'a> I::Item<'a>: Debug` quantifies over every possible `'a`. Without the `for<'a>`, the bound cannot reference `'a` because there is no `'a` parameter in the function signature.

---

## 7. Dyn-compatibility consequence (formal rule)

> "All associated types must have no generic parameters."
> (Restated from the Reference's dyn-compatibility list, item 4: "No associated types with generics.")

[Source: Rust Reference: items/traits](https://doc.rust-lang.org/reference/items/traits.html)

Effect: adding a single GAT to a trait removes `dyn Trait` from the public API. The trait can still be used as a generic bound (`<T: Trait>`) and as `impl Trait`, but NOT as `&dyn Trait` or `Box<dyn Trait>`.

The compiler emits E0038 with the specific reason "the trait has methods with generic type parameters" or "the trait has associated types with generic parameters" depending on the form.

---

## 8. The full `LendingIterator` shape (canonical reference)

```rust
pub trait LendingIterator {
    /// The borrowed item family. Each call to `next` returns a value
    /// of this type at the chosen `'a` borrow lifetime.
    type Item<'a> where Self: 'a;

    /// Yields the next item, borrowing from `self` for `'a`.
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}
```

Notes:
- `'a` on `next` is the SAME `'a` that parameterises `Item<'a>`. There is exactly one borrow scope per call.
- Returning `Option<Self::Item<'a>>` is intentional: a lending iterator still has a "no more items" state.
- This trait is NOT in `std`. The closest community implementations are in the `lending-iterator`, `streaming-iterator`, and `lending-stream` crates.

[Source: Rust 1.65 release notes](https://blog.rust-lang.org/2022/11/03/Rust-1.65.0/)

---

## 9. Cheat-sheet: trait vs impl repetition

| Position | What MUST appear |
|----------|------------------|
| Trait declaration: `type Item<...>` | All generics + all `where` clauses + any bounds |
| Impl definition: `type Item<...> = X` | The SAME generics + the SAME `where` clauses; the RHS must satisfy the trait's bounds |
| Method declaration: `fn m<'a>(&'a mut self) -> Self::Item<'a>` | Lifetime parameter in the method signature |
| Method body: `fn m<'a>(&'a mut self) -> Self::Item<'a> { ... }` | Same signature; body returns a `Self::Item<'a>` |

ALWAYS copy the trait's GAT signature into the impl character-for-character including the `where` clause. Tooling does not auto-fill this and the compiler will reject mismatches.
