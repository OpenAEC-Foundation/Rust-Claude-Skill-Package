# Anti-patterns: procedural-macro mistakes

Each entry: a concrete mistake, WHY it fails (root cause), and the correct alternative.

---

## 1. Mixing library code with proc-macro entry points in the same crate

```toml
# my_thing/Cargo.toml -- WRONG
[lib]
proc-macro = true

[dependencies]
syn = "2"
quote = "1"
```

```rust
// my_thing/src/lib.rs -- WRONG
pub trait Hello { fn hello(&self) -> String; }   // library type

#[proc_macro_derive(Hello)]
pub fn derive_hello(input: TokenStream) -> TokenStream { /* ... */ }
```

**Why it fails.** The Rust Reference: "Macros may not be used from the crate where they are defined." A user who writes `my_thing = "..."` and tries `use my_thing::Hello;` cannot import BOTH the trait and the derive, because procedural macros in a `proc-macro = true` crate are not callable from that crate itself, and downstream users of a `proc-macro = true` crate cannot use anything OTHER than the proc-macro exports. The two roles fight.

**Fix.** Split into two crates and re-export:

```
my_thing_macros/        # proc-macro = true, ONLY proc-macro entry points
my_thing/               # public API crate, depends on my_thing_macros, re-exports it
```

```rust
// my_thing/src/lib.rs
pub trait Hello { fn hello(&self) -> String; }
pub use my_thing_macros::Hello;     // single import path for users
```

---

## 2. Forgetting `proc-macro = true` in `Cargo.toml`

```toml
# Cargo.toml -- WRONG (the [lib] section is missing the key)
[package]
name = "my_macros"
version = "0.1.0"
edition = "2024"

[dependencies]
syn = "2"
quote = "1"
```

```rust
// src/lib.rs
#[proc_macro_derive(Hello)]      // error[E0658]
pub fn derive_hello(input: proc_macro::TokenStream) -> proc_macro::TokenStream { /* ... */ }
```

**Why it fails.** The compiler rejects `#[proc_macro*]` attributes outside a proc-macro crate. The `proc_macro` crate itself is only available when the crate type is `proc-macro`. The error usually surfaces as "the `proc_macro` crate is not available" or as a missing-attribute diagnostic.

**Fix.**

```toml
[lib]
proc-macro = true
```

The `[lib]` section MUST exist with `proc-macro = true`. The crate type is then `proc-macro` automatically.

---

## 3. Using `proc_macro::TokenStream` in helper functions

```rust
// src/lib.rs -- WRONG
use proc_macro::TokenStream;

#[proc_macro]
pub fn my_macro(input: TokenStream) -> TokenStream {
    expand(input)         // <- passes the COMPILER type to a helper
}

fn expand(input: TokenStream) -> TokenStream {
    /* ... */
}
```

**Why it fails.** `proc_macro::TokenStream` cannot be constructed outside a proc-macro crate. The moment `expand` takes this type, you can never unit-test it from a `#[test]` because `cargo test` builds the proc-macro crate but the test functions themselves run in a non-proc-macro context where `proc_macro::TokenStream` values cannot be constructed.

**Fix.** Use `proc_macro2::TokenStream` everywhere except the very top of the entry point:

```rust
use proc_macro::TokenStream as PmStream;
use proc_macro2::TokenStream;

#[proc_macro]
pub fn my_macro(input: PmStream) -> PmStream {
    expand(input.into()).into()
}

fn expand(input: TokenStream) -> TokenStream {
    /* ... testable from #[test] ... */
}
```

ALWAYS convert at the boundary, never inside helpers.

---

## 4. `panic!` (or `unwrap`, `expect`) for user-facing errors

```rust
// WRONG
let lit = parse_macro_input!(input as LitStr);
let n: u32 = lit.value().parse().expect("expected a non-negative integer");
```

**Why it fails.** A `panic!` inside a proc macro is converted by the compiler into an error, but:

- the diagnostic has no span (it points at the macro invocation, not the offending token);
- the message is wrapped in compiler noise ("internal compiler error: proc macro panicked"-style output in older toolchains, "custom attribute panicked" in newer ones);
- the user cannot tell which sub-expression went wrong.

**Fix.** Return a `syn::Error` and use its `to_compile_error()`:

```rust
use syn::{Error, spanned::Spanned};

fn expand(input: TokenStream) -> Result<TokenStream, Error> {
    let lit = syn::parse2::<syn::LitStr>(input)?;
    let n: u32 = lit.value().parse()
        .map_err(|_| Error::new_spanned(&lit, "expected a non-negative integer"))?;
    Ok(quote! { /* ... */ })
}

#[proc_macro]
pub fn my_macro(input: pm::TokenStream) -> pm::TokenStream {
    match expand(input.into()) {
        Ok(ts)  => ts.into(),
        Err(e)  => e.to_compile_error().into(),
    }
}
```

NEVER `unwrap` or `expect` inside a proc macro on anything that depends on user input. Reserve those for internal invariants only.

---

## 5. Generating identifiers without considering hygiene

```rust
// WRONG: the derive emits a bare `Option::Some(...)` reference
quote! {
    impl MyTrait for #name {
        fn lookup(&self) -> Option<u32> { Some(0) }
    }
}
```

**Why it fails.** Procedural macros are **unhygienic**. The Rust Reference: "Procedural macros are unhygienic. This means they behave as if the output token stream was written inline to the code it is next to." If the caller shadowed `Option` or `Some` in scope (`use my_crate::Option;`), the derive expands into broken code that uses the WRONG `Option`.

**Fix.** Always reference standard items by absolute path, prefer `::core::*` over `::std::*` for `no_std` compatibility:

```rust
quote! {
    impl MyTrait for #name {
        fn lookup(&self) -> ::core::option::Option<u32> {
            ::core::option::Option::Some(0)
        }
    }
}
```

For LOCAL generated identifiers, prefix to avoid clashing with the user's variables:

```rust
let counter = quote::format_ident!("__internal_counter");
quote! {
    let mut #counter: u32 = 0;
    // ... user-supplied body ...
    #counter
}
```

NEVER name a generated local `result`, `count`, `tmp`, or anything else a user is likely to have already.

---

## 6. Hand-spelling generics instead of `split_for_impl()`

```rust
// WRONG
let generics = &ast.generics;
quote! {
    impl #generics MyTrait for #name #generics { /* ... */ }
}
```

**Why it fails.** `Generics` Display-prints the full declaration form (`<T: Bound, 'a: 'b>`), which is valid for the `impl<...>` header but NOT for the `for Name<...>` reference (where you need just `<T, 'a>` without bounds). It also drops the `where` clause. Hand-spelling silently corrupts complex generic signatures.

**Fix.**

```rust
let (impl_g, ty_g, where_c) = ast.generics.split_for_impl();
quote! {
    impl #impl_g MyTrait for #name #ty_g #where_c { /* ... */ }
}
```

`split_for_impl` returns three distinct tokens that go in three distinct positions. ALWAYS use it.

---

## 7. Defining the same name as a free attribute macro AND a derive helper

```rust
// WRONG -- the consumer cannot tell which mechanism owns "field"
#[proc_macro_derive(Builder, attributes(field))]
pub fn derive_builder(input: TokenStream) -> TokenStream { /* ... */ }

#[proc_macro_attribute]
pub fn field(attr: TokenStream, item: TokenStream) -> TokenStream { /* ... */ }
```

**Why it fails.** A `#[field(...)]` attribute inside a `#[derive(Builder)]` struct is ambiguous between two interpretations:

1. The derive's helper attribute (inert until the derive runs).
2. The free attribute macro (eager: runs first, removes the attribute, then `Builder` never sees it).

The compiler resolves to the standalone attribute macro because it is in scope as a `#[proc_macro_attribute]`. The derive silently sees no helper attributes and emits wrong code.

**Fix.** Pick one mechanism per attribute name. If you need both, give them distinct names:

```rust
#[proc_macro_derive(Builder, attributes(builder))]    // helper -> #[builder(...)]
#[proc_macro_attribute]
pub fn field_decorator(/* ... */) { /* ... */ }       // free   -> #[field_decorator(...)]
```

---

## 8. Dropping the original item in an attribute macro

```rust
// WRONG: returns ONLY the generated wrapper, not the original fn
#[proc_macro_attribute]
pub fn trace(_attr: TokenStream, item: TokenStream) -> TokenStream {
    let input = parse_macro_input!(item as ItemFn);
    let name = &input.sig.ident;
    quote! {
        fn #name() { eprintln!(">> {}", stringify!(#name)); }   // body is gone
    }.into()
}
```

**Why it fails.** Attribute macros REPLACE the item they decorate. If the macro returns ONLY the wrapper, the original function body is lost. The Rust Reference: "The returned `TokenStream` replaces the item."

**Fix.** Always emit the wrapper PLUS the original (or a transformed version of the original):

```rust
let sig = &input.sig;
let block = &input.block;
let name = &sig.ident;
quote! {
    #sig {
        ::std::eprintln!(">> {}", ::core::stringify!(#name));
        let __out = (|| #block)();
        ::std::eprintln!("<< {}", ::core::stringify!(#name));
        __out
    }
}.into()
```

---

## 9. Using `parse_macro_input!` inside a helper function

```rust
// WRONG: this only compiles inside the entry point
fn expand(input: proc_macro2::TokenStream) -> proc_macro2::TokenStream {
    let ast = parse_macro_input!(input as DeriveInput);   // mismatch
    /* ... */
}
```

**Why it fails.** `parse_macro_input!` is hard-coded to take `proc_macro::TokenStream` and to return early with a `compile_error!`-generated `TokenStream` on parse failure. Both behaviors are tied to being IN the entry-point function.

**Fix.** In helpers, use `syn::parse2`:

```rust
fn expand(input: proc_macro2::TokenStream) -> Result<proc_macro2::TokenStream, syn::Error> {
    let ast: DeriveInput = syn::parse2(input)?;
    /* ... */
    Ok(quote! { /* ... */ })
}
```

USE `parse_macro_input!` in the entry point. USE `syn::parse2` (or `parse_str`, or a `Parse` impl) everywhere else.

---

## 10. Re-exporting a derive without the trait being in scope at usage site

```rust
// my_thing/src/lib.rs
pub use my_thing_macros::Hello;     // derive only

// user code
use my_thing::Hello;
#[derive(Hello)]
struct World;

fn main() {
    World.hello();   // error: method not found
}
```

**Why it fails.** The derive expands into `impl Hello for World { ... }`. The trait `Hello` MUST also be in scope at the call site for `World.hello()` to resolve. If the public API crate exports only the derive and not the trait, users get a derive that emits an `impl` of an invisible trait.

**Fix.** Re-export BOTH from the same path:

```rust
// my_thing/src/lib.rs
pub trait Hello { fn hello(&self) -> String; }
pub use my_thing_macros::Hello;

// user code
use my_thing::Hello;          // brings the trait AND the derive into scope
#[derive(Hello)]
struct World;
fn main() { World.hello(); }  // works
```

ALWAYS name the trait and the derive identically. ALWAYS re-export both from the public API crate.

---

## See also

- `SKILL.md`: decision trees and quick reference.
- `methods.md`: canonical API signatures.
- `examples.md`: complete working examples.
- [Rust Reference: procedural-macros](https://doc.rust-lang.org/reference/procedural-macros.html)
- [docs.rs: syn](https://docs.rs/syn/latest/syn/)
- [docs.rs: quote](https://docs.rs/quote/latest/quote/)
- [docs.rs: proc-macro2](https://docs.rs/proc-macro2/latest/proc_macro2/)
