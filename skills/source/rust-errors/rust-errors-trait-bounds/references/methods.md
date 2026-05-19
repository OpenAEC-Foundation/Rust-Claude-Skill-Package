# Trait Bound Errors: Complete Reference

All message text verified against the official rustc error index and the Rust 1.84.0 release notes. Targets Rust 1.85+, edition 2024.

## E0277: The Trait Bound Is Not Satisfied

### Message shape

```
error[E0277]: the trait bound `i32: Foo` is not satisfied
  --> src/main.rs:N:C
   |
N  |     some_func(5i32);
   |     --------- ^^^^ the trait `Foo` is not implemented for `i32`
   |     |
   |     required by a bound introduced by this call
```

### Root cause

A type was used in a position that requires a trait, and that type does not satisfy the trait. Rust checks the SIGNATURE of the called function only, so the signature must already declare every requirement that any caller could trigger.

### All fix variants

1. **Add the bound to the generic.** If `T` is a generic parameter and the body uses a method of `Trait`, declare `T: Trait` in the angle brackets or a `where` clause. This is the fix when the body genuinely needs the capability.

   ```rust
   fn use_it<T: Clone>(x: &T) -> T { x.clone() }
   // or
   fn use_it<T>(x: &T) -> T where T: Clone { x.clone() }
   ```

2. **Derive the trait.** If `T` is a type you own and the trait is derivable (`Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`, `Hash`, `PartialOrd`, `Ord`, `Default`), add `#[derive(...)]`.

   ```rust
   #[derive(Debug, Clone, PartialEq)]
   struct Config { retries: u32 }
   ```

3. **Hand-write the impl.** If the trait is not derivable (`Display`, `Iterator`, `From`, custom traits), write `impl Trait for T`.

4. **Check for a near-miss impl.** Read the `help:` note. If rustc says `the trait \`Trait\` is implemented for \`U\``, you passed the wrong type. Insert a conversion: `.into()`, `&x`, `x.as_ref()`, `x.as_str()`, `x.to_string()`.

5. **Check a feature flag.** Some impls in dependency crates are gated behind Cargo features (for example serde's `derive` feature, or chrono's `serde` feature). Enable the feature in `Cargo.toml`:

   ```toml
   serde = { version = "1", features = ["derive"] }
   ```

6. **Newtype for foreign types.** The orphan rule forbids `impl ForeignTrait for ForeignType`. Wrap the foreign type in a local struct and impl the trait on the wrapper.

### Blanket impl reasoning

A blanket impl has the form `impl<T: Bound> Trait for T`. When you see E0277 for a type that "should" be covered by a blanket impl, the type fails the blanket impl's own `Bound`. Example: `ToString` has a blanket impl `impl<T: Display> ToString for T`. A type without `Display` therefore lacks `ToString`. The fix is to satisfy the blanket impl's prerequisite (here, implement `Display`), not to impl `ToString` directly.

## E0599: No Method Named M Found

### Message shape

```
error[E0599]: no method named `chocolate` found for type `Mouth` in the current scope
  --> src/main.rs:N:C
   |
N  |     x.chocolate();
   |       ^^^^^^^^^ method not found in `Mouth`
```

When a trait is the cause, rustc adds:

```
   = help: items from traits can only be used if the trait is in scope
help: trait `Write` which provides `flush` is implemented but not in scope
   |
1  + use std::io::Write;
```

### Root cause

The method is not visible. Either no `impl` defines it, or the trait that defines it is not imported into the current module.

### All fix variants

1. **Import the trait.** Apply the `use` path rustc suggests. A trait method is callable only when the trait is in scope. Common forgotten imports: `std::io::Write`, `std::io::Read`, `std::io::BufRead`, `std::fmt::Write`, `std::str::FromStr`, `itertools::Itertools`, `rand::Rng`.

2. **Fix a typo.** Rustc prints `help: there is a method with a similar name` when the name is close. Use the suggested name.

3. **Fix mutability.** If the method takes `&mut self` and the receiver is an immutable binding or a `&T`, you get E0599. Make the binding `mut`, or take `&mut`:

   ```rust
   let mut v = vec![1, 2];
   v.push(3); // push needs &mut self
   ```

4. **Enable a feature.** Some methods exist only when a Cargo feature is on. Enable it in `Cargo.toml`.

5. **Check the type is what you think.** Method resolution runs against the actual type after autoderef. If `x` is `Option<Mouth>`, `x.chocolate()` fails because `chocolate` is on `Mouth`, not `Option`. Unwrap or map first.

### Autoderef note

Rust auto-dereferences the receiver through `Deref` chains during method lookup. `String` derefs to `str`, `Box<T>` derefs to `T`, `Rc<T>` derefs to `T`. So `str` methods work on `String` automatically. E0599 still fires if the method exists on NONE of the types in the deref chain.

## E0220: Associated Type Not Found

### Message shape

```
error[E0220]: associated type `F` not found for `T1`
  --> src/main.rs:N:C
   |
N  | type Foo = dyn T1<F = i32>;
   |                   ^ associated type `F` not found
```

### Root cause

You named an associated type that the trait does not declare, OR you referenced `Self::Name` inside a trait body without declaring `type Name;`.

### All fix variants

1. **Use the exact declared name.** Open the trait definition and read the `type X;` lines. Common standard names: `Iterator::Item`, `Add::Output`, `Deref::Target`, `Future::Output`, `FromIterator` has no associated type but `IntoIterator::Item` and `IntoIterator::IntoIter` do.

2. **Declare the missing associated type.** Inside a trait, every `Self::Name` you reference must have a matching `type Name;` declaration.

   ```rust
   trait Pipeline {
       type Input;
       type Output; // must be declared before `Self::Output` is used
       fn run(&self, x: Self::Input) -> Self::Output;
   }
   ```

## E0308: Mismatched Types (Trait-Related Cases)

### Message shape

```
error[E0308]: mismatched types
  --> src/main.rs:N:C
   |
N  |     let shapes = [Circle, Square];
   |                          ^^^^^^ expected `Circle`, found `Square`
```

### Root cause

An expression has a type the compiler did not expect. Trait-related sub-cases:

1. **Concrete value where `dyn Trait` is expected.** Fix: `Box::new(value)` for owned, `&value` for borrowed `&dyn Trait`.

2. **Heterogeneous collection of trait impls.** An array or `Vec` needs one element type. Different structs implementing the same trait are different types. Fix: `Vec<Box<dyn Trait>>`.

3. **`impl Trait` return unification failure.** A `-> impl Trait` function must return ONE concrete type on every code path. Two branches returning different types raise E0308. Fix: return `Box<dyn Trait>`, or refactor so all paths produce the same type.

4. **Closure type mismatch.** Every closure has a unique anonymous type. Two closures are never the same type even with identical signatures. Store closures behind `Box<dyn Fn(...)>` or a function pointer `fn(...)` when you need a uniform type.

## E0282: Type Annotations Needed

### Message shape

```
error[E0282]: type annotations needed
  --> src/main.rs:N:C
   |
N  |     let x = Vec::new();
   |         ^ consider giving `x` a type
```

### Root cause

Type inference produced no unique type. A generic type parameter could not be resolved from surrounding context. This is an INFERENCE failure, distinct from E0277 (a chosen type fails a bound).

### All fix variants

1. **Annotate the binding.** `let x: Vec<i32> = Vec::new();`

2. **Turbofish on the path.** `let x = Vec::<i32>::new();`

3. **Turbofish on a method.** `let x = iter.collect::<Vec<i32>>();`

4. **Partial annotation.** `let x: Vec<_> = data.collect();` lets inference fill the placeholder.

5. **Fully-qualified syntax** when two traits provide the same method name:

   ```rust
   let n = <i32 as Default>::default();
   ```

6. **Use the value later.** Sometimes a later line pins the type. If you add a downstream `x.push(1i32)`, inference resolves `T = i32` and the annotation is unnecessary.

## The 1.84 Next-Generation Trait Solver: Deterministic Facts

- The next-gen trait solver is a reimplementation of trait-bound checking, normalization, and type equating.
- In Rust 1.84.0, it is used for COHERENCE CHECKING of trait impls. For coherence, it is the DEFAULT and is NOT behind a flag.
- For trait checking in function bodies and method resolution, the OLD solver remains the default in stable Rust.
- The experimental `-Znext-solver` flag enables the new solver more broadly, but only on a NIGHTLY toolchain. NEVER use `-Znext-solver` for stable or production builds.
- The new solver may emit a few new `conflicting implementations of trait ...` errors that the old solver missed. These reflect real overlaps; fix the impls to be non-overlapping.
- The new solver also proves non-overlap more precisely, so some previously rejected impls now compile.
- Error CODES are unchanged. The fixes in this skill apply identically under either solver. Only exact phrasing of some messages may shift.
