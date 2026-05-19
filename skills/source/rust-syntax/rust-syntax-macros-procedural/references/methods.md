# Methods reference: procedural macros

Verbatim attribute, function, and API surface from the Rust Reference and the `proc_macro2` / `syn` / `quote` crate docs. Use as the canonical signature lookup when writing or reviewing proc-macro code.

---

## Entry-point attributes

### `#[proc_macro]`

> "These macros are defined by a public function with the `proc_macro` attribute and a signature of `(TokenStream) -> TokenStream`. The input `TokenStream` is what is inside the delimiters of the macro invocation and the output `TokenStream` replaces the entire macro invocation."
> [Source: Rust Reference: procedural-macros]

Required form:

```rust
#[proc_macro]
pub fn name(input: proc_macro::TokenStream) -> proc_macro::TokenStream { ... }
```

Constraints (all enforced by the compiler):

- `pub` visibility
- `fn` with Rust ABI (implicit or explicit `extern "Rust"`)
- Type signature exactly `fn(TokenStream) -> TokenStream`
- No `async`, no `unsafe`, no generics, no other function qualifiers
- Defined at the crate root
- Attribute may appear at most once per function
- Crate type MUST be `proc-macro` (Cargo: `[lib] proc-macro = true`)

Optional: the function MAY be `const`.

Invocation positions accepted by the compiler: statements, expressions, patterns, types, item positions including `extern` blocks, inherent + trait `impl` blocks, trait definitions.

---

### `#[proc_macro_derive(Name)]` and `#[proc_macro_derive(Name, attributes(...))]`

> "Custom derives define new items given the token stream of a struct, enum, or union. They also define helper attributes that may be placed on members of these items."
> [Source: Rust Reference: procedural-macros]

Required form:

```rust
#[proc_macro_derive(Name)]
pub fn fn_name(input: proc_macro::TokenStream) -> proc_macro::TokenStream { ... }
```

With helper attributes:

```rust
#[proc_macro_derive(Name, attributes(helper_a, helper_b))]
pub fn fn_name(input: proc_macro::TokenStream) -> proc_macro::TokenStream { ... }
```

Constraints:

- Same crate-type, visibility, and signature constraints as `#[proc_macro]`.
- `Name` is the identifier USERS write inside `#[derive(Name)]`. The function name can differ.
- Helper attributes declared via `attributes(...)` become **inert** attributes recognised by the compiler only after the derive runs.
- Output is appended after the input item in the same module / block; the input item itself is NOT consumed.

Input shape: always a struct, enum, or union item including all its outer attributes (other derives, doc-comments, etc.).

---

### `#[proc_macro_attribute]`

> "Attribute macros allow you to define new outer attributes which can be attached to items, including items in `extern` blocks, inherent and trait impls, and trait definitions."
> [Source: Rust Reference: procedural-macros]

Required form:

```rust
#[proc_macro_attribute]
pub fn name(attr: proc_macro::TokenStream, item: proc_macro::TokenStream) -> proc_macro::TokenStream { ... }
```

Constraints:

- Same crate-type, visibility, and qualifier constraints as `#[proc_macro]`.
- Signature MUST be exactly `fn(TokenStream, TokenStream) -> TokenStream`.

Input shape:

- `attr` is the tokens INSIDE the outer delimiters of `#[name(...)]`, EXCLUDING those delimiters. Empty for `#[name]` and `#[name()]`.
- `item` is the entire item the attribute decorates, including any OTHER attributes still attached to that item.

Output: zero or more items that REPLACE the original item.

---

## Cargo manifest requirement

```toml
[lib]
proc-macro = true
```

[Source: Cargo manifest reference]

A crate without this key cannot use any of the three entry-point attributes. Mixing `proc-macro = true` with regular library exports is allowed by the compiler but conventionally rejected because the proc-macro crate cannot use its own macros.

---

## `proc_macro::TokenStream` (compiler-provided)

[Source: Rust Reference: procedural-macros]

Selected API:

| Item | Signature | Notes |
|------|-----------|-------|
| `TokenStream::new()` | `pub const fn new() -> TokenStream` | Empty stream. |
| `TokenStream::is_empty()` | `pub fn is_empty(&self) -> bool` | |
| `From<TokenTree>` | `impl From<TokenTree> for TokenStream` | Single-token shortcut. |
| `FromIterator<TokenTree>` | `impl FromIterator<TokenTree> for TokenStream` | Build from iterator. |
| `From<proc_macro2::TokenStream>` | yes | Boundary conversion. |
| `Into<proc_macro2::TokenStream>` | yes | Boundary conversion. |

Token-tree variants: `Group(Group)`, `Ident(Ident)`, `Punct(Punct)`, `Literal(Literal)`. Mirrored 1:1 in `proc_macro2`.

The crate MAY NOT be added to `[dependencies]`. It is provided by the compiler and only linked when `proc-macro = true` is set.

---

## `proc_macro2` (testable mirror)

[Source: docs.rs/proc-macro2]

Mirrors every public type in `proc_macro`:

- `proc_macro2::TokenStream`
- `proc_macro2::TokenTree`
- `proc_macro2::Span`
- `proc_macro2::Ident`
- `proc_macro2::Literal`
- `proc_macro2::Group`
- `proc_macro2::Punct`

Conversion at the boundary:

```rust
let p2: proc_macro2::TokenStream = pm.into();        // from proc_macro
let pm: proc_macro::TokenStream  = p2.into();        // to proc_macro
```

Construction outside a proc-macro context:

```rust
let stream: proc_macro2::TokenStream = "fn x() {}".parse().unwrap();
```

Use case: unit tests against macro-expansion logic without spawning the compiler.

---

## `syn` (parser)

[Source: docs.rs/syn]

Top-level entry points users invoke:

| Entry | Signature (essence) | When to use |
|-------|---------------------|-------------|
| `parse_macro_input!(input as T)` | takes `proc_macro::TokenStream`, panics on syn::Error which `parse_macro_input!` itself converts to `compile_error!()` | Inside the entry point only. |
| `syn::parse2::<T>(stream)` | `fn(proc_macro2::TokenStream) -> Result<T, syn::Error>` | In helper functions. |
| `syn::parse_str::<T>(s)` | `fn(&str) -> Result<T, syn::Error>` | Parsing string literals or fixtures in tests. |
| `T::parse(input: ParseStream)` | implementor of `syn::parse::Parse` | Custom DSL grammar. |
| `Punctuated::<T, P>::parse_terminated(input)` | comma- or other-separator-separated lists with optional trailing | Argument lists. |

The universal derive input:

```rust
pub struct DeriveInput {
    pub attrs: Vec<Attribute>,
    pub vis: Visibility,
    pub ident: Ident,
    pub generics: Generics,
    pub data: Data,            // Struct, Enum, or Union
}
```

The universal generics-splitter:

```rust
let (impl_generics, ty_generics, where_clause) = generics.split_for_impl();
quote! { impl #impl_generics Trait for #name #ty_generics #where_clause { /* ... */ } }
```

Recommended Cargo features:

- `full` : every Rust syntax node, required for parsing whole `ItemFn` / `Item` / `Block`.
- `extra-traits` : `Debug`, `Eq`, `PartialEq`, `Hash` on every AST type, useful in tests and pretty-printing.
- `parsing` : parser infrastructure (enabled by default).
- `derive` : derive-macro data structures (enabled by default).

---

## `syn::Error`

[Source: docs.rs/syn]

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Error::new(span: Span, msg: impl Display)` | `fn(Span, impl Display) -> Error` | Build an error pointing at one span. |
| `Error::new_spanned(tokens: impl ToTokens, msg: impl Display)` | `fn(impl ToTokens, impl Display) -> Error` | Build an error covering a token range. Most common form. |
| `Error::to_compile_error(&self)` | `fn(&self) -> proc_macro2::TokenStream` | Emit a `compile_error!(...)` invocation token stream. |
| `Error::into_compile_error(self)` | `fn(self) -> proc_macro2::TokenStream` | Same, consuming `self`. |
| `Error::combine(&mut self, other: Error)` | aggregator | Merge a second error so both render. |

Standard tail pattern in an entry point:

```rust
match expand(ast) {
    Ok(ts) => ts.into(),
    Err(e) => e.to_compile_error().into(),
}
```

---

## `quote` (generator)

[Source: docs.rs/quote]

| Macro / function | Signature | Purpose |
|------------------|-----------|---------|
| `quote!(...)` | returns `proc_macro2::TokenStream` | Build a token stream from quoted Rust syntax with `#var` interpolation. |
| `quote_spanned!(span=> ...)` | returns `proc_macro2::TokenStream` | Same, but tags every produced token with `span` for error attribution. |
| `format_ident!(...)` | returns `proc_macro2::Ident` | `println!`-style identifier construction. |
| `ToTokens` trait | `fn to_tokens(&self, tokens: &mut TokenStream)` | Implementors are interpolatable with `#var`. |

Repetition syntax:

```rust
let names = vec![quote!(x), quote!(y), quote!(z)];
let out = quote! { #( #names ),* };  // expands to: x , y , z
```

`#var` interpolates any `ToTokens` implementor: `Ident`, `Type`, `Path`, `Expr`, `TokenStream`, `Lit*`, plus every `syn` AST node.

NEVER pass an unrelated string into `#var` and expect it to come out as code: build the token stream with `quote!` or use `format_ident!`.

---

## `#[diagnostic::do_not_recommend]` (stable 1.85, edition 2024)

[Source: Rust Reference: procedural-macros] [Source: Rust 1.85.0 release notes]

Attribute placed on a trait `impl`. Tells the compiler NOT to suggest this impl in `trait X not implemented` diagnostics.

```rust
#[diagnostic::do_not_recommend]
impl<T> InternalHelper for T { /* ... */ }
```

Use when a derive emits a helper impl that is conceptually private but technically `pub`.

---

## See also

- [Rust Reference: procedural-macros](https://doc.rust-lang.org/reference/procedural-macros.html)
- [docs.rs: syn](https://docs.rs/syn/latest/syn/)
- [docs.rs: quote](https://docs.rs/quote/latest/quote/)
- [docs.rs: proc-macro2](https://docs.rs/proc-macro2/latest/proc_macro2/)
- [Cargo manifest reference](https://doc.rust-lang.org/cargo/reference/manifest.html)
