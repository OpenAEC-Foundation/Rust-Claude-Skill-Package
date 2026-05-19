# Pattern matching anti-patterns

Real mistakes that surface in compiler errors, code review, and clippy lints. Each entry shows the failing shape, the compiler reaction, and the fix.

---

## AP-1 : missing `_` arm on a `#[non_exhaustive]` enum

```rust
// External crate
#[non_exhaustive]
pub enum Status { Ok, Pending, Failed }

// User crate
match status {
    Status::Ok      => println!("ok"),
    Status::Pending => println!("pending"),
    Status::Failed  => println!("failed"),
}
```

Compiler : E0004 "non-exhaustive patterns: `_` not covered".

Why : `#[non_exhaustive]` tells downstream crates "more variants may exist in future minor versions". The compiler refuses to assume the enum is closed.

Fix :

```rust
match status {
    Status::Ok      => println!("ok"),
    Status::Pending => println!("pending"),
    Status::Failed  => println!("failed"),
    _               => println!("unknown future variant"),
}
```

ALWAYS add `_` for external `#[non_exhaustive]` enums. For enums defined in the SAME crate, prefer no `_` so adding a variant forces every match site to be updated.

---

## AP-2 : `let else` body that does not diverge

```rust
let Some(value) = optional else {
    eprintln!("no value");
};
use_value(value);
```

Compiler : E0617 / "`else` clause of `let else` does not diverge".

Why : after the `else` block, `value` MUST be in scope. If the block can fall through, `value` would be undefined.

Fix : end the `else` block with a diverging expression.

```rust
let Some(value) = optional else {
    eprintln!("no value");
    return;                        // or break, continue, panic!, unreachable!()
};
use_value(value);
```

NEVER write `else { /* maybe handle, maybe not */ }` — the compiler rejects it.

---

## AP-3 : nested `if let` instead of `if let` chain (edition 2024)

```rust
// edition 2024, Rust 1.88+ -- works but unidiomatic
if let Some(user) = lookup(id) {
    if user.is_active {
        if let Some(email) = user.email {
            send(email);
        }
    }
}
```

Why this is bad : rightward drift, harder to spot the failure modes, fragile to add another condition.

Fix : `if let` chain.

```rust
if let Some(user) = lookup(id)
    && user.is_active
    && let Some(email) = user.email
{
    send(email);
}
```

Use this ONLY on edition 2024 with Rust 1.88+. On older toolchains, fall back to `let else` or nested `if let`.

---

## AP-4 : explicit `ref` in arm pattern instead of `&` at scrutinee

```rust
match value {
    ref x => println!("{x}"),
}
```

Why this is bad : works, but unidiomatic since RFC 2005. Readers expect the scrutinee to control move-vs-borrow.

Fix :

```rust
match &value {
    x => println!("{x}"),
}
```

Match ergonomics inserts the appropriate binding mode automatically. Reserve `ref` for cases where you cannot reshape the scrutinee (typically inside complex destructures).

---

## AP-5 : or-pattern binds variables of different types

```rust
enum Either {
    Left(i32),
    Right(String),
}

match e {
    Either::Left(n) | Either::Right(n) => println!("{n}"),
}
```

Compiler : E0409 "variable `n` is bound inconsistently across alternatives".

Why : `n` is `i32` in one alternative and `String` in the other. Or-patterns require **identical bindings with identical types**.

Fix : either split the arms or convert :

```rust
match e {
    Either::Left(n)  => println!("{n}"),
    Either::Right(s) => println!("{s}"),
}

// or, if both have an unrelated common projection:
match e {
    Either::Left(n)  => println!("{}", n.to_string()),
    Either::Right(s) => println!("{s}"),
}
```

---

## AP-6 : omitting `..` when destructuring a struct with extra fields

```rust
struct Config { host: String, port: u16, tls: bool, timeout: u64 }

let Config { host, port } = config;
```

Compiler : E0027 "pattern does not mention fields `tls`, `timeout`".

Why : the compiler requires every field to be either named or ignored, so adding a new field to `Config` does not silently change the meaning of existing destructures.

Fix : add `..`.

```rust
let Config { host, port, .. } = config;
```

ALWAYS use `..` when you intentionally ignore fields. Omitting it is never intentional — the compiler will tell you so.

---

## AP-7 : trusting guards for exhaustiveness

```rust
match n {
    x if x < 0  => "negative",
    x if x == 0 => "zero",
    x if x > 0  => "positive",
}
```

Compiler : E0004 "non-exhaustive patterns".

Why : the compiler does NOT analyse guard expressions for completeness. It treats each guarded arm as "may fail to match" and requires a fallback.

Fix : either remove guards, or add a fallback.

```rust
match n {
    x if x < 0 => "negative",
    0          => "zero",
    _          => "positive",
}
```

ALWAYS provide a non-guarded fallback when using guards.

---

## AP-8 : forgetting that `if let` chains need edition 2024 AND Rust 1.88+

```rust
// edition 2021 toolchain
if let Some(a) = x && let Some(b) = y {
    use_both(a, b);
}
```

Compiler : "`let` expressions in this position are unstable" or "expected expression, found let statement".

Why : `if let` chains were stabilized in **Rust 1.88.0** (2025-06-26) and are gated on **edition 2024**. They depend on the edition 2024 `if let` temporary scope change.

Fix : migrate to edition 2024 with `cargo fix --edition`, ensure MSRV is at least 1.88, OR use `let else` / nested `if let`.

```rust
// works on any edition / version :
let Some(a) = x else { return; };
let Some(b) = y else { return; };
use_both(a, b);
```

---

## AP-9 : `while let` on an ordinary iterator instead of `for`

```rust
let mut iter = vec.iter();
while let Some(item) = iter.next() {
    process(item);
}
```

Why this is bad : verbose, manual, and Clippy flags it as `while_let_on_iterator`.

Fix :

```rust
for item in &vec {
    process(item);
}
```

Reserve `while let` for sources that are NOT `Iterator`s (pop_front, Receiver::recv, peekable's next_if).

---

## AP-10 : assuming `match` arm order does not matter

```rust
fn classify(n: i32) -> &'static str {
    match n {
        _       => "anything",      // catches everything
        0       => "zero",          // unreachable
        1..=10  => "small",         // unreachable
    }
}
```

Compiler : warning "unreachable pattern".

Why : `match` arms are evaluated **top to bottom**, first matching arm wins. A wildcard placed first shadows every following arm.

Fix : place the wildcard last.

```rust
fn classify(n: i32) -> &'static str {
    match n {
        0      => "zero",
        1..=10 => "small",
        _      => "anything",
    }
}
```

ALWAYS order arms from most specific to least specific.

---

## AP-11 : float literal in pattern

```rust
match x {
    1.0 => println!("one"),
    _   => println!("other"),
}
```

Compiler : warning "floating-point types cannot be used in patterns" (deprecated; removal planned).

Why : float equality is unreliable. NaN, denormals, and inexact representations make `==` unsafe.

Fix : use a guard.

```rust
match x {
    x if (x - 1.0).abs() < f64::EPSILON => println!("one"),
    _                                   => println!("other"),
}
```

NEVER use a float literal as a pattern. ALWAYS use a guard with an epsilon comparison or convert to a typed comparison.

---

## AP-12 : ignoring exclusive range support (1.80+) and writing manual guards

```rust
match n {
    x if x >= 0 && x < 10  => "single digit",
    x if x >= 10 && x < 100 => "two digits",
    _                       => "more",
}
```

Why : verbose; harder to read; loses exhaustiveness benefits.

Fix : exclusive range patterns (stable in Rust 1.80).

```rust
match n {
    0..10   => "single digit",
    10..100 => "two digits",
    _       => "more",
}
```

ALWAYS prefer range patterns on Rust 1.80+ for half-open ranges.
