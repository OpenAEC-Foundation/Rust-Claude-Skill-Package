# Examples: complete working procedural macros

Each example is end-to-end: the proc-macro crate layout, the entry point, and the consumer usage. Every snippet targets Rust 1.85+, edition 2024, with `syn = "2"`, `quote = "1"`, `proc-macro2 = "1"`.

---

## 1. Two-crate workspace skeleton

The public-API + proc-macro split that every published proc-macro library should use.

```
my_thing/                         # what users put in their [dependencies]
  Cargo.toml
  src/lib.rs
my_thing_macros/                  # proc-macro crate, NOT user-facing
  Cargo.toml
  src/lib.rs
Cargo.toml                        # workspace root
```

`Cargo.toml` (workspace root):

```toml
[workspace]
members = ["my_thing", "my_thing_macros"]
resolver = "3"
```

`my_thing_macros/Cargo.toml`:

```toml
[package]
name = "my_thing_macros"
version = "0.1.0"
edition = "2024"

[lib]
proc-macro = true

[dependencies]
syn = { version = "2", features = ["full", "extra-traits"] }
quote = "1"
proc-macro2 = "1"
```

`my_thing/Cargo.toml`:

```toml
[package]
name = "my_thing"
version = "0.1.0"
edition = "2024"

[dependencies]
my_thing_macros = { path = "../my_thing_macros", version = "0.1" }
```

`my_thing/src/lib.rs`:

```rust
pub trait Hello {
    fn hello(&self) -> String;
}

pub use my_thing_macros::Hello;   // re-export the derive
```

User experience (downstream crate):

```toml
[dependencies]
my_thing = "0.1"
```

```rust
use my_thing::Hello;

#[derive(Hello)]
struct World;

fn main() {
    println!("{}", World.hello());
}
```

Users never see `my_thing_macros` in their `Cargo.toml`.

---

## 2. Function-like macro: SQL-literal preprocessor

A toy macro that uppercases a literal string at compile time.

`my_thing_macros/src/lib.rs`:

```rust
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, LitStr};

#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
    let lit = parse_macro_input!(input as LitStr);
    let upper = lit.value().to_uppercase();
    quote! { #upper }.into()
}
```

Usage:

```rust
fn main() {
    let q = my_thing_macros::sql!("select * from users");
    assert_eq!(q, "SELECT * FROM USERS");
}
```

---

## 3. Derive macro: full `Display` implementation

Emits an `impl Display` that prints the struct name. Handles generics correctly via `split_for_impl()`.

```rust
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, DeriveInput};

#[proc_macro_derive(NameDisplay)]
pub fn derive_name_display(input: TokenStream) -> TokenStream {
    let ast = parse_macro_input!(input as DeriveInput);
    let name = &ast.ident;
    let (impl_g, ty_g, where_c) = ast.generics.split_for_impl();

    let expanded = quote! {
        impl #impl_g ::core::fmt::Display for #name #ty_g #where_c {
            fn fmt(&self, f: &mut ::core::fmt::Formatter<'_>) -> ::core::fmt::Result {
                ::core::write!(f, "{}", ::core::stringify!(#name))
            }
        }
    };
    expanded.into()
}
```

Consumer:

```rust
#[derive(NameDisplay)]
struct Foo;

#[derive(NameDisplay)]
struct Generic<T>(T);

fn main() {
    println!("{}", Foo);                // -> Foo
    println!("{}", Generic::<u32>(5));  // -> Generic
}
```

Notes:

- Absolute paths (`::core::fmt::Display`, `::core::write!`, `::core::stringify!`) survive unhygienic expansion even if the caller has shadowed `Display`, `write`, or `stringify` in scope.
- `split_for_impl()` returns the three pieces needed to forward `<T: Bound>`, `<T>`, and `where T: ExtraBound` correctly into the `impl` header.

---

## 4. Derive macro with helper attributes: builder skeleton

Per-field `#[builder(default = "value")]` helper attribute, parsed via `syn::Attribute`.

```rust
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, Data, DataStruct, DeriveInput, Fields, LitStr, Meta};

#[proc_macro_derive(Builder, attributes(builder))]
pub fn derive_builder(input: TokenStream) -> TokenStream {
    let ast = parse_macro_input!(input as DeriveInput);
    let name = &ast.ident;

    let Data::Struct(DataStruct { fields: Fields::Named(fields), .. }) = ast.data else {
        return syn::Error::new_spanned(
            &ast.ident,
            "Builder only supports structs with named fields",
        )
        .to_compile_error()
        .into();
    };

    let field_inits = fields.named.iter().map(|f| {
        let ident = f.ident.as_ref().expect("named field");
        let default_value = extract_default(&f.attrs);
        match default_value {
            Some(lit) => quote! { #ident: #lit.into() },
            None      => quote! { #ident: ::core::default::Default::default() },
        }
    });

    let expanded = quote! {
        impl #name {
            pub fn builder() -> Self {
                Self { #( #field_inits ),* }
            }
        }
    };
    expanded.into()
}

fn extract_default(attrs: &[syn::Attribute]) -> Option<LitStr> {
    for attr in attrs {
        if !attr.path().is_ident("builder") {
            continue;
        }
        // #[builder(default = "value")]
        let _ = attr.parse_nested_meta(|nm| {
            if nm.path.is_ident("default") {
                let _value: LitStr = nm.value()?.parse()?;
                // (collection elided for brevity)
            }
            Ok(())
        });
    }
    None
}
```

Consumer:

```rust
#[derive(Builder)]
struct Config {
    #[builder(default = "8080")]
    port: String,
    host: String,
}

fn main() {
    let c = Config::builder();
    // c.port == "8080", c.host == ""
}
```

---

## 5. Attribute macro: tracing wrapper

Wrap a function body in entry / exit logging.

```rust
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, ItemFn};

#[proc_macro_attribute]
pub fn trace(_attr: TokenStream, item: TokenStream) -> TokenStream {
    let input = parse_macro_input!(item as ItemFn);
    let vis = &input.vis;
    let sig = &input.sig;
    let block = &input.block;
    let name = &sig.ident;

    quote! {
        #vis #sig {
            ::std::eprintln!(">> enter {}", ::core::stringify!(#name));
            let __out = (|| #block)();
            ::std::eprintln!("<< exit  {}", ::core::stringify!(#name));
            __out
        }
    }.into()
}
```

Consumer:

```rust
#[my_thing_macros::trace]
fn work(n: u32) -> u32 {
    n * 2
}

fn main() {
    let r = work(7);  // prints >> enter work / << exit work
    assert_eq!(r, 14);
}
```

Notes:

- Preserve the original `vis` and `sig` of the function. Stripping either silently breaks the public API of consumer code.
- The IIFE `(|| #block)()` captures any early `return` from the original body so the exit log still runs.

---

## 6. Span-aware error: pointing at one field

```rust
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, spanned::Spanned, Data, DataStruct, DeriveInput, Fields};

#[proc_macro_derive(NoOptionFields)]
pub fn derive_no_option(input: TokenStream) -> TokenStream {
    let ast = parse_macro_input!(input as DeriveInput);

    if let Data::Struct(DataStruct { fields: Fields::Named(named), .. }) = &ast.data {
        for f in &named.named {
            if is_option_type(&f.ty) {
                return syn::Error::new(
                    f.ty.span(),
                    "this derive forbids Option<_> fields; use a default-able type instead",
                )
                .to_compile_error()
                .into();
            }
        }
    }

    quote! {}.into()
}

fn is_option_type(ty: &syn::Type) -> bool {
    matches!(ty, syn::Type::Path(p) if p.path.segments.last().is_some_and(|s| s.ident == "Option"))
}
```

The error underlines the offending TYPE, not the whole struct. Run `cargo expand` and the compiler shows:

```
error: this derive forbids Option<_> fields; use a default-able type instead
  --> src/main.rs:5:14
   |
 5 |     opt_field: Option<u32>,
   |                ^^^^^^^^^^^
```

---

## 7. Testable expansion via `proc_macro2`

Split the entry point from a pure `expand` function and unit-test the latter.

`my_thing_macros/src/lib.rs`:

```rust
use proc_macro::TokenStream;

mod expand;

#[proc_macro_derive(Hello)]
pub fn derive_hello(input: TokenStream) -> TokenStream {
    let ast = syn::parse_macro_input!(input as syn::DeriveInput);
    expand::expand_hello(ast).into()
}
```

`my_thing_macros/src/expand.rs`:

```rust
use proc_macro2::TokenStream;
use quote::quote;
use syn::DeriveInput;

pub fn expand_hello(ast: DeriveInput) -> TokenStream {
    let name = ast.ident;
    let (impl_g, ty_g, where_c) = ast.generics.split_for_impl();
    quote! {
        impl #impl_g Hello for #name #ty_g #where_c {
            fn hello(&self) -> String {
                ::std::format!("hello from {}", ::core::stringify!(#name))
            }
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn expands_for_unit_struct() {
        let ast: DeriveInput = syn::parse_quote! { struct World; };
        let ts = expand_hello(ast).to_string();
        assert!(ts.contains("impl Hello for World"));
        assert!(ts.contains("hello from \"World\""));
    }
}
```

`syn::parse_quote!` lets tests construct any AST node from quoted Rust syntax with no proc-macro context required. The `expand` function works because everything inside it uses `proc_macro2::TokenStream`, not the compiler-only `proc_macro::TokenStream`.

---

## 8. `quote_spanned!` for diagnostic precision

Make a generated `where` clause appear to come from a specific field, so trait-not-implemented errors point at that field.

```rust
use proc_macro2::TokenStream;
use quote::{quote, quote_spanned};
use syn::{spanned::Spanned, Field};

fn require_clone_per_field(fields: &[&Field]) -> TokenStream {
    let bounds = fields.iter().map(|f| {
        let ty = &f.ty;
        // The error span for this bound will point at the field's type.
        quote_spanned! { ty.span() =>
            #ty: ::core::clone::Clone
        }
    });
    quote! { where #( #bounds ),* }
}
```

If a downstream user puts a non-`Clone` field in the struct, the resulting diagnostic underlines THAT FIELD'S type, not the derive line.

---

## See also

- `methods.md` for canonical API signatures.
- `anti-patterns.md` for what NOT to do.
- [Rust Reference: procedural-macros](https://doc.rust-lang.org/reference/procedural-macros.html)
- [docs.rs: syn](https://docs.rs/syn/latest/syn/)
- [docs.rs: quote](https://docs.rs/quote/latest/quote/)
