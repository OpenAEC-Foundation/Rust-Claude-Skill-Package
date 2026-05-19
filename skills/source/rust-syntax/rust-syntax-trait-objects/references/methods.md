# Methods Reference: trait objects, vtables, and dispatch

This reference enumerates the complete dyn-compatibility rules, the (informational, unstable) vtable layout, and the full surface of `impl Trait` vs `dyn Trait` decisions. Source: Rust Reference (verified 2026-05-19).

## 1. Dyn-compatibility rules (the formal definition)

A trait is dyn-compatible (formerly "object safe") if every rule below holds. If any rule fails, the compiler emits E0038 with the precise reason. Source: `https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility`.

### Rule 1 : supertraits must be dyn-compatible

```rust
trait NotObj { fn foo() -> Self; } // Not dyn-compatible (returns Self)

trait Sub: NotObj {} // ALSO not dyn-compatible because supertrait is not
```

### Rule 2 : `Sized` must not be a supertrait

A trait declaring `: Sized` (explicitly or implicitly via `where Self: Sized` on the trait header) cannot be a trait object.

```rust
trait Bad: Sized { fn foo(&self); } // NOT dyn-compatible
// error[E0038]: the trait `Bad` cannot be made into an object
```

### Rule 3 : no associated constants

```rust
trait Bad {
    const N: usize; // NOT dyn-compatible
    fn foo(&self);
}
```

Associated constants cannot be stored in a vtable since they have a known value at the impl block, not at the trait object.

### Rule 4 : no associated types with generics

```rust
trait Bad {
    type Item<T>; // GAT, NOT dyn-compatible
}
```

Plain associated types (non-generic) ARE allowed but require explicit binding in the trait object type:

```rust
trait Iter { type Item; fn next(&mut self) -> Option<Self::Item>; }

fn take(_: &mut dyn Iter<Item = u32>) {} // OK because Item is bound
fn take(_: &mut dyn Iter) {} // ERROR : Item not specified
```

### Rule 5 : every method must be dispatchable or explicitly non-dispatchable

**Dispatchable** means it can sit in the vtable. Requirements:

a. **No type parameters** on the method (lifetime parameters are fine).

```rust
trait Bad {
    fn foo<T>(&self, x: T); // NOT dispatchable : generic method
}
```

b. **Receiver shape** is one of:

- `&self`
- `&mut self`
- `self: Box<Self>`
- `self: Rc<Self>`
- `self: Arc<Self>`
- `self: Pin<P>` where `P` is one of the above receivers

```rust
trait Ok {
    fn a(&self);
    fn b(&mut self);
    fn c(self: Box<Self>);
    fn d(self: Pin<&mut Self>); // OK
    fn e(self); // NOT dispatchable : self by value
}
```

c. **No `Self` outside the receiver**:

```rust
trait Bad {
    fn clone_me(&self) -> Self; // NOT dispatchable : returns Self
    fn eq(&self, other: Self); // NOT dispatchable : Self by value parameter
}
```

d. **No async fn, no return-position `impl Trait`**:

```rust
trait Bad {
    async fn run(&self); // NOT dispatchable : async fn (returns anonymous Future)
    fn iter(&self) -> impl Iterator<Item = u32>; // NOT dispatchable : RPITIT
}
```

The `trait-variant` crate or manual `Box<dyn Future>` wrappers are the standard workarounds. Stabilization of dyn-compatible AFIT is in flight; verify the current Rust release notes when uncertain.

**Non-dispatchable** means the method is opt-ed out of the vtable via `where Self: Sized`. Such methods are NOT callable through `&dyn Trait` but remain callable on any concrete type that implements the trait.

```rust
trait Mixed {
    fn dispatch_me(&self); // dispatched via vtable

    fn skip_me<T>(&self, x: T) where Self: Sized {
        // not in vtable; OK because of Sized bound
    }
}
```

### Rule 6 : `AsyncFn`, `AsyncFnMut`, `AsyncFnOnce` are not dyn-compatible

These traits returned `impl Future` from a method (after stabilization in 1.85), making them subject to the AFIT/RPITIT non-dispatchability above. Use closures with `Fn() -> impl Future` and wrap into `Pin<Box<dyn Future>>` when type erasure is required.

## 2. Vtable layout (informational, NOT stable ABI)

The Rustonomicon and rustc source describe the layout informally. The compiler reserves the right to change it. Source: `https://doc.rust-lang.org/std/keyword.dyn.html` and rustc code.

```
&dyn Trait or &mut dyn Trait : { data_ptr, vtable_ptr }  // two pointer-words
Box<dyn Trait>               : { data_ptr (heap), vtable_ptr }
Rc<dyn Trait>                : { rc_inner_ptr (heap), vtable_ptr }
Arc<dyn Trait>               : { arc_inner_ptr (heap), vtable_ptr }

Vtable (read-only, in .rodata) :
[ &drop_in_place,
  size_of_value,
  align_of_value,
  &method_0_impl,
  &method_1_impl,
  ... ]
```

Implications:

- Method dispatch is exactly one indirect call : load function pointer from vtable, call it.
- Drop is also indirected through the vtable (`drop_in_place`).
- Size and align are stored so that `Box<dyn Trait>` knows how to free the heap allocation.
- Calling a vtable method is generally NOT inlinable across the indirect call; this is the cost vs `impl Trait`.

## 3. `impl Trait` vs `dyn Trait` decision matrix

| Question | `impl Trait` | `dyn Trait` |
|----------|--------------|-------------|
| Multiple concrete types simultaneously? | NO | YES |
| Heterogeneous collection? | NO | YES |
| Recursive function returning different types per branch? | NO (unless Either/sum-type) | YES |
| Hot-path with one concrete type? | YES | avoid |
| Want method inlining? | YES | NO |
| Want minimal binary size? | NO (monomorphization explosion) | YES |
| Trait has generic methods? | YES (works with impl) | NO (not dyn-compatible) |
| Trait has `-> Self` methods? | YES | NO |
| Cross-crate stable ABI? | NO (template ID) | also NO (vtable not stable) |

## 4. Pointer choice cost summary

| Pointer | Stack cost | Heap cost | Refcount cost | Thread-safe |
|---------|-----------|-----------|---------------|-------------|
| `&dyn T` | 2 words | 0 | 0 | yes (lifetime-bound) |
| `&mut dyn T` | 2 words | 0 | 0 | yes (lifetime-bound, exclusive) |
| `Box<dyn T>` | 1 word | 1 alloc | 0 | yes (Send if T: Send) |
| `Rc<dyn T>` | 1 word | 1 alloc | non-atomic +/- | NO (not Send) |
| `Arc<dyn T>` | 1 word | 1 alloc | atomic +/- | yes (Send+Sync if T: Send+Sync) |

Note: Rc and Arc inner allocations also carry the strong + weak counters. The wide-pointer property (data + vtable) applies to ALL of these in Rust 1.85+.

## 5. Trait upcasting matrix (1.86+)

Direct upcasting works in 1.86+ for these pointer shapes (source: `https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/`):

| From | To | Works in 1.86+ |
|------|----|----------------|
| `&dyn Sub` | `&dyn Super` | YES |
| `&mut dyn Sub` | `&mut dyn Super` | YES |
| `Box<dyn Sub>` | `Box<dyn Super>` | YES |
| `Rc<dyn Sub>` | `Rc<dyn Super>` | YES |
| `Arc<dyn Sub>` | `Arc<dyn Super>` | YES |
| `*const dyn Sub` | `*const dyn Super` | YES |
| `*mut dyn Sub` | `*mut dyn Super` | YES |
| Multi-supertrait chain `Sub -> Mid -> Super` | direct to any ancestor | YES |

The coercion is implicit at coercion sites (let-binding with explicit type, function-argument passing, return position). When elision fails, an explicit `as &dyn Super` cast forces the coercion.

## 6. Precise capturing in trait definitions (1.87+)

Stabilized syntax (source: `https://blog.rust-lang.org/2025/05/15/Rust-1.87.0/`) :

```rust
trait T {
    fn f<'a, X>(&'a self, x: X) -> impl Iterator<Item = u32> + use<'a, X, Self>;
}
```

The `use<>` bound enumerates the generics the returned `impl Trait` captures. Generics omitted from `use<>` are NOT captured, freeing the caller from a usage constraint. Rules:

1. `use<>` (empty) captures nothing : the opaque type is `'static` and uses no caller generics.
2. `use<'a>` captures only the lifetime `'a`.
3. `use<Self>` captures the implementor type; required when the body of the method uses `self`.
4. `use<...>` cannot leave out a generic that the implementation captures via referenced state; rustc enforces this.

Pre-1.87 the syntax was rejected inside trait definitions, only allowed on free functions and inherent impls (since 1.82).

## 7. Variance and lifetime defaulting on `dyn Trait`

| Construct | Variance in `'a` | Variance in `T` |
|-----------|------------------|-----------------|
| `dyn Trait<T> + 'a` | covariant | invariant in trait type parameters |

`dyn Trait` carries an implicit lifetime bound. Defaulting rules:

- In a function signature, the default is the lifetime of the receiver (`&dyn Trait` inside `&'a self` defaults to `dyn Trait + 'a`).
- In a struct, the default is `dyn Trait + 'static` UNLESS the struct has an explicit lifetime parameter usable for inference.
- In a `Box<dyn Trait>`, the default is `Box<dyn Trait + 'static>`. Override with `Box<dyn Trait + 'a>` when the data behind the box is borrowed.

Source: `https://doc.rust-lang.org/reference/lifetime-elision.html#default-trait-object-lifetimes`.

## 8. Compile-time checks the compiler performs

- E0038 : trait is not dyn-compatible. Lists which rule failed.
- E0277 : trait object lifetime bound not satisfied (typically `'static` requirement missed).
- E0759 : argument requires `'static` because the function uses `dyn Trait` without an explicit lifetime.
- E0716 : temporary value dropped while borrowed (common with `&dyn Trait` from a temporary).
