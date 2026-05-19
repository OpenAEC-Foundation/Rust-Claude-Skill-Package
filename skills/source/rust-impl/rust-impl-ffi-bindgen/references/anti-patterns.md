# rust-impl-ffi-bindgen : anti-patterns

Seven mandatory mistakes plus six more drawn from real GitHub issues and clippy warnings. Each entry follows the format : symptom -> why it fails -> fix.

---

## 1. Bare `extern "C" { ... }` in edition 2024

```rust
// COMPILE ERROR (edition 2024)
extern "C" {
    fn strlen(p: *const std::ffi::c_char) -> usize;
}
```

Why it fails : Rust 2024 mandates the `unsafe` keyword on every extern block. The compiler rejects the pre-2024 form. Older editions emit a future-compat warning.

Fix :

```rust
unsafe extern "C" {
    fn strlen(p: *const std::ffi::c_char) -> usize;
}
```

---

## 2. Plain `#[no_mangle]` without the `#[unsafe(...)]` wrapper

```rust
// COMPILE ERROR (edition 2024) or future-compat warning earlier.
#[no_mangle]
pub extern "C" fn rust_init() { }
```

Why it fails : `no_mangle`, `link_section`, and `export_name` all break global invariants (symbol uniqueness, section placement). Rust 1.82 made these "unsafe attributes" and edition 2024 made the wrapper mandatory.

Fix :

```rust
#[unsafe(no_mangle)]
pub extern "C" fn rust_init() { }
```

---

## 3. Exposing a Rust type without `#[repr(C)]`

```rust
// Wrong: default repr is unspecified; field order, size, padding can change.
pub struct Vec2 { x: f64, y: f64 }

unsafe extern "C" {
    fn c_takes_vec2(v: Vec2);  // ABI undefined.
}
```

Why it fails : `#[repr(Rust)]` (the default) is explicitly unspecified by the language. The compiler may reorder fields or pick different padding between releases, breaking ABI silently.

Fix : add `#[repr(C)]` to every type that crosses the boundary, or use `#[repr(transparent)]` for single-field newtypes whose ABI must match the inner type.

```rust
#[repr(C)]
pub struct Vec2 { pub x: f64, pub y: f64 }
```

---

## 4. Passing a Rust `&str` directly to C as `*const c_char`

```rust
// BUG: not NUL-terminated.
let s = "hello";
unsafe { c_takes_string(s.as_ptr() as *const std::ffi::c_char) }; // segfault
```

Why it fails : `&str` does not have a trailing `\0`. The C function reads past the slice end until it stumbles on a null byte or causes a fault.

Fix : convert through `CString` and keep it alive for the duration of the call.

```rust
use std::ffi::CString;
let owned = CString::new("hello")?;
unsafe { c_takes_string(owned.as_ptr()) };
// `owned` MUST live until c_takes_string returns; do not drop early.
```

---

## 5. Storing a Rust closure with captures as an FFI callback

```rust
let counter = std::cell::Cell::new(0u32);
// COMPILE ERROR: closure with capture is not coercible to fn pointer.
let cb: extern "C" fn(i32) = |x| { counter.set(counter.get() + 1); let _ = x; };
```

Why it fails : Rust closures with captures are anonymous struct types, not function pointers. Their layout has no stable C ABI. Even when an empty-captures closure can coerce, the type-erased `Box<dyn Fn>` form is layout-incompatible with `extern "C" fn`.

Fix : split state from code. Use `extern "C" fn(..., *mut c_void)` plus a `void*` user-data parameter that points to a `#[repr(C)]` struct holding the captures.

```rust
#[repr(C)]
struct State { counter: u32 }
extern "C" fn on_event(_x: i32, ctx: *mut std::ffi::c_void) {
    let s = unsafe { &mut *(ctx as *mut State) };
    s.counter = s.counter.saturating_add(1);
}
```

---

## 6. Using `RawFd` (`i32`) in an API that owns the fd

```rust
// Smelly: ownership is unclear. Who calls close()?
pub struct Connection {
    socket: std::os::fd::RawFd,
    addr: std::net::SocketAddr,
}
```

Why it fails : `RawFd` is `Copy` with no `Drop`. Two copies can `close()` the same fd, the OS may reuse the fd number, and a third party then accidentally operates on the new owner's fd. This is the canonical Unix double-close bug.

Fix : use `OwnedFd` for ownership, `BorrowedFd<'_>` for non-owning borrows, and `AsFd` for generic input.

```rust
use std::os::fd::OwnedFd;
pub struct Connection {
    socket: OwnedFd,                // Drop closes the fd exactly once
    addr: std::net::SocketAddr,
}
```

---

## 7. Forgetting Drop for foreign-allocated resources

```rust
pub fn make_buffer(n: usize) -> *mut u8 {
    unsafe { libc::malloc(n) as *mut u8 }  // returned to safe Rust code: leak waiting to happen
}
```

Why it fails : the buffer escapes Rust's RAII. Any panic between allocation and the user's manual `libc::free` skips the deallocation. Callers forget to free or free with the wrong allocator.

Fix : wrap in a type whose `Drop` calls the matching C deallocator.

```rust
pub struct CBuf { ptr: *mut u8, len: usize }
impl Drop for CBuf {
    fn drop(&mut self) {
        // SAFETY: ptr came from libc::malloc.
        unsafe { libc::free(self.ptr as *mut _) };
    }
}
```

---

## 8. Mixing allocators : Rust `Box` freed by C `free`

```rust
// Rust side:
let b = Box::new([0u8; 1024]);
let p = Box::into_raw(b) as *mut u8;
unsafe { c_takes_ownership(p) };
// In C: free(p);  <-- UB!
```

Why it fails : Rust's `Box` uses the Rust global allocator. C's `free` uses the system allocator. On most platforms these alias today (`malloc`/`free`), but the language does not guarantee it; on Windows MSVC or with a custom `#[global_allocator]` they diverge.

Fix : never let the C side `free` a Rust-allocated pointer. Provide a Rust-side free function for every Rust-allocator pointer you expose.

```rust
#[unsafe(no_mangle)]
pub unsafe extern "C" fn mylib_buffer_free(p: *mut u8, len: usize) {
    if p.is_null() { return; }
    drop(unsafe { Vec::from_raw_parts(p, len, len) });
}
```

---

## 9. `unsafe extern` block without `unsafe_op_in_unsafe_fn` discipline

```rust
unsafe extern "C" {
    fn dangerous(p: *mut u8);
}

// edition 2024 warn-by-default.
unsafe fn wrapper(p: *mut u8) {
    dangerous(p);     // warn: operation requires unsafe block
}
```

Why it fails : edition 2024 makes `unsafe_op_in_unsafe_fn` warn-by-default. Operations that require `unsafe` must be wrapped in an `unsafe { ... }` block even inside an `unsafe fn` body. This forces a soundness comment local to each call.

Fix :

```rust
unsafe fn wrapper(p: *mut u8) {
    // SAFETY: caller guarantees p is non-null and valid for write.
    unsafe { dangerous(p) };
}
```

---

## 10. Multiple `-sys` crates linking the same native library

```toml
# Crate A: zstd-sys version 0.1
# Crate B: zstd-sys-fork version 0.2
# Both have:
[package]
name = "..."
links = "zstd"
```

Why it fails : Cargo enforces a uniqueness rule : at most one crate in any compilation graph may declare `links = "zstd"`. With two, `cargo build` aborts with a *links collision* error. The rule exists because two crates linking the same native library can disagree on the version and produce silent ODR violations.

Fix : depend on a single canonical `-sys` crate (e.g. `zstd-sys`) and let the safe wrapper crates consume it. Never fork a `-sys` crate without renaming the `links` key and renaming the symbols too.

---

## 11. Panicking across an `extern "C"` boundary

```rust
#[unsafe(no_mangle)]
pub extern "C" fn rust_compute(x: i32) -> i32 {
    assert!(x >= 0, "negative");  // panics: aborts the C caller's process
    x * 2
}
```

Why it fails : since Rust 1.81, an uncaught panic in an `extern "C"` function aborts the process. Pre-1.81 it was undefined behavior (unwinding into a C frame). Either way, the C caller cannot recover.

Fix : wrap the body in `catch_unwind` and translate to a status code. Use `extern "C-unwind"` (stable since 1.71) only if both sides of the boundary speak the same unwinding ABI.

```rust
use std::panic::{AssertUnwindSafe, catch_unwind};

#[unsafe(no_mangle)]
pub extern "C" fn rust_compute(x: i32, out: *mut i32) -> i32 {
    let r = catch_unwind(AssertUnwindSafe(|| {
        assert!(x >= 0);
        x * 2
    }));
    match r {
        Ok(v) => { unsafe { *out = v }; 0 }
        Err(_) => -1, // panic translated to error code
    }
}
```

---

## 12. Letting the `CString` drop while C still holds the pointer

```rust
fn pass(s: &str) {
    let owned = std::ffi::CString::new(s).unwrap();
    unsafe { c_remembers_pointer(owned.as_ptr()) };
} // owned dropped here; c-side now holds a dangling pointer
```

Why it fails : `CString::as_ptr()` returns a pointer borrowed from the `CString`'s heap allocation. When the `CString` is dropped, the allocation is freed; the C side's pointer becomes dangling. If C uses the pointer later (asynchronously, on another thread, from a queued event), the access is UB.

Fix options :
- If C remembers the pointer beyond the call, use `CString::into_raw` to transfer ownership; pair with a Rust-exposed free function that calls `CString::from_raw`.
- If C does not remember, ensure the `CString` outlives the call by binding it to a variable in a scope that lives long enough.

```rust
let owned = CString::new(s)?;
unsafe { c_remembers_pointer(owned.into_raw()) }; // transfer to C
// C must call mylib_cstring_free when done.

#[unsafe(no_mangle)]
pub unsafe extern "C" fn mylib_cstring_free(p: *mut std::ffi::c_char) {
    if p.is_null() { return; }
    drop(unsafe { std::ffi::CString::from_raw(p) });
}
```

---

## 13. Transmuting between data pointers and function pointers

```rust
// UB on platforms where fn pointers and data pointers differ in size or repr.
let p: *mut () = 0x1000 as *mut ();
let f: extern "C" fn() = unsafe { std::mem::transmute(p) };
```

Why it fails : Rust does not guarantee that `*const T` and `extern "C" fn(...)` have the same representation. On most modern targets they happen to coincide (both pointer-sized), but on segmented or Harvard-architecture targets they do not. `transmute` between them is implementation-defined at best, undefined at worst.

Fix : never round-trip a function pointer through a data pointer. If a C API requires a `void*` user-data parameter, store the data there and keep the function pointer in its own slot. If you must store an `extern "C" fn` opaquely, use `*const ()` only on targets where this is documented to work, with a `#[cfg]` gate and a clearly-marked SAFETY comment.

```rust
// CORRECT: keep function pointer and data pointer in separate slots.
struct Hook {
    callback: extern "C" fn(*mut std::ffi::c_void),
    user: *mut std::ffi::c_void,
}
```

---

## 14. Forgetting `cargo:rerun-if-changed` in build.rs

```rust
// build.rs missing rerun-if-changed
fn main() {
    bindgen::Builder::default().header("wrapper.h").generate().unwrap()
        .write_to_file(/* ... */).unwrap();
}
```

Why it fails : Cargo's default heuristic is to rerun `build.rs` only when its own source changes. Editing `wrapper.h` or a header it includes does NOT trigger a rebuild, and the generated `bindings.rs` is silently stale.

Fix : emit `cargo:rerun-if-changed` for every header file the binding depends on. `bindgen::CargoCallbacks::new()` emits these automatically for files clang transitively included.

```rust
println!("cargo:rerun-if-changed=wrapper.h");
let b = bindgen::Builder::default()
    .header("wrapper.h")
    .parse_callbacks(Box::new(bindgen::CargoCallbacks::new()))
    .generate()?;
```

---

## 15. Reading a `#[repr(packed)]` field via `&`

```rust
#[repr(C, packed)]
struct Header { magic: u32, len: u64 }

let h = Header { magic: 0xDEAD_BEEF, len: 1024 };
let r = &h.len;  // COMPILE ERROR (or UB if forced via unsafe): unaligned reference
```

Why it fails : packed fields are not guaranteed to be aligned. Forming a reference to an unaligned location is undefined behavior, and since Rust 1.82 the compiler refuses the syntax outright.

Fix : use raw-pointer syntax to read packed fields without going through an aligned reference.

```rust
let p: *const u64 = &raw const h.len;
// SAFETY: unaligned read is valid via read_unaligned.
let v = unsafe { p.read_unaligned() };
```
