# rust-impl-no-std : methods reference

Complete inventory of the `core` / `alloc` / `std` split, the exact attribute signatures, and every `#[cfg]` predicate relevant to `no_std` work. Verified against the Rust Reference, the alloc crate docs, and the Rustonomicon.

---

## 1. The three-crate hierarchy

```
core   : language minimum, always present, NO heap, NO OS.
alloc  : heap-backed types, requires a global allocator. Re-exports nothing OS-bound.
std    : OS abstraction layer. Re-exports ALL of core and alloc, plus its own modules.
```

`std` is a strict superset: `std::vec::Vec` is literally `alloc::vec::Vec` re-exported. `std::option::Option` is `core::option::Option`. Writing `core::` / `alloc::` paths in a std crate is always valid; the reverse is not.

---

## 2. The `#![no_std]` crate attribute

| Property | Value |
|----------|-------|
| Kind | inner attribute (`#![...]`) |
| Location | crate root only (`lib.rs` / `main.rs`) |
| Effect | the crate does not link `std`; the prelude is taken from `core` |
| Conditional form | `#![cfg_attr(not(feature = "std"), no_std)]` for hybrid crates |

[Source: Rust Reference, names/preludes][ref-preludes]

The prelude swap per edition (verified against the Reference):

| Edition | Without `no_std` | With `#![no_std]` |
|---------|------------------|-------------------|
| 2015 | `std::prelude::rust_2015` | `core::prelude::rust_2015` |
| 2018 | `std::prelude::rust_2018` | `core::prelude::rust_2018` |
| 2021 | `std::prelude::rust_2021` | `core::prelude::rust_2021` |
| 2024 | `std::prelude::rust_2024` | `core::prelude::rust_2024` |

`std::prelude::rust_2015` and `rust_2018` have the same contents as `std::prelude::v1`. The `core` preludes contain the same fundamental items (`Option`, `Result`, `Iterator`, `Copy`, `Send`, `drop`, etc.) but NOT `Box`, `Vec`, `String`, `ToOwned`, `ToString` (those are alloc-provided and only re-added by the std prelude).

---

## 3. `extern crate alloc;`

| Property | Value |
|----------|-------|
| Form | `extern crate alloc;` at the crate root |
| Required when | a `#![no_std]` crate needs heap types |
| Not required in | std crates (std re-exports everything) |
| Conditional form | gate behind `#[cfg(feature = "alloc")]` in hybrid crates |
| Allocator | a `#[global_allocator]` must exist somewhere in the final artefact |

After `extern crate alloc;`, items are reached via `alloc::`:

```rust
use alloc::boxed::Box;
use alloc::vec::Vec;
use alloc::vec;            // the vec! macro
use alloc::string::String;
use alloc::format;         // the format! macro
use alloc::rc::Rc;
use alloc::sync::Arc;
use alloc::collections::BTreeMap;
use alloc::borrow::Cow;
```

---

## 4. `#[panic_handler]`

[Source: Rustonomicon, panic-handler][nomicon-ph]

Exact required signature:

```rust
fn(&core::panic::PanicInfo) -> !
```

| Constraint | Rule |
|------------|------|
| Argument | exactly one, of type `&core::panic::PanicInfo` |
| Return type | `!` (never type); the function must diverge |
| Frequency | exactly ONE in the dependency graph of a binary / dylib / cdylib |
| Required for | non-std binary, dylib, cdylib crates |
| Not for | library (`rlib`) crates : they MUST NOT define one |
| Diagnostic on duplicate | `error[E0152]: found duplicate lang item` / duplicate `panic_impl` |
| Diagnostic on missing | link error: `#[panic_handler]` function required, but not found |

`PanicInfo` methods available in no_std:

| Method | Returns | Notes |
|--------|---------|-------|
| `.message()` | `&core::panic::PanicMessage` | the formatted panic payload |
| `.location()` | `Option<&core::panic::Location>` | file / line / column |
| `.location().unwrap().file()` | `&str` | source file |
| `.location().unwrap().line()` | `u32` | line number |

`PanicInfo` implements `Display`, so `write!(serial, "{}", info)` works with a `core::fmt::Write` sink.

---

## 5. `#[global_allocator]`

[Source: Rust Embedded Book][embedded-book]

| Property | Value |
|----------|-------|
| Applies to | a `static` item whose type implements `core::alloc::GlobalAlloc` |
| Trait | `core::alloc::GlobalAlloc` (an `unsafe trait`) |
| Frequency | at most ONE per final artefact |
| Provided by std | std installs the system allocator automatically |
| Provided in no_std | the application must register one |

`GlobalAlloc` required methods (both `unsafe fn`):

```rust
unsafe trait GlobalAlloc {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8;
    unsafe fn dealloc(&self, ptr: *mut u8, layout: Layout);
    // provided, overridable:
    unsafe fn alloc_zeroed(&self, layout: Layout) -> *mut u8 { ... }
    unsafe fn realloc(&self, ptr: *mut u8, layout: Layout, new_size: usize) -> *mut u8 { ... }
}
```

`Layout` (`core::alloc::Layout`) carries `size()` and `align()`. Returning a null pointer from `alloc` signals allocation failure; the runtime then calls the allocation-error handler.

Common ready-made allocators:

| Crate | Target | Notes |
|-------|--------|-------|
| `embedded-alloc` | Cortex-M | linked-list / TLSF heap; needs `init()` before first use |
| `talc` | bare-metal / WASM | fast, configurable arenas |
| `wee_alloc` | WASM | tiny code size (no longer maintained; prefer `talc`/`lol_alloc`) |
| `linked_list_allocator` | bare-metal | simple, well-documented |

---

## 6. Lang items and `eh_personality`

| Lang item | Purpose | How to avoid needing it |
|-----------|---------|-------------------------|
| `panic_impl` | the `#[panic_handler]` | you always provide this in no_std binaries |
| `eh_personality` | drives stack unwinding on panic | set `panic = "abort"` in every profile |

Setting `panic = "abort"` in `[profile.dev]` and `[profile.release]` removes the need for `eh_personality` entirely. Defining `eh_personality` by hand requires `#![feature(lang_items)]` (nightly-only) and is almost never the right answer; abort is.

---

## 7. What lives in `core` (no allocation)

| Module | Key items |
|--------|-----------|
| `core::option` | `Option`, `Some`, `None` |
| `core::result` | `Result`, `Ok`, `Err` |
| `core::iter` | `Iterator`, `IntoIterator`, `DoubleEndedIterator`, all adapters |
| `core::fmt` | `Debug`, `Display`, `Write`, `Formatter`, `write!`, `writeln!` |
| `core::mem` | `size_of`, `align_of`, `swap`, `replace`, `take`, `drop`, `ManuallyDrop`, `MaybeUninit` |
| `core::ptr` | raw-pointer ops, `NonNull`, `addr_of!`, `addr_of_mut!` |
| `core::slice` | slice methods, `from_raw_parts` |
| `core::str` | `&str` methods, `from_utf8` |
| `core::cell` | `Cell`, `RefCell`, `OnceCell`, `UnsafeCell` |
| `core::sync::atomic` | `AtomicUsize`, `AtomicBool`, `AtomicPtr`, `Ordering` |
| `core::marker` | `PhantomData`, `Send`, `Sync`, `Sized`, `Copy`, `Unpin` |
| `core::cmp` | `Ord`, `PartialOrd`, `Eq`, `PartialEq`, `Ordering`, `min`, `max` |
| `core::ops` | `Add`, `Deref`, `Index`, `Drop`, `Fn`/`FnMut`/`FnOnce`, `Range` |
| `core::convert` | `From`, `Into`, `TryFrom`, `TryInto`, `AsRef` |
| `core::num` | `NonZeroU32`, `Wrapping`, `Saturating`, parsing helpers |
| `core::error` | `Error` trait : stable in no_std since Rust 1.81 |
| `core::panic` | `PanicInfo`, `Location`, `PanicMessage` |
| `core::hash` | `Hash`, `Hasher` (the traits; no `HashMap`) |
| `core::time` | `Duration` (NOT `Instant` / `SystemTime` : those are std) |

---

## 8. What `alloc` adds (heap, needs an allocator)

| Module | Key items |
|--------|-----------|
| `alloc::boxed` | `Box<T>` |
| `alloc::vec` | `Vec<T>`, the `vec!` macro |
| `alloc::string` | `String`, `ToString` |
| `alloc::rc` | `Rc<T>`, `rc::Weak` |
| `alloc::sync` | `Arc<T>`, `sync::Weak` |
| `alloc::collections` | `BTreeMap`, `BTreeSet`, `VecDeque`, `BinaryHeap`, `LinkedList` |
| `alloc::borrow` | `Cow`, `ToOwned` |
| `alloc::fmt` | `format!` macro (heap-allocating) |
| `alloc::ffi` | `CString` (the owned C string) |
| `alloc::slice` | `[T]::to_vec`, `concat`, `join` |
| `alloc::str` | `str::to_string`, `Box<str>` helpers |
| `alloc::task` | `Wake` trait for async wakers |

NOT in `alloc`: `HashMap`, `HashSet` (they need a hashing `RandomState` and were placed in `std`). Use the `hashbrown` crate with `default-features = false` : it is the exact implementation `std::collections::HashMap` is built on.

---

## 9. What `std` adds (OS-bound, unavailable in no_std)

| Module | Why it is std-only |
|--------|--------------------|
| `std::fs` | filesystem |
| `std::io` | OS I/O (`std::io::Write` differs from `core::fmt::Write`) |
| `std::net` | sockets |
| `std::process` | process spawning, `exit` |
| `std::thread` | OS threads |
| `std::env` | environment variables, args |
| `std::time::{Instant, SystemTime}` | OS clock (`Duration` is in `core::time`) |
| `std::sync::{Mutex, RwLock, Once, OnceLock, LazyLock}` | block on OS primitives |
| `std::collections::{HashMap, HashSet}` | need `RandomState` seeding |
| `std::println!`, `std::eprintln!`, `std::print!` | write to OS stdout/stderr |
| `std::panic::catch_unwind` | requires `panic = "unwind"` |

Note `core::sync::atomic` exists, but `core::sync` has NO `Mutex` / `RwLock`. For no_std synchronization use the `spin` crate, `critical-section`, or `embassy-sync`.

---

## 10. `#[cfg]` predicates for conditional code

| Predicate | True when |
|-----------|-----------|
| `#[cfg(feature = "std")]` | the `std` Cargo feature is enabled |
| `#[cfg(feature = "alloc")]` | the `alloc` Cargo feature is enabled |
| `#[cfg(not(feature = "std"))]` | `std` feature is OFF |
| `#[cfg(target_os = "none")]` | bare-metal target (no OS) |
| `#[cfg(target_arch = "arm")]` | ARM target |
| `#[cfg(target_arch = "wasm32")]` | WASM target |
| `#[cfg_attr(not(feature = "std"), no_std)]` | applies `#![no_std]` only when `std` is off |

`cfg(target_os = "none")` is the truest "am I on bare metal" check, but feature flags are preferred because they are explicit and testable from `cargo build --no-default-features`.

---

## 11. Embedded entry point (binary crates)

| Item | Provided by | Purpose |
|------|-------------|---------|
| `#![no_main]` | crate attribute | suppress the standard `main` shim |
| `#[entry]` | `cortex-m-rt` crate | marks the real entry function, signature `fn() -> !` |
| `#[exception]` | `cortex-m-rt` | exception handlers (`SysTick`, `HardFault`) |
| `#[interrupt]` | board PAC crate | named interrupt handlers |

A library crate never uses `#![no_main]` or `#[entry]`; only the final binary does.

---

## Reference links

- [ref-preludes]: https://doc.rust-lang.org/reference/names/preludes.html
- [alloc-docs]: https://doc.rust-lang.org/alloc/
- [nomicon-ph]: https://doc.rust-lang.org/nomicon/panic-handler.html
- [embedded-book]: https://doc.rust-lang.org/embedded-book/

[ref-preludes]: https://doc.rust-lang.org/reference/names/preludes.html
[alloc-docs]: https://doc.rust-lang.org/alloc/
[nomicon-ph]: https://doc.rust-lang.org/nomicon/panic-handler.html
[embedded-book]: https://doc.rust-lang.org/embedded-book/
