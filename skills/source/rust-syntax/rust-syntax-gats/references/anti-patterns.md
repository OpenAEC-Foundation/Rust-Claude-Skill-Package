# GAT Anti-Patterns

Each entry: the mistake, what fails, WHY, and the correct fix.

---

## AP-1: Using a GAT when a plain associated type would do

**Mistake**:

```rust
pub trait Source {
    type Item<'a>;                       // 'a never used meaningfully
    fn snapshot<'a>(&'a self) -> Self::Item<'a>;
}

impl Source for Counter {
    type Item<'a> = u32;                  // 'a unused on RHS
    fn snapshot<'a>(&'a self) -> Self::Item<'a> { self.value }
}
# struct Counter { value: u32 }
```

**What fails**: Code compiles, but the trait is now NOT `dyn`-compatible (E0038 the moment a caller writes `&dyn Source`) and every user must write HRTBs for trivial bounds (`for<'a> T::Item<'a>: Eq`).

**WHY**: Generic parameters on associated types remove dyn-compatibility per the Reference's dyn-compatibility rule "no associated types with generics". Every downstream consequence flows from that.

**Fix**:

```rust
pub trait Source {
    type Item;
    fn snapshot(&self) -> Self::Item;
}
```

ALWAYS start with a plain associated type. Promote to a GAT ONLY when the type genuinely must vary per call.

---

## AP-2: Forgetting `where Self: 'a` on a lifetime GAT

**Mistake**:

```rust
pub trait Lend {
    type Item<'a>;                                  // missing where clause
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}

pub struct Owner { data: Vec<u8> }
impl Lend for Owner {
    type Item<'a> = &'a [u8];                       // tries to borrow from self
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>> {
        Some(&self.data)
    }
}
```

**What fails**: E0309 "the parameter type `Self` may not live long enough" on the impl-side `type Item<'a> = &'a [u8]`.

**WHY**: `&'a [u8]` is only sound when `Self` outlives `'a`. Without `where Self: 'a`, the borrow checker cannot prove that. The compiler typically emits a "help" suggesting the exact fix.

**Fix**:

```rust
pub trait Lend {
    type Item<'a> where Self: 'a;
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}

impl Lend for Owner {
    type Item<'a> = &'a [u8] where Self: 'a;        // repeat verbatim
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>> { Some(&self.data) }
}
```

ALWAYS add `where Self: 'a` to a lifetime GAT that borrows from `self`. NEVER omit it on the impl: the trait clause does not propagate automatically.

---

## AP-3: Trying to use a GAT-bearing trait as `dyn Trait`

**Mistake**:

```rust
pub trait Lend {
    type Item<'a> where Self: 'a;
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}

fn consume(_iter: &mut dyn Lend) {}     // E0038
```

**What fails**: E0038 "the trait `Lend` is not dyn compatible ... it has associated types with generic parameters".

**WHY**: A `dyn` object has a vtable whose entries are concrete types. A type family `Item<'a>` cannot be represented as a single vtable slot, because the lifetime is chosen at the call site.

**Fix options**:

1. **Use generics instead of `dyn`**:
   ```rust
   fn consume<I: Lend>(iter: &mut I) { /* ... */ }
   ```
2. **Erase the lifetime by owning the item**:
   ```rust
   pub trait OwnedLend {
       fn next_owned(&mut self) -> Option<Vec<u8>>;
   }
   // implement OwnedLend by cloning whatever your GAT trait produces
   ```
3. **Manual `dyn` substitute with closures**: expose a `fn for_each(&mut self, f: &mut dyn FnMut(&[u8]))` that internally drives the GAT and passes each borrowed item to `f`.

ALWAYS pick option 1 (generics) when polymorphism happens at compile time. Reserve options 2 and 3 for genuine type-erasure needs.

---

## AP-4: Hiding a GAT behind an opaque return type (`impl Trait`)

**Mistake**:

```rust
trait Source {
    fn items(&mut self) -> impl Iterator<Item = &'_ [u8]>;
}
```

This "feels" like a GAT alternative but it is NOT. RPIT (return-position `impl Trait`) cannot capture a lifetime that borrows from `self` AND be used through `Iterator` together with stateful borrowing across calls.

**What fails**: For one-shot iterators it works, but you cannot iterate multiple times with different lifetimes from the same instance. Trying often produces "lifetime may not live long enough" or "cannot borrow `*self` as mutable more than once".

**WHY**: RPIT hides a single concrete type behind `impl Trait`. A GAT exposes a family indexed by `'a`. They solve different problems.

**Fix**: Use a real GAT when you need per-call borrowing:

```rust
trait Source {
    type Items<'a> where Self: 'a;
    fn items<'a>(&'a mut self) -> Self::Items<'a>;
}
```

ALWAYS use a GAT when the caller needs to choose the borrow lifetime. Use `impl Trait` for "I want to hide my concrete return type" and nothing more.

---

## AP-5: Reaching for `frunk`, `fp-rust`, or hand-rolled HKT emulation

**Mistake**:

```rust
// Pulling in a crate that emulates higher-kinded types via type-level wizardry
use frunk::hlist::*;
// ... 200 lines of HList machinery to express "family of pointer types"
```

**What fails**: Works, but is hostile to read and maintain. Most consumers of your code will not understand it.

**WHY**: Before Rust 1.65 the standard workaround was to encode HKT via traits with type-level "type constructors". This is now obsolete. GATs solve the same problem with first-class language support.

**Fix**:

```rust
pub trait PointerFamily {
    type Pointer<T>: std::ops::Deref<Target = T>;
    fn wrap<T>(t: T) -> Self::Pointer<T>;
}
```

ALWAYS use a type GAT for the "pointer family" or "container family" pattern. NEVER pull in HKT-emulation crates for new code on edition 2024.

---

## AP-6: Mixing GAT and non-GAT associated types under the same name

**Mistake**: Refactoring a trait from non-GAT to GAT but leaving some impls on the old shape:

```rust
pub trait Source {
    type Item<'a> where Self: 'a;        // refactored to GAT
    fn item<'a>(&'a self) -> Self::Item<'a>;
}

impl Source for Old {
    type Item = u32;                     // forgot to update; will not compile
    fn item<'a>(&'a self) -> Self::Item<'a> { 0 }
}
# struct Old;
```

**What fails**: E0658 / E0407 depending on the precise mismatch. The impl-side associated type signature must match the trait.

**WHY**: The trait now requires `type Item<'a> where Self: 'a`. An impl providing `type Item;` has a different shape and is rejected.

**Fix**: Update every impl to repeat the GAT signature:

```rust
impl Source for Old {
    type Item<'a> = u32 where Self: 'a;
    fn item<'a>(&'a self) -> Self::Item<'a> { 0 }
}
```

ALWAYS refactor ALL impls in lockstep with the trait. NEVER leave half the impls on the old shape; the trait will not compile until every impl matches.

---

## AP-7: Using `Self::Item<'static>` as a "default" lifetime in bounds

**Mistake**:

```rust
fn dump<I: LendingIterator>(_: I)
where
    I::Item<'static>: std::fmt::Debug,    // tries to dodge HRTB
{}
```

**What fails**: Most concrete impls do NOT satisfy `I::Item<'static>: Debug`, because `Item<'a>` is typically `&'a T` which is `'static` only when `T: 'static` AND the borrow source is `'static`.

**WHY**: `'static` is a specific lifetime, not a default or wildcard. The HRTB `for<'a>` is the correct way to quantify over all lifetimes.

**Fix**:

```rust
fn dump<I: LendingIterator>(_: I)
where
    for<'a> I::Item<'a>: std::fmt::Debug,
{}
```

ALWAYS use `for<'a>` to bound a GAT across all lifetimes. NEVER substitute `'static`: it is a real, narrow constraint, not a placeholder.

---

## AP-8: Putting `where Self: 'a` only on the trait, not the impl

**Mistake**:

```rust
pub trait Lend {
    type Item<'a> where Self: 'a;
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}

impl Lend for Owner {
    type Item<'a> = &'a [u8];               // <-- forgot the where clause
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>> { Some(&self.data) }
}
# struct Owner { data: Vec<u8> }
```

**What fails**: E0276 "impl has stricter requirements than trait" OR E0309 "Self may not live long enough" depending on the precise context.

**WHY**: The impl-side definition is a separate statement and must restate every `where` clause from the trait. The compiler does not propagate them.

**Fix**: Repeat the clause:

```rust
impl Lend for Owner {
    type Item<'a> = &'a [u8] where Self: 'a;
    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>> { Some(&self.data) }
}
```

ALWAYS copy the trait's GAT signature into the impl character-for-character. The compiler treats them as two independent declarations that must agree.

---

## AP-9: Implementing both `Iterator` and `LendingIterator` and assuming combinators interoperate

**Mistake**: Implementing both traits on a type to "have the best of both worlds":

```rust
impl Iterator for Mine { /* ... */ }
impl LendingIterator for Mine { /* ... */ }
```

Then calling `mine.map(|x| ...).collect::<Vec<_>>()` and expecting the lending shape to flow through.

**What fails**: `Iterator::map` consumes the iterator and returns a new `Iterator`. The lending shape is lost the moment you cross into the `Iterator` ecosystem. No std combinator is generic over both.

**WHY**: `LendingIterator` is a strict superset in capability but a strict subset in interop. Its `Item<'a>` cannot be coerced into `Iterator::Item` without consuming the borrow.

**Fix**: Pick ONE trait per type. Use `LendingIterator` when callers need each item to borrow from the source; otherwise use plain `Iterator`. To get `Iterator` combinators on a lending iterator, clone or copy each item explicitly:

```rust
pub struct Cloned<L: LendingIterator>(L);

impl<L> Iterator for Cloned<L>
where
    L: LendingIterator,
    for<'a> L::Item<'a>: Clone,
{
    type Item = ??;     // requires turning Item<'a> into an owned type; usually impossible generically
    fn next(&mut self) -> Option<Self::Item> { todo!() }
}
```

In practice the bridge requires either an explicit owned item type per concrete impl, or a crate like `lending-iterator` that supplies its own combinator set.

ALWAYS commit to a single iterator trait per type. NEVER assume std combinators bridge the two.

---

## Cross-references

- [[rust-syntax-traits]] — trait mechanics; sealed traits; orphan rule
- [[rust-syntax-trait-objects]] — full E0038 dyn-compatibility rule list
- [[rust-syntax-lifetimes]] — `'static`, `'_`, HRTB, elision
- [[rust-errors-trait-bounds]] — E0276, E0309, E0277 root causes
