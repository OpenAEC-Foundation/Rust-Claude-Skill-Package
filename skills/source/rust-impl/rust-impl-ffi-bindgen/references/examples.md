# rust-impl-ffi-bindgen : examples

Self-contained, copy-pasteable end-to-end examples. Every snippet uses edition 2024 (`unsafe extern`, `#[unsafe(no_mangle)]`).

---

## Example 1 : a `-sys` crate with bindgen + a safe wrapper

The convention : one `-sys` crate per native library, holding only the raw bindings; a separate wrapper crate exposes a safe Rust API.

### Layout

```text
zstd-sys/
  Cargo.toml
  build.rs
  wrapper.h
  src/lib.rs
zstd-rs/
  Cargo.toml
  src/lib.rs
```

### `zstd-sys/Cargo.toml`

```toml
[package]
name = "zstd-sys"
version = "0.1.0"
edition = "2024"
links = "zstd"          # uniqueness: only one crate links zstd in any graph

[build-dependencies]
bindgen = "0.71"
pkg-config = "0.3"
```

### `zstd-sys/wrapper.h`

```c
#include <zstd.h>
```

### `zstd-sys/build.rs`

```rust
use std::env;
use std::path::PathBuf;

fn main() {
    let lib = pkg_config::Config::new()
        .atleast_version("1.5")
        .probe("libzstd")
        .expect("libzstd not found via pkg-config");

    // Re-run if the wrapper or any system include changes.
    println!("cargo:rerun-if-changed=wrapper.h");
    for path in &lib.include_paths {
        println!("cargo:rerun-if-changed={}", path.display());
    }

    let bindings = bindgen::Builder::default()
        .header("wrapper.h")
        .clang_args(lib.include_paths.iter().map(|p| format!("-I{}", p.display())))
        .allowlist_function("ZSTD_.*")
        .allowlist_type("ZSTD_.*")
        .allowlist_var("ZSTD_.*")
        .derive_default(true)
        .size_t_is_usize(true)
        .parse_callbacks(Box::new(bindgen::CargoCallbacks::new()))
        .generate()
        .expect("bindgen failed");

    let out = PathBuf::from(env::var("OUT_DIR").unwrap());
    bindings
        .write_to_file(out.join("bindings.rs"))
        .expect("write bindings");
}
```

### `zstd-sys/src/lib.rs`

```rust
#![allow(non_camel_case_types, non_snake_case, non_upper_case_globals)]
include!(concat!(env!("OUT_DIR"), "/bindings.rs"));
```

### `zstd-rs/src/lib.rs` (the safe wrapper)

```rust
use std::ffi::c_void;
use thiserror::Error;
use zstd_sys as ffi;

#[derive(Debug, Error)]
pub enum CompressError {
    #[error("zstd error: {0}")]
    Zstd(String),
}

pub fn compress(input: &[u8], level: i32) -> Result<Vec<u8>, CompressError> {
    let bound = unsafe { ffi::ZSTD_compressBound(input.len()) };
    let mut out = vec![0u8; bound];
    let written = unsafe {
        ffi::ZSTD_compress(
            out.as_mut_ptr() as *mut c_void,
            out.len(),
            input.as_ptr() as *const c_void,
            input.len(),
            level,
        )
    };
    // ZSTD returns an error code with `ZSTD_isError`; check before truncating.
    if unsafe { ffi::ZSTD_isError(written) } != 0 {
        let msg_ptr = unsafe { ffi::ZSTD_getErrorName(written) };
        let msg = unsafe { std::ffi::CStr::from_ptr(msg_ptr) }
            .to_string_lossy()
            .into_owned();
        return Err(CompressError::Zstd(msg));
    }
    out.truncate(written);
    Ok(out)
}
```

The wrapper crate is the only safe surface anyone should depend on. The `-sys` crate is an implementation detail.

---

## Example 2 : a Rust library exposed to C via cbindgen

### Layout

```text
mylib/
  Cargo.toml
  cbindgen.toml
  build.rs
  src/lib.rs
```

### `mylib/Cargo.toml`

```toml
[package]
name = "mylib"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib", "staticlib", "rlib"]

[build-dependencies]
cbindgen = "0.27"
```

### `mylib/cbindgen.toml`

```toml
language = "C"
header = "/* Generated. Do not edit. */"
include_guard = "MYLIB_H"
pragma_once = false
cpp_compat = true
style = "type"
sys_includes = ["stdint.h", "stddef.h"]

[export]
prefix = "mylib_"

[export.rename]
"Status" = "mylib_status_t"

[enum]
prefix_with_name = true
rename_variants = "ScreamingSnakeCase"
```

### `mylib/build.rs`

```rust
fn main() {
    let crate_dir = std::env::var("CARGO_MANIFEST_DIR").unwrap();
    let out_dir = std::env::var("OUT_DIR").unwrap();
    let cfg = cbindgen::Config::from_file(format!("{crate_dir}/cbindgen.toml")).unwrap();
    cbindgen::Builder::new()
        .with_crate(crate_dir)
        .with_config(cfg)
        .generate()
        .expect("cbindgen failed")
        .write_to_file(format!("{out_dir}/mylib.h"));
    println!("cargo:rerun-if-changed=src/lib.rs");
    println!("cargo:rerun-if-changed=cbindgen.toml");
}
```

### `mylib/src/lib.rs`

```rust
use std::ffi::{CStr, c_char};

#[repr(C)]
pub enum Status { Ok = 0, InvalidArg = 1, Internal = 2 }

/// Opaque to C. cbindgen emits `typedef struct Engine Engine;` only.
pub struct Engine { name: String, count: u32 }

#[unsafe(no_mangle)]
pub extern "C" fn mylib_engine_new(name: *const c_char) -> *mut Engine {
    if name.is_null() { return core::ptr::null_mut(); }
    // SAFETY: caller guarantees `name` is a valid NUL-terminated string.
    let n = match unsafe { CStr::from_ptr(name) }.to_str() {
        Ok(s) => s.to_owned(),
        Err(_) => return core::ptr::null_mut(),
    };
    Box::into_raw(Box::new(Engine { name: n, count: 0 }))
}

#[unsafe(no_mangle)]
pub unsafe extern "C" fn mylib_engine_tick(e: *mut Engine) -> Status {
    if e.is_null() { return Status::InvalidArg; }
    // SAFETY: caller passes a valid Engine* from mylib_engine_new.
    let e = unsafe { &mut *e };
    e.count = e.count.saturating_add(1);
    Status::Ok
}

#[unsafe(no_mangle)]
pub unsafe extern "C" fn mylib_engine_free(e: *mut Engine) {
    if e.is_null() { return; }
    // SAFETY: ownership transfers from C back to Rust; Drop runs here.
    drop(unsafe { Box::from_raw(e) });
}
```

### Generated `mylib.h` (illustrative)

```c
/* Generated. Do not edit. */
#ifndef MYLIB_H
#define MYLIB_H
#include <stdint.h>
#include <stddef.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef enum mylib_status_t { MYLIB_STATUS_OK = 0, MYLIB_STATUS_INVALID_ARG = 1, MYLIB_STATUS_INTERNAL = 2 } mylib_status_t;
typedef struct Engine Engine;

Engine *mylib_engine_new(const char *name);
mylib_status_t mylib_engine_tick(Engine *e);
void mylib_engine_free(Engine *e);

#ifdef __cplusplus
}
#endif
#endif
```

---

## Example 3 : callback with `catch_unwind`

```rust
use std::ffi::c_void;
use std::panic::{AssertUnwindSafe, catch_unwind};

type EventCallback = extern "C" fn(event: i32, user: *mut c_void);

unsafe extern "C" {
    fn register_event(cb: EventCallback, user: *mut c_void);
}

#[repr(C)]
pub struct Listener { counter: u32 }

extern "C" fn on_event(event: i32, user: *mut c_void) {
    // SAFETY: register_event was called with user == &mut Listener.
    let listener = unsafe { &mut *(user as *mut Listener) };

    // catch_unwind because a panic that unwinds across the C frame
    // would have been UB pre-1.81 and is now an abort. Translating
    // a Rust panic into an error log keeps the C process alive.
    let _ = catch_unwind(AssertUnwindSafe(|| {
        listener.counter = listener.counter.saturating_add(1);
        if event < 0 {
            // Hypothetical: a Rust subroutine might panic here.
            panic!("invalid event: {event}");
        }
    }));
}

pub fn install(listener: &mut Listener) {
    unsafe { register_event(on_event, listener as *mut _ as *mut c_void) };
}
```

`AssertUnwindSafe` is needed because `&mut Listener` is not `UnwindSafe` by default. After the panic is caught, the mutable state may be in an inconsistent state; mark fields with care or use a transactional update pattern.

---

## Example 4 : `OwnedFd` / `BorrowedFd` round-trip with C

A function that takes a borrowed fd from the caller, duplicates it via the C `dup` syscall, and returns an owned fd whose `Drop` closes the dup.

```rust
use std::os::fd::{AsRawFd, BorrowedFd, FromRawFd, OwnedFd, RawFd};

unsafe extern "C" {
    fn dup(fd: RawFd) -> RawFd;
}

/// SAFETY contract for the caller:
/// `fd` must remain valid for the call. It is not closed by this function.
pub fn dup_fd(fd: BorrowedFd<'_>) -> std::io::Result<OwnedFd> {
    // SAFETY: dup returns -1 on failure, or a fresh fd otherwise.
    let raw = unsafe { dup(fd.as_raw_fd()) };
    if raw < 0 {
        Err(std::io::Error::last_os_error())
    } else {
        // SAFETY: `raw` is a fresh fd we own; nobody else has it.
        Ok(unsafe { OwnedFd::from_raw_fd(raw) })
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::fs::File;
    use std::os::fd::AsFd;

    #[test]
    fn dup_file_descriptor() {
        let f = File::open("/dev/null").unwrap();
        let dup = dup_fd(f.as_fd()).unwrap();
        // `dup` Drop will close the duplicate; `f` Drop closes the original.
        drop(dup);
        drop(f);
    }
}
```

The caller passes any `AsFd` value (`&File`, `&TcpStream`, `&OwnedFd`) via `.as_fd()`. Ownership is unambiguous : the caller keeps theirs, we get a separate one.

---

## Example 5 : passing a Rust-allocated buffer to C and reclaiming it

When a C API requires the caller to provide a buffer and a free-callback :

```rust
use std::ffi::c_void;

unsafe extern "C" {
    fn c_consume(
        data: *mut u8,
        len: usize,
        free_cb: extern "C" fn(data: *mut u8, len: usize, ctx: *mut c_void),
        ctx: *mut c_void,
    );
}

extern "C" fn free_vec_u8(data: *mut u8, len: usize, _ctx: *mut c_void) {
    if data.is_null() { return; }
    // SAFETY: data + len + capacity = len came from Vec::into_raw_parts below.
    drop(unsafe { Vec::from_raw_parts(data, len, len) });
}

pub fn send_buffer(mut buf: Vec<u8>) {
    buf.shrink_to_fit();              // make capacity == len so free is exact
    let len = buf.len();
    let ptr = buf.as_mut_ptr();
    core::mem::forget(buf);           // do NOT run Vec's Drop; C now owns it
    unsafe { c_consume(ptr, len, free_vec_u8, core::ptr::null_mut()) };
}
```

`mem::forget` here is the correct way to hand off ownership; the C side calls `free_vec_u8` on its own schedule, which rebuilds the `Vec` and lets `Drop` free it via Rust's allocator (the *same* allocator that produced the buffer).

---

## Example 6 : status code + out-parameter pattern

```rust
#[repr(C)]
pub enum Status { Ok = 0, InvalidArg = 1, Overflow = 2 }

#[unsafe(no_mangle)]
pub extern "C" fn add_checked(a: i32, b: i32, out: *mut i32) -> Status {
    if out.is_null() { return Status::InvalidArg; }
    match a.checked_add(b) {
        Some(v) => {
            // SAFETY: caller passed a valid *mut i32; we just null-checked.
            unsafe { *out = v };
            Status::Ok
        }
        None => Status::Overflow,
    }
}
```

C consumer :

```c
int32_t v;
if (add_checked(2, 3, &v) == MYLIB_STATUS_OK) {
    printf("%d\n", v);
}
```

---

## Example 7 : opt-in `safe fn` in an unsafe extern block

```rust
unsafe extern "C" {
    // sqrt has no UB pre-condition; safe to call from safe Rust.
    pub safe fn sqrt(x: f64) -> f64;

    // strlen needs the pointer to be valid and NUL-terminated; stays unsafe.
    pub unsafe fn strlen(p: *const std::ffi::c_char) -> usize;
}

fn area(r: f64) -> f64 {
    // No unsafe block needed for sqrt because it is marked `safe`.
    std::f64::consts::PI * r * sqrt(r * r)
}
```

Use `safe fn` only for pure math, deterministic helpers with no soundness contract; never for functions that touch memory or external state.

---

## Example 8 : minimal hand-written binding (no bindgen needed)

For a small C library (under 30 symbols) bindgen is overkill. Hand-write :

```rust
use std::ffi::{CStr, CString, c_char, c_int};

unsafe extern "C" {
    fn getenv(name: *const c_char) -> *const c_char;
    fn setenv(name: *const c_char, value: *const c_char, overwrite: c_int) -> c_int;
}

pub fn safe_getenv(name: &str) -> Option<String> {
    let n = CString::new(name).ok()?;
    // SAFETY: getenv reads-only, returns NUL-terminated or NULL.
    let p = unsafe { getenv(n.as_ptr()) };
    if p.is_null() { return None; }
    // SAFETY: pointer is non-null and points to NUL-terminated bytes.
    Some(unsafe { CStr::from_ptr(p) }.to_string_lossy().into_owned())
}
```

Hand-writing the binding makes the SAFETY contract explicit and avoids a 200ms build-time hit from spinning up libclang.
