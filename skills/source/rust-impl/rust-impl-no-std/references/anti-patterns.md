# rust-impl-no-std : anti-patterns reference

Seven concrete `no_std` anti-patterns, each with the symptom, the compiler diagnostic, the root cause, and the exact fix.

---

## Anti-pattern 1 : Missing `#[panic_handler]`

### Symptom

A `#![no_std]` binary crate fails at link time.

```rust
#![no_std]
#![no_main]

#[cortex_m_rt::entry]
fn main() -> ! {
    loop {}
}
// no #[panic_handler] anywhere
```

### Diagnostic

```
error: `#[panic_handler]` function required, but not found
```

### Root cause

`std` normally supplies the panic handler. A `#![no_std]` binary, dylib, or cdylib has no such default; the developer must provide exactly one.

### Fix

Add a handler in the binary crate, or pull in a panic crate:

```rust
use core::panic::PanicInfo;

#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    loop {}
}
```

Or, in `Cargo.toml` add `panic-halt = "0.2"` and `extern crate panic_halt;` : its handler is picked up automatically.

ALWAYS define the handler in the BINARY crate, never in a library.

---

## Anti-pattern 2 : Duplicate `#[panic_handler]` (handler in a library)

### Symptom

A library defines its own `#[panic_handler]`. The moment a second one exists (the binary's, or another library's panic crate), linking fails.

```rust
// inside a reusable library crate : WRONG
#[panic_handler]
fn panic(_: &core::panic::PanicInfo) -> ! { loop {} }
```

### Diagnostic

```
error[E0152]: found duplicate lang item `panic_impl`
note: the lang item is first defined in crate `mylib`
note: ... and is subsequently defined in crate `panic_halt`
```

### Root cause

`#[panic_handler]` is an application-level choice. Exactly ONE must exist in the final dependency graph. A library that defines one forces that choice on every consumer and collides with any other panic crate.

### Fix

Remove the handler from the library. Libraries depend on `core` (and optionally `alloc`); the final binary owns the panic handler. If the library needs to test its own panic path, gate a handler behind `#[cfg(test)]` only, or rely on the std test harness.

---

## Anti-pattern 3 : `default = ["std"]` forgotten, library breaks all std consumers

### Symptom

A crate author makes a library no_std-friendly and writes:

```toml
[features]
# WRONG : std is opt-in but not default
std = []
```

Every existing std consumer's build breaks the instant they upgrade, because `std`-gated code (`std::io`, `HashMap`, ...) is now compiled out by default.

### Diagnostic

Downstream sees:

```
error[E0433]: failed to resolve: use of undeclared crate or module `std`
```

or missing functions that used to exist.

### Root cause

Cargo features must be ADDITIVE and the default set must contain what most users expect. Making `std` opt-in inverts that : the common case (a std application) silently loses functionality.

### Fix

```toml
[features]
default = ["std"]      # std users keep everything, no action needed
std     = ["alloc"]
alloc   = []
```

```rust
#![cfg_attr(not(feature = "std"), no_std)]
```

no_std consumers explicitly pass `--no-default-features`. ALWAYS make `default = ["std"]` for a hybrid library; NEVER write `default = []`.

---

## Anti-pattern 4 : `std::format!` / `std::println!` inside no_std code

### Symptom

```rust
#![no_std]

pub fn label(n: u32) -> &'static str {
    std::println!("n = {}", n);          // WRONG
    "done"
}
```

### Diagnostic

```
error[E0433]: failed to resolve: use of undeclared crate or module `std`
```

### Root cause

`std` is not linked in a `#![no_std]` crate. `println!` writes to OS stdout, which does not exist on bare metal. `format!` allocates and lives in `alloc`, not `core`.

### Fix

- For formatting into a sink: use `core::write!` / `core::writeln!` against a `core::fmt::Write` implementor (a serial port, a `heapless::String`).
- For an owned formatted string: ensure `extern crate alloc;` and use `alloc::format!` (heap required).
- There is no no_std `println!`. Use semihosting (`cortex-m-semihosting`), `defmt`, or a serial logger.

```rust
use core::fmt::Write;

let mut buf: heapless::String<32> = heapless::String::new();
let _ = write!(buf, "n = {}", n);        // no heap, no std
```

---

## Anti-pattern 5 : `vec![]` / `Vec` used without `extern crate alloc;`

### Symptom

```rust
#![no_std]

pub fn collect() -> Vec<u8> {            // WRONG : Vec not in scope
    let v = vec![1, 2, 3];               // WRONG : vec! not in scope
    v
}
```

### Diagnostic

```
error[E0433]: failed to resolve: use of undeclared type `Vec`
error: cannot find macro `vec` in this scope
```

### Root cause

In a `#![no_std]` crate the prelude comes from `core`, which has no `Vec` and no `vec!` macro. Those live in `alloc`, and `alloc` is not linked unless explicitly opted into.

### Fix

```rust
#![no_std]
extern crate alloc;

use alloc::vec::Vec;
use alloc::vec;            // brings the vec! macro into scope

pub fn collect() -> Vec<u8> {
    vec![1, 2, 3]
}
```

The crate now requires a `#[global_allocator]` somewhere in the final binary.

---

## Anti-pattern 6 : Depending on a crate without checking `default-features`

### Symptom

A no_std crate adds a dependency that looks no_std-capable:

```toml
[dependencies]
serde = "1"                # WRONG : default features pull in std
```

The crate suddenly fails to build for `thumbv7em-none-eabihf`.

### Diagnostic

```
error[E0463]: can't find crate for `std`
  = note: the `thumbv7em-none-eabihf` target may not support the standard library
```

### Root cause

Most crates enable a `std` feature by default. A transitive dependency with `std` enabled drags `std` back in, defeating `#![no_std]` even though the local crate never names `std`.

### Fix

Disable default features and opt into only what is needed:

```toml
[dependencies]
serde = { version = "1", default-features = false, features = ["derive"] }
```

ALWAYS audit every dependency's feature flags before adding it to a no_std crate. Run `cargo tree -e features` to see which crate re-enables `std`. The build error itself is the late signal; the manifest audit is the early one.

---

## Anti-pattern 7 : Assuming `HashMap` is reachable via `alloc`

### Symptom

```rust
#![no_std]
extern crate alloc;

use alloc::collections::HashMap;         // WRONG : no such item
```

### Diagnostic

```
error[E0432]: unresolved import `alloc::collections::HashMap`
  no `HashMap` in `collections`
```

### Root cause

`alloc::collections` contains only the ordered / sequence collections : `BTreeMap`, `BTreeSet`, `VecDeque`, `BinaryHeap`, `LinkedList`. `HashMap` and `HashSet` live in `std::collections` because they depend on `RandomState` for hash-DoS-resistant seeding, which needs an OS entropy source.

### Fix

Two options:

1. If an ordered map is acceptable, use `alloc::collections::BTreeMap`.
2. For a true hash map, depend on `hashbrown` (the exact implementation `std::collections::HashMap` is built on) with default features off:

```toml
[dependencies]
hashbrown = { version = "0.15", default-features = false }
```

```rust
use hashbrown::HashMap;
```

`hashbrown` requires `alloc` but not `std`, and lets you supply a deterministic hasher instead of `RandomState`.

---

## Quick remediation table

| Anti-pattern | Diagnostic | Fix |
|--------------|-----------|-----|
| Missing panic handler | `#[panic_handler]` function required | add one in the binary crate |
| Duplicate panic handler | `E0152` duplicate lang item `panic_impl` | remove handler from libraries |
| `default = []` hybrid | downstream `E0433` `std` not found | `default = ["std"]` |
| `std::format!` in no_std | `E0433` undeclared `std` | `core::write!` or `alloc::format!` |
| `Vec` without alloc | `E0433` undeclared type `Vec` | `extern crate alloc; use alloc::vec::Vec;` |
| Transitive std-enable | `E0463` can't find crate `std` | `default-features = false` on the dep |
| `HashMap` from alloc | `E0432` no `HashMap` in `collections` | `BTreeMap` or `hashbrown` crate |
