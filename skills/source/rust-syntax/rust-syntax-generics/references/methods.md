# Generics : Formal Syntax Reference

Complete grammar of every generic-related construct, paraphrased from the [Rust Reference, items/generics](https://doc.rust-lang.org/reference/items/generics.html) and the [Rust Reference, types/parameters](https://doc.rust-lang.org/reference/types/parameters.html).

---

## 1. Generic parameter list

The general shape:

```text
GenericParams := < ( GenericParam ( , GenericParam )* ,? )? >

GenericParam  := OuterAttribute* ( LifetimeParam | TypeParam | ConstParam )

LifetimeParam := LIFETIME_OR_LABEL ( : LifetimeBounds )?
TypeParam     := IDENTIFIER ( : TypeParamBounds )? ( = Type )?
ConstParam    := const IDENTIFIER : Type ( = Block | IDENTIFIER | -? LITERAL )?
```

**Ordering rule** : lifetimes ALWAYS come before type parameters, and const generics ALWAYS come last in the list. The compiler enforces this order.

Valid:

```rust
fn f<'a, T, const N: usize>(x: &'a [T; N]) { /* ... */ }
```

Invalid (E0747):

```rust
fn f<T, 'a>(x: &'a T) { /* ... */ }            // lifetime after type : error
fn f<const N: usize, T>(x: [T; N]) { /* ... */ } // const before type : error
```

---

## 2. Trait bounds grammar

```text
TypeParamBounds      := TypeParamBound ( + TypeParamBound )* +?

TypeParamBound       := Lifetime | TraitBound

TraitBound           := ?? ForLifetimes? TypePath
                       | ( ?? ForLifetimes? TypePath )

ForLifetimes         := for < GenericParams >

LifetimeBounds       := Lifetime ( + Lifetime )* +?
```

Concrete shapes :

| Form | Meaning |
|------|---------|
| `T: Display` | Single trait bound |
| `T: Display + Clone` | Multiple bounds joined with `+` |
| `T: 'a` | Outlives bound (any references in `T` outlive `'a`) |
| `T: ?Sized` | Relaxed `Sized` bound |
| `T: for<'a> Fn(&'a u32)` | Higher-ranked trait bound |
| `T: Iterator<Item = u32>` | Bound with associated-type equality |
| `T: Iterator<Item: Display>` | Bound on associated type (since 1.79) |

---

## 3. `where` clause grammar

```text
WhereClause := where ( WhereClauseItem , )* WhereClauseItem ,?

WhereClauseItem := LifetimeWhereClauseItem | TypeBoundWhereClauseItem

LifetimeWhereClauseItem    := Lifetime : LifetimeBounds
TypeBoundWhereClauseItem   := ForLifetimes? Type : TypeParamBounds?
```

Valid placements :

| Item | Position |
|------|----------|
| `fn` | after parameter list / return type, before body |
| `struct` (tuple) | after field list, before `;` |
| `struct` (named) | after generic params, before `{` |
| `enum` | after generic params, before `{` |
| `union` | after generic params, before `{` |
| `trait` | after generic params, before `{` |
| `impl` | after target type, before body `{` |
| `type` alias | after generic params, before `=` |

Examples :

```rust
fn area<S>(s: S) -> f64 where S: Shape + Send { s.area() }

struct Wrap<T>(T) where T: Display;

impl<T> Foo<T> where T: Clone { /* ... */ }

trait Container where Self: Sized { /* ... */ }
```

---

## 4. Const generics grammar

```text
ConstParam := const IDENTIFIER : Type ( = Block | IDENTIFIER | -? LITERAL )?
```

Stable rules :

- The `Type` is restricted to : `usize`, `u8`, `u16`, `u32`, `u64`, `u128`, `i8`, `i16`, `i32`, `i64`, `i128`, `isize`, `char`, `bool`.
- The default value, if present, must be a literal or a single identifier; arbitrary expressions are unstable.
- Inside the item body, the const parameter is usable in : array lengths (`[T; N]`), as a value, as an argument to another const generic.

Stable :

```rust
fn f<const N: usize>() -> [u8; N] { [0; N] }
struct M<T, const R: usize, const C: usize>([[T; C]; R]);
```

Unstable (requires nightly + `feature(generic_const_exprs)`) :

```rust
fn f<const N: usize>() -> [u8; N + 1] { /* ... */ } // generic const expression
```

---

## 5. Default generic types grammar

```text
TypeParam := IDENTIFIER ( : TypeParamBounds )? ( = Type )?
```

Defaults are only allowed on :

- `struct`, `enum`, `union` definitions
- `trait` definitions

Defaults are NOT allowed on :

- `fn` items (parse error)
- `impl` headers (parse error)
- `type` aliases (parse error since 1.79; previously soft-warned)

Examples :

```rust
struct Vec<T, A: Allocator = Global> { /* ... */ }
trait From<T = Self> { /* ... */ }
```

Trait default `T = Self` is what enables `impl From<MyType> for MyType` to be written as `impl From for MyType`.

---

## 6. Generic functions

```text
Function := pub? const? async? unsafe? extern abi?
           fn IDENTIFIER GenericParams? ( FunctionParameters? )
           ( -> Type )? WhereClause? ( BlockExpression | ; )
```

Generic params introduced after `fn IDENTIFIER`. Where clause after return type. Body comes last.

```rust
pub fn map<I, F, B>(iter: I, f: F) -> impl Iterator<Item = B>
where
    I: Iterator,
    F: FnMut(I::Item) -> B,
{
    iter.map(f)
}
```

---

## 7. Generic types (struct/enum/union)

```text
StructStruct := pub? struct IDENTIFIER GenericParams? WhereClause?
               ( ; | { StructFields? } )

Enum := pub? enum IDENTIFIER GenericParams? WhereClause? { EnumItems? }

Union := pub? union IDENTIFIER GenericParams? WhereClause? { StructFields }
```

Examples :

```rust
pub struct Point<T> where T: Copy { x: T, y: T }
pub struct Tuple<T, U>(T, U) where T: Clone;
pub enum Either<L, R> { Left(L), Right(R) }
pub union MaybeUninit<T: Copy> { value: T, uninit: () }
```

---

## 8. Generic impl blocks

```text
InherentImpl := impl GenericParams? Type WhereClause? { /* ... */ }

TraitImpl    := unsafe? impl GenericParams? !? TypePath for Type WhereClause? { /* ... */ }
```

Generic params introduced in the impl header. The impl header generics may be a **superset** of the type's generics (allows blanket impls).

Inherent :

```rust
impl<T: Clone> Point<T> {
    fn clone_x(&self) -> T { self.x.clone() }
}
```

Blanket trait impl :

```rust
impl<T: Display> ToString for T {
    fn to_string(&self) -> String { format!("{self}") }
}
```

---

## 9. Generic traits and associated types

```text
Trait := unsafe? trait IDENTIFIER GenericParams? ( : TypeParamBounds )? WhereClause?
       { TraitItems? }
```

Generic param on the trait itself :

```rust
pub trait From<T> {
    fn from(value: T) -> Self;
}
```

Associated type (preferred when there is one canonical instantiation per impl) :

```rust
pub trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}
```

Generic params + associated types interact via bounds :

```rust
fn sum_strs<I>(iter: I) -> String
where
    I: Iterator,
    I::Item: AsRef<str>,
{
    let mut out = String::new();
    for s in iter { out.push_str(s.as_ref()); }
    out
}
```

---

## 10. Lifetime parameters mixed with type and const parameters

The order must be `lifetime, type, const`. Within each kind, ordering is free.

```rust
struct Slice<'a, 'b, T, const N: usize> {
    primary: &'a [T; N],
    secondary: &'b T,
}
```

`'static` is a reserved lifetime and cannot be declared as a parameter. Lifetime parameters have a single allowed kind of bound : another lifetime (`'a: 'b`) or implicitly on the parameter list.

---

## 11. HRTB grammar

```text
ForLifetimes := for < ( LifetimeParam ( , LifetimeParam )* ,? )? >
```

`for<'a>` may bind one or more lifetime parameters and appears only in trait-bound position:

```rust
fn pick<F>(f: F)
where
    F: for<'a> Fn(&'a str) -> &'a str,
{ /* ... */ }

trait MyTrait
where
    Self: for<'a> Fn(&'a u32),
{}
```

There is no `for<T>` for type parameters: only lifetimes can be higher-ranked.

---

## 12. Turbofish syntax (call-site type arguments)

```text
TurbofishCall := PathSegment :: < GenericArgs >
GenericArgs   := ( GenericArg ( , GenericArg )* ,? )?
GenericArg    := Lifetime | Type | Block | LITERAL
```

Used when type inference cannot determine the type arguments :

```rust
let parsed = "42".parse::<i32>().unwrap();
let v = Vec::<u8>::new();
let n = std::mem::size_of::<u32>();
```

ALWAYS write `::<T>`, never `<T>` directly after the name in an expression (the latter parses as a comparison).

---

## 13. Where references appear

| Position | Example | Notes |
|----------|---------|-------|
| Function signature | `fn f<T: Display>(x: T)` | Inline bound |
| Function `where` | `fn f<T>(x: T) where T: Display` | Separate clause |
| Method receiver | `impl<T> Foo<T> { fn m(&self) }` | Generics in impl header |
| Type-alias | `type Result<T> = std::result::Result<T, MyErr>` | No bounds allowed on stable for type aliases when used with trait bound enforcement |
| Trait declaration | `trait Foo<T: Bound>` | Bound applies to all impls |
| Associated type | `type Out: Display` | Bound on the associated type |
