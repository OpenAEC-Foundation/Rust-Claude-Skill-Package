# Runtime Panic Methods and Knobs

API reference for panic-related macros, safe arithmetic, safe indexing,
`catch_unwind`, process termination, and the profile settings that govern
panic behavior. Verified against the Rust standard library and the Cargo Book
(Rust 1.85+, edition 2024).

## Panic and Assert Macros

| Macro | Panics when | Build sensitivity |
|-------|-------------|-------------------|
| `panic!("msg")` | Always when reached | All builds |
| `unreachable!()` | Always when reached | All builds |
| `todo!()` | Always when reached | All builds |
| `unimplemented!()` | Always when reached | All builds |
| `assert!(cond)` | `cond` is false | All builds |
| `assert_eq!(a, b)` | `a != b` | All builds |
| `assert_ne!(a, b)` | `a == b` | All builds |
| `debug_assert!(cond)` | `cond` is false | Only when `debug-assertions` on |
| `debug_assert_eq!(a, b)` | `a != b` | Only when `debug-assertions` on |
| `debug_assert_ne!(a, b)` | `a == b` | Only when `debug-assertions` on |

`unreachable!()` documents a logically impossible state. `todo!()` and
`unimplemented!()` both panic; `todo!()` signals "will implement",
`unimplemented!()` signals "intentionally absent".

## Option / Result Extraction

| Method | On the success case | On the failure case |
|--------|---------------------|---------------------|
| `.unwrap()` | Returns the value | PANICS (generic message) |
| `.expect("why")` | Returns the value | PANICS with `"why"` |
| `.unwrap_or(default)` | Returns the value | Returns `default` (no panic) |
| `.unwrap_or_else(\|\| ...)` | Returns the value | Computes a fallback (no panic) |
| `.unwrap_or_default()` | Returns the value | Returns `T::default()` (no panic) |
| `?` operator | Unwraps the value | Returns the error from the function |

`Result::expect` includes the `Err` value in the panic message;
`Result::unwrap` also prints it. `Option::unwrap`/`expect` cannot, there is no
payload in `None`.

## Safe Indexing

| Form | Returns | Out-of-bounds behavior |
|------|---------|------------------------|
| `v[i]` | `T` (the element) | PANICS: `index out of bounds` |
| `v.get(i)` | `Option<&T>` | Returns `None` |
| `v.get_mut(i)` | `Option<&mut T>` | Returns `None` |
| `v.first()` / `v.last()` | `Option<&T>` | Returns `None` on empty |
| `v.get(a..b)` | `Option<&[T]>` | Returns `None` if the range is invalid |
| `s.chars().nth(i)` | `Option<char>` | Returns `None` past the end |

`v[a..b]` (range indexing) also panics on an invalid range; `v.get(a..b)`
returns `Option`. String byte-indexing `s[i]` does not compile; slice by a
byte range `s[a..b]` and that panics if `a`/`b` are not char boundaries.

## Checked Integer Arithmetic

Every operation exists for all integer types as `checked_*`, `saturating_*`,
`wrapping_*`, `overflowing_*` (`add`, `sub`, `mul`, `div`, `rem`, `neg`,
`pow`, `shl`, `shr`).

| Family | Signature pattern | Overflow behavior |
|--------|-------------------|-------------------|
| `checked_add` | `fn(self, T) -> Option<T>` | `None` on overflow |
| `saturating_add` | `fn(self, T) -> T` | Clamps to `T::MAX` / `T::MIN` |
| `wrapping_add` | `fn(self, T) -> T` | Wraps modulo `2^bits` |
| `overflowing_add` | `fn(self, T) -> (T, bool)` | `(wrapped, did_overflow)` |

| Need | Use |
|------|-----|
| Overflow is an error to surface | `checked_add` then `?` or `match` |
| Counter / meter that should cap | `saturating_add` |
| Hashing, checksums, ring buffers | `wrapping_add` (intentional wrap) |
| Want both result and a flag | `overflowing_add` |
| Want a panic in release too | plain `+` and `overflow-checks = true` |

`checked_div` returns `None` on a zero divisor; `checked_rem` likewise. Plain
integer `/` and `%` panic on a zero divisor in every build.

## std::panic

| Item | Signature | Purpose |
|------|-----------|---------|
| `catch_unwind` | `fn(F) -> Result<R, Box<dyn Any + Send>>` | Run `F`, capture an unwinding panic |
| `AssertUnwindSafe` | `struct AssertUnwindSafe<T>(pub T)` | Assert a value is unwind-safe |
| `UnwindSafe` | marker trait | Bound required by `catch_unwind` |
| `set_hook` | `fn(Box<dyn Fn(&PanicHookInfo)>)` | Replace the panic message printer |
| `take_hook` | `fn() -> Box<dyn Fn(...)>` | Retrieve the current hook |

`catch_unwind` catches ONLY unwinding panics. Under `panic = "abort"` it cannot
catch anything; the process dies. Dropping the `Err` payload can itself panic,
so handle it without forcing a drop in a panic-sensitive context.

## std::process Termination

| Item | Signature | Drop of locals | atexit handlers |
|------|-----------|----------------|-----------------|
| `exit` | `fn(i32) -> !` | NOT run | Run |
| `abort` | `fn() -> !` | NOT run | NOT run (SIGABRT) |
| return from `main` | `-> ()` / `ExitCode` / `Result` | Run | Run |

`process::exit` ends the process cleanly with a code; `process::abort` ends it
immediately via `SIGABRT`. To run all destructors, return from `main` instead
of calling `exit`.

## Profile Settings (Cargo.toml)

| Setting | dev default | release default | Effect |
|---------|-------------|-----------------|--------|
| `debug-assertions` | `true` | `false` | Enables `debug_assert!` and `cfg(debug_assertions)` |
| `overflow-checks` | `true` | `false` | Panic on integer overflow when `true` |
| `panic` | `"unwind"` | `"unwind"` | `"unwind"` runs `Drop`; `"abort"` does not |

When `overflow-checks` is not set explicitly it follows `debug-assertions`.
Set either independently per profile:

```toml
[profile.release]
overflow-checks = true   # keep overflow panics in release
panic = "abort"          # smaller binary, no unwinding, no Drop on panic
debug = "line-tables-only"  # keep backtraces working
```

Tests, benchmarks, build scripts, and proc macros ignore the `panic` setting
and always use `unwind`.

## Backtrace Environment Variables

| Value | Output |
|-------|--------|
| `RUST_BACKTRACE` unset / `0` | No backtrace, message only |
| `RUST_BACKTRACE=1` | Concise backtrace, std machinery trimmed |
| `RUST_BACKTRACE=full` | Verbose backtrace, every frame |

A backtrace needs debug info. `strip = "symbols"` removes symbol names; keep
`debug = "line-tables-only"` (or higher) for usable release backtraces.
