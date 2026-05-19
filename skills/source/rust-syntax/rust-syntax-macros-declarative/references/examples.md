# examples.md : rust-syntax-macros-declarative

Runnable, edition-2024 examples of declarative macros. Every example compiles on Rust 1.85+ unless explicitly noted (the metavariable-expression examples require Rust 1.86+).

---

## 1. Trivial macro: parameter capture

```rust
macro_rules! double {
    ( $x:expr ) => { $x * 2 };
}

fn main() {
    let n = double!(7);
    assert_eq!(n, 14);
}
```

What this shows : a single matcher arm with one `expr` fragment, simple transcriber.

---

## 2. `vec_of!` : variadic with optional trailing comma

```rust
macro_rules! vec_of {
    ( $( $x:expr ),* $(,)? ) => {{
        let mut v = Vec::new();
        $( v.push($x); )*
        v
    }};
}

fn main() {
    let a: Vec<i32> = vec_of!();
    let b: Vec<i32> = vec_of!(1, 2, 3);
    let c: Vec<i32> = vec_of!(1, 2, 3,);  // trailing comma accepted
    assert_eq!(a, Vec::<i32>::new());
    assert_eq!(b, vec![1, 2, 3]);
    assert_eq!(c, vec![1, 2, 3]);
}
```

What this shows : `$( ... ),*` repetition, `$(,)?` optional trailing separator, brace-block expression as the transcriber.

---

## 3. `hash_map!` : key-value literal with two metavariables

```rust
use std::collections::HashMap;

macro_rules! hash_map {
    ( $( $k:expr => $v:expr ),* $(,)? ) => {{
        let mut m = HashMap::new();
        $( m.insert($k, $v); )*
        m
    }};
}

fn main() {
    let m = hash_map!{
        "one" => 1,
        "two" => 2,
    };
    assert_eq!(m["one"], 1);
}
```

What this shows : two metavariables `$k` and `$v` bound lockstep within one repetition group, literal `=>` token in the matcher.

---

## 4. `count_tts!` : classic TT-muncher (legacy pattern)

```rust
macro_rules! count_tts {
    () => { 0_usize };
    ( $head:tt $( $tail:tt )* ) => { 1_usize + count_tts!( $( $tail )* ) };
}

const N: usize = count_tts!(a b c d e);
fn main() { assert_eq!(N, 5); }
```

What this shows : base case first, recursive case prepends `$head` and recurses on the rest. NEVER use this pattern when Rust 1.86+ is available; prefer example 5.

---

## 5. `count_modern!` : metavariable expression (Rust 1.86+)

```rust
macro_rules! count_modern {
    ( $( $x:tt )* ) => { ${count($x)} };
}

const N: usize = count_modern!(a b c d e);
fn main() { assert_eq!(N, 5); }
```

What this shows : `${count($x)}` replaces the entire TT-munching recursion. Const-evaluatable, no recursion-limit risk.

---

## 6. `enumerate_idents!` : `${index()}` inside a repetition

```rust
macro_rules! enumerate_idents {
    ( $( $name:ident ),* $(,)? ) => {
        $(
            println!("{} = {}", ${index()}, stringify!($name));
        )*
    };
}

fn main() {
    enumerate_idents!(alpha, beta, gamma);
    // 0 = alpha
    // 1 = beta
    // 2 = gamma
}
```

What this shows : `${index()}` yields the current iteration index inside the surrounding `$( ... )*`.

---

## 7. Cross-crate macro with `$crate`

```rust
// Crate `mathlib` (lib.rs)
pub mod ops {
    pub fn add(a: i32, b: i32) -> i32 { a + b }
}

#[macro_export]
macro_rules! sum {
    ( $a:expr, $b:expr ) => { $crate::ops::add($a, $b) };
}
```

```rust
// Crate `consumer` (main.rs)
use mathlib::sum;

fn main() {
    assert_eq!(sum!(2, 3), 5);
}
```

What this shows : `$crate::ops::add` resolves to `mathlib::ops::add` from any consumer crate. Plain `crate::ops::add` would fail because `crate::` in a downstream context means `consumer::`.

---

## 8. Hygiene demonstration

```rust
let x = 1;

fn report() { println!("definition-site report()"); }

macro_rules! demo {
    () => {
        // `x` is the definition-site x (1)
        assert_eq!(x, 1);
        // `report` is the call-site report
        report();
    };
}

fn main() {
    let x = 999;
    fn report() { println!("call-site report()"); }
    demo!();   // assert with x=1, then prints "call-site report()"
}
```

What this shows : `x` (a local variable) resolves at the definition site; `report` (a function) resolves at the invocation site.

---

## 9. Pass-through with `:tt`

```rust
macro_rules! repeat3 {
    ( $body:tt ) => {{
        $body
        $body
        $body
    }};
}

fn main() {
    let mut count = 0;
    repeat3!({ count += 1; });
    assert_eq!(count, 3);
}
```

What this shows : `:tt` accepts one token tree (here a brace-block). The transcriber pastes it three times. Useful when the macro body is opaque to the macro author.

---

## 10. Multiple arms: matcher overloading

```rust
macro_rules! pair {
    ( $a:expr, $b:expr ) => { ($a, $b) };
    ( $a:expr )          => { ($a, $a) };
    ()                   => { ((), ()) };
}

fn main() {
    assert_eq!(pair!(1, 2), (1, 2));
    assert_eq!(pair!(7), (7, 7));
    assert_eq!(pair!(), ((), ()));
}
```

What this shows : three matcher arms separated by `;`. The first matching arm wins.

---

## 11. Edition 2024 `expr` widening (requires edition 2024)

```rust
// Cargo.toml:  edition = "2024"
macro_rules! capture {
    ( $e:expr ) => { stringify!($e) };
}

fn main() {
    assert_eq!(capture!(_), "_");
    assert_eq!(capture!(const { 1 + 2 }), "const { 1 + 2 }");
}
```

What this shows : in edition 2024, `expr` matches `_` and `const { ... }` at the top level. The same macro on `expr_2021` (or in a 2021 crate) rejects both call sites.

---

## 12. Nested repetition

```rust
macro_rules! groups {
    ( $( $name:ident : $( $val:expr ),* );* $(;)? ) => {
        $(
            let mut $name: Vec<i32> = Vec::new();
            $( $name.push($val); )*
        )*
    };
}

fn main() {
    groups!{
        a : 1, 2, 3;
        b : 10, 20;
        c : ;
    };
    assert_eq!(a, vec![1, 2, 3]);
    assert_eq!(b, vec![10, 20]);
    assert_eq!(c, Vec::<i32>::new());
}
```

What this shows : outer `;`-separated group, inner `,`-separated repetition. The transcriber mirrors the nesting exactly.

---

## 13. Compile-time error inside a matcher

```rust
macro_rules! require_two {
    ( $a:expr )          => { compile_error!("require_two! needs exactly two arguments"); };
    ( $a:expr, $b:expr ) => { ($a, $b) };
}

fn main() {
    let p = require_two!(1, 2);
    // require_two!(1); // would emit the compile_error at the call site
    assert_eq!(p, (1, 2));
}
```

What this shows : the built-in `compile_error!` macro produces a diagnostic with a custom message at the call site. ALWAYS prefer this over `panic!()` for invalid invocations because it fires at compile time.

---

## 14. Re-exporting an internal macro via `pub use`

```rust
// lib.rs
mod internal {
    macro_rules! my_macro { () => { println!("hello") }; }
    pub(crate) use my_macro;        // re-export to the crate
}

pub use internal::my_macro;          // re-export to downstream consumers
```

What this shows : edition-2018+ path-based macro re-export. No `#[macro_use]`, no `#[macro_export]`. Works because `my_macro!` is treated as an item once `pub(crate) use` brings it into the parent module.
