# anti-patterns.md : rust-syntax-macros-declarative

Eight failure modes seen in real Rust code, each with a reproduction, the root cause, and the deterministic fix.

---

## AP-1: Relying on a caller-defined local variable

### Symptom

The macro author writes :

```rust
macro_rules! log_result {
    () => { println!("result = {}", result); };  // `result` is undeclared
}

fn main() {
    let result = 42;
    log_result!();  // error[E0425]: cannot find value `result` in this scope
}
```

The compiler rejects the call with `error[E0425]: cannot find value 'result' in this scope`.

### Root cause

Macros by example have **mixed-site hygiene**. Local variables resolve at the **definition site**, not the invocation site. The macro definition has no `result` in scope, so the transcriber's reference cannot bind to the caller's local.

### Fix

ALWAYS pass the value as a metavariable. Make the dependency explicit :

```rust
macro_rules! log_result {
    ( $r:expr ) => { println!("result = {}", $r); };
}

fn main() {
    let result = 42;
    log_result!(result);  // OK
}
```

[Source: Rust Reference, macros-by-example § Hygiene](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## AP-2: Missing `$crate` in a `#[macro_export]` macro

### Symptom

In crate `mathlib` :

```rust
pub mod ops { pub fn add(a: i32, b: i32) -> i32 { a + b } }

#[macro_export]
macro_rules! sum {
    ( $a:expr, $b:expr ) => { ops::add($a, $b) };   // BROKEN
}
```

Calling `mathlib::sum!(1, 2)` from a downstream crate fails with `error[E0433]: failed to resolve: use of undeclared crate or module 'ops'`.

### Root cause

`ops::add` resolves at the **invocation site**. The downstream crate does not have a top-level `ops` module, so resolution fails. Plain `crate::ops::add` is just as broken because `crate::` in a downstream context refers to the downstream crate.

### Fix

ALWAYS prefix internal-item paths inside `#[macro_export]` macros with `$crate::` :

```rust
#[macro_export]
macro_rules! sum {
    ( $a:expr, $b:expr ) => { $crate::ops::add($a, $b) };
}
```

`$crate` expands to `mathlib` regardless of where the macro is invoked. Note: `ops::add` must still be `pub` and reachable through a `pub mod ops`.

[Source: Rust Reference, macros-by-example § `$crate`](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## AP-3: Wrong fragment specifier (`ident` vs `expr`)

### Symptom

```rust
macro_rules! show {
    ( $name:ident ) => { println!("{} = {}", stringify!($name), $name); };
}

fn main() {
    let xs = vec![1, 2, 3];
    show!(xs);          // OK
    show!(xs[0]);       // error: no rules expected the token `[`
    show!(xs.len());    // error: no rules expected the token `.`
}
```

### Root cause

`ident` matches a single identifier token. `xs[0]` is an `IndexExpr`, `xs.len()` is a `MethodCallExpr`: both are expressions, not identifiers.

### Fix

Pick the most specific fragment that covers ALL intended call sites :

```rust
macro_rules! show {
    ( $e:expr ) => { println!("{} = {}", stringify!($e), $e); };
}

fn main() {
    let xs = vec![1, 2, 3];
    show!(xs[0]);       // OK
    show!(xs.len());    // OK
}
```

Decision rule: ALWAYS pick `expr` when the user supplies a value; reserve `ident` for places where you actually need a single name token (binding sites, type names you intend to splice into a path).

[Source: Rust Reference, macros-by-example § Metavariables](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## AP-4: Hitting the recursion limit on a counter

### Symptom

```rust
macro_rules! count {
    () => { 0_usize };
    ( $h:tt $( $t:tt )* ) => { 1_usize + count!( $( $t )* ) };
}

const N: usize = count!(/* 200 tokens here */);
// error[E0275]: overflow evaluating the requirement ...
// note: consider adding a `#![recursion_limit="256"]` attribute to your crate
```

### Root cause

Each `count!` recursion adds one level to the macro recursion stack. The crate's default `recursion_limit` is **128**.

### Fix

Two acceptable fixes :

**(a) Use the metavariable expression `${count(...)}`** (Rust 1.86+, preferred) :

```rust
macro_rules! count {
    ( $( $x:tt )* ) => { ${count($x)} };
}

const N: usize = count!(/* arbitrarily many tokens */);  // O(1), no recursion
```

**(b) Raise the recursion limit explicitly** at the crate root :

```rust
#![recursion_limit = "512"]
```

Reserve option (b) for crates that legitimately need deep recursion (state-machine macros, EDSL parsers). NEVER raise it as a workaround for accidental quadratic patterns.

[Source: Rust Reference, recursion_limit attribute](https://doc.rust-lang.org/reference/attributes/limits.html#the-recursion_limit-attribute)

---

## AP-5: Edition 2024 `expr` overreach

### Symptom

A macro that worked on edition 2021 now matches the wrong arm on edition 2024 :

```rust
macro_rules! parse {
    ( $e:expr ) => { /* arm A: any expression */ };
    ( _ )       => { /* arm B: literal underscore */ };
}

fn main() {
    parse!(_);   // edition 2021: matches arm B
                 // edition 2024: matches arm A (because `expr` now accepts `_`)
}
```

### Root cause

Edition 2024 widened the `expr` fragment specifier so that `_` and `const { ... }` are valid expressions at the top level. The first matching arm wins, so arm A now consumes `_` before arm B sees it.

### Fix

Use `expr_2021` to keep the narrower matcher, OR reorder arms so the more specific arm comes first :

```rust
macro_rules! parse {
    ( _ )       => { /* arm B: literal underscore */ };
    ( $e:expr ) => { /* arm A: any other expression */ };
}
```

ALWAYS audit arm ordering when porting a public macro to edition 2024. Arm-order changes are silent migration hazards.

[Source: Rust Edition Guide, macro fragment specifiers](https://doc.rust-lang.org/edition-guide/rust-2024/macro-fragment-specifiers.html)

---

## AP-6: Follow-set violation in the matcher

### Symptom

```rust
macro_rules! pair {
    ( $a:expr $b:expr ) => { ($a, $b) };
    // error: `$a:expr` is followed by `$b:expr`, which is not allowed for `expr` fragments
}
```

### Root cause

After an `expr` fragment, the only legal follow tokens in a matcher are `=>`, `,`, `;`. The parser cannot tell where the first expression ends and the second begins.

### Fix

Insert a literal separator the caller must type :

```rust
macro_rules! pair {
    ( $a:expr, $b:expr ) => { ($a, $b) };
}

let p = pair!(1 + 2, 3 + 4);  // (3, 7)
```

ALWAYS consult the follow-set table in `methods.md` before chaining fragments without a separator.

[Source: Rust Reference, macros-by-example § Forwarding a matched fragment](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## AP-7: Using `#[macro_use]` instead of path imports

### Symptom

```rust
// main.rs (edition 2024)
#[macro_use]
extern crate serde_json;

fn main() {
    let v = json!({ "a": 1 });
}
```

This compiles but the maintainer cannot tell, from inspecting `main.rs`, where `json!` comes from. Reordering the `extern crate` line silently changes shadowing.

### Root cause

`#[macro_use]` is the 2015-edition mechanism. It performs textual imports of every exported macro, in source order, which makes static analysis and IDE go-to-definition unreliable.

### Fix

Use the modern path-based import :

```rust
use serde_json::json;

fn main() {
    let v = json!({ "a": 1 });
}
```

ALWAYS reserve `#[macro_use]` for crates that have not migrated past edition 2015. NEVER add new `#[macro_use]` lines.

[Source: Rust Reference, macros § Path-based scope](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## AP-8: Reaching for a macro where a function would do

### Symptom

```rust
macro_rules! add_one {
    ( $x:expr ) => { $x + 1 };
}

fn main() {
    let n = add_one!(40);  // works, but: why a macro?
}
```

This compiles. It also :

- evaluates `$x` exactly where the macro is invoked, so `add_one!(side_effect())` runs `side_effect()` once (here), but `add_one!(loop_var)` reads `loop_var` at the call site every time. For multi-use metavariables this difference matters.
- produces worse type-inference messages than a function.
- defeats `cargo fmt` (macro bodies are not formatted as Rust code).
- breaks `rust-analyzer` go-to-definition and rename-symbol.

### Root cause

Declarative macros exist to abstract over **syntax** (variadic argument lists, repetitions, code generation). They are NOT a general substitute for functions.

### Fix

Use a function when the abstraction is over **values**, not syntax :

```rust
fn add_one(x: i32) -> i32 { x + 1 }

fn main() {
    let n = add_one(40);
}
```

Decision rule : reach for `macro_rules!` ONLY when at least one of the following holds :

- variadic argument list (e.g. `vec![1, 2, 3]`)
- requires the call-site span for diagnostics (e.g. `assert_eq!`)
- generates `impl` blocks, `fn` items, or other top-level items
- consumes a non-expression syntax fragment (a pattern, a path, a type)

Otherwise, write a `fn` (or a generic `fn` with a `const`, or a `const fn`).

[Source: Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
