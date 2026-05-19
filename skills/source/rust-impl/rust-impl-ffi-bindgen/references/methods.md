# rust-impl-ffi-bindgen : methods reference

Complete API surface for `extern` blocks, `#[repr(...)]`, `std::ffi`, `std::os::fd`, `bindgen::Builder`, and `cbindgen::Config`. Every entry is verified against the official documentation listed at the bottom.

---

## 1. `extern` block syntax (edition 2024)

```text
unsafe extern "ABI" { extern_block_items* }
extern "ABI" fn name(params) -> Ret { body }                  // function definition
```

### ABI strings recognised by every Rust target

| ABI | Use for |
|-----|---------|
| `"C"` | The default C ABI of the target. Use for all FFI declarations. |
| `"system"` | Same as `"C"` everywhere except Win32 (where it is `"stdcall"` on 32-bit, `"C"` on 64-bit). |
| `"Rust"` | Rust's internal ABI. Unstable; never use across FFI. |
| `"C-unwind"` | C ABI plus permission for foreign unwinds to pass through Rust frames (stable since 1.71). |

### Items allowed in `unsafe extern { ... }`

| Item | Default unsafety | Note |
|------|------------------|------|
| `fn name(args) -> Ret;` | `unsafe fn` implicitly | Calls require an `unsafe { ... }` block. |
| `safe fn name(args) -> Ret;` | safe | Stable since 1.82. Caller does NOT need `unsafe`. Reserved for items whose contract Rust can fully encode (no aliasing, no UB pre-conditions). |
| `static NAME: Ty;` | `unsafe`, must be `static` not `static mut` | Access requires `unsafe`. References to `static mut` are denied in edition 2024. |
| `type Foo;` | unstable (`extern_types`) | Not stable. Use `pub struct Foo { _private: [u8; 0] }` instead. |

### Attributes that apply to `extern` items

| Attribute | Effect |
|-----------|--------|
| `#[link(name = "foo")]` on the block | Link against `libfoo`. Equivalent to `cargo:rustc-link-lib=foo`. |
| `#[link(name = "foo", kind = "static")]` | Static link. Other `kind` values : `"dylib"` (default), `"framework"` (macOS), `"raw-dylib"` (Windows). |
| `#[link_name = "actual_c_name"]` on an item | Renames the symbol Rust looks up. |
| `#[cfg(...)]` | Conditional inclusion. |

---

## 2. Unsafe attributes (edition 2024)

Three attributes break global invariants and must be wrapped in `#[unsafe(...)]` :

| Attribute | Wraps as | Purpose |
|-----------|----------|---------|
| `no_mangle` | `#[unsafe(no_mangle)]` | Keep the function symbol name exactly as written; required for C-visible exports. |
| `link_section = "..."` | `#[unsafe(link_section = "...")]` | Place the item in a specific object-file section. |
| `export_name = "..."` | `#[unsafe(export_name = "...")]` | Override the exported symbol name. |

In editions older than 2024, plain `#[no_mangle]` still compiles with a future-compat warning. In edition 2024 it is a hard error.

---

## 3. `#[repr(...)]` attribute index

| Repr | Layout | FFI-safe ? |
|------|--------|------------|
| `#[repr(Rust)]` (default) | Unspecified, may reorder, may change between versions. | NO. |
| `#[repr(C)]` | Field order = declaration order, C padding/alignment, C enum tag. | YES. The default for shared structs and enums. |
| `#[repr(transparent)]` | One non-ZST field; layout = inner field. | YES, for newtype wrappers. |
| `#[repr(packed)]` / `#[repr(packed(N))]` | No / N-byte padding. | Use only when the C side is also packed. Fields must be accessed via `&raw const`/`&raw mut` (1.82+). |
| `#[repr(u8)]` / `#[repr(u16)]` / `#[repr(u32)]` / `#[repr(u64)]` / `#[repr(i8)]` ... | Fixed-size enum discriminant. | YES, for C-style enums where tag size is contractual. |
| `#[repr(align(N))]` | Force minimum alignment N (must be power of two). | Combine with `repr(C)` if exposed. |
| `#[repr(simd)]` | Vector type for SIMD intrinsics. | NO. Unstable. |

Combinations : `#[repr(C, packed)]`, `#[repr(C, align(8))]`, `#[repr(transparent, align(N))]` are all legal.

---

## 4. `std::ffi` types

| Type | Owns ? | Null-terminated ? | Use for |
|------|--------|-------------------|---------|
| `CString` | yes (heap) | yes | Build a Rust-owned, null-terminated string to pass to C. |
| `CStr` | no (DST, borrow) | yes (interior NUL forbidden) | Read a `*const c_char` returned by C. |
| `OsString` | yes (heap) | platform-specific | Path / env / argv strings that may not be UTF-8 on Windows. |
| `OsStr` | no (DST, borrow) | platform-specific | Borrowed `OsString`. |
| `c_char`, `c_uchar`, `c_schar` | byte | n/a | C `char`, `unsigned char`, `signed char`. `c_char` signedness is platform-dependent. |
| `c_short`, `c_ushort`, `c_int`, `c_uint`, `c_long`, `c_ulong`, `c_longlong`, `c_ulonglong` | int | n/a | C integer types. |
| `c_float`, `c_double` | float | n/a | C `float` and `double`. |
| `c_void` | opaque | n/a | C `void` for type erasure. Use `*mut c_void` / `*const c_void`. |

### `CString` constructors

| Method | Behavior |
|--------|----------|
| `CString::new(v: impl Into<Vec<u8>>)` | Returns `Result<CString, NulError>`. Errors if interior NUL. |
| `CString::from_vec_with_nul(v: Vec<u8>)` | Take ownership of a `Vec<u8>` that already ends with `\0`. |
| `unsafe CString::from_raw(ptr: *mut c_char)` | Reclaim ownership of a `CString::into_raw` pointer for Drop. |
| `CString::as_ptr() -> *const c_char` | Borrow a pointer; valid until `CString` is dropped. |
| `CString::into_raw() -> *mut c_char` | Transfer ownership to C; pair with `from_raw` to free. |

### `CStr` constructors

| Method | Behavior |
|--------|----------|
| `unsafe CStr::from_ptr(p: *const c_char) -> &CStr` | Borrow a null-terminated C string. Lifetime is inferred and must be enforced by the caller. |
| `CStr::from_bytes_with_nul(b: &[u8]) -> Result<&CStr, FromBytesWithNulError>` | Borrow a slice that ends with `\0` and has no interior `\0`. |
| `CStr::to_str() -> Result<&str, Utf8Error>` | Validate UTF-8 and borrow as `&str`. |
| `CStr::to_string_lossy() -> Cow<str>` | Lossy UTF-8 with replacement characters. |
| `CStr::to_bytes() -> &[u8]` | Borrow the byte slice, without trailing NUL. |
| `CStr::to_bytes_with_nul() -> &[u8]` | Borrow the byte slice including trailing NUL. |

---

## 5. `std::os::fd` API (Unix; on Windows see `std::os::windows::io`)

| Item | Description |
|------|-------------|
| `type RawFd = i32` | The raw integer. |
| `struct OwnedFd` | Owning handle. `Drop` closes the fd. `Send` + `Sync`. |
| `struct BorrowedFd<'fd>` | Non-owning view bound by a lifetime. `Copy`. |
| `trait AsRawFd { fn as_raw_fd(&self) -> RawFd }` | Lower-level inspection. |
| `trait FromRawFd { unsafe fn from_raw_fd(fd: RawFd) -> Self }` | Take ownership of a raw fd. |
| `trait IntoRawFd { fn into_raw_fd(self) -> RawFd }` | Release ownership to a raw fd. |
| `trait AsFd { fn as_fd(&self) -> BorrowedFd<'_> }` | Borrow a fd safely. Implemented by `File`, `TcpStream`, etc. |

### Constructors / converters

| Call | Note |
|------|------|
| `unsafe OwnedFd::from_raw_fd(raw)` | Take ownership; caller must ensure `raw` is a valid fd nobody else owns. |
| `OwnedFd::into_raw_fd()` | Release without closing. |
| `OwnedFd::try_clone() -> io::Result<OwnedFd>` | `dup` the fd. |
| `OwnedFd::as_fd() -> BorrowedFd<'_>` | Get a borrowed view. |
| `unsafe BorrowedFd::borrow_raw(raw)` | Construct a borrow from a raw fd that the caller knows is valid for the lifetime. |

On Windows the corresponding module is `std::os::windows::io` with `RawHandle`, `OwnedHandle`, `BorrowedHandle<'_>`, `AsHandle`, `RawSocket`, `OwnedSocket`, etc.

---

## 6. `bindgen::Builder` option index

Verified against `bindgen` 0.71. Method calls return `Builder` (or its consuming `generate()`).

### Input

| Method | Effect |
|--------|--------|
| `.header(path)` | Add a `.h` file to parse. May be called multiple times. |
| `.header_contents(name, contents)` | Inline header from a string. |
| `.clang_arg(arg)` | Pass an argument to clang (`-I...`, `-D...`, `-std=c11`, ...). |
| `.clang_args(iter)` | Many at once. |

### Output

| Method | Effect |
|--------|--------|
| `.generate() -> Result<Bindings>` | Run the generator. |
| `Bindings::write_to_file(path)` | Write generated Rust code. |
| `Bindings::to_string()` | Get as `String`. |

### Surface control

| Method | Effect |
|--------|--------|
| `.allowlist_function(regex)` | Only emit functions matching the regex. |
| `.allowlist_type(regex)` | Only emit types matching. |
| `.allowlist_var(regex)` | Only emit `static` and `#define` consts matching. |
| `.allowlist_file(regex)` | Only emit declarations from matching header paths. |
| `.blocklist_*` variants | Inverse of allowlist. |

### Codegen options

| Method | Effect |
|--------|--------|
| `.derive_default(bool)` | Derive `Default` for emitted structs where possible. |
| `.derive_debug(bool)` | Derive `Debug`. Default true. |
| `.derive_copy(bool)` | Derive `Copy` / `Clone`. Default true. |
| `.derive_partialeq(bool)` | Derive `PartialEq`. |
| `.derive_hash(bool)` | Derive `Hash`. |
| `.layout_tests(bool)` | Emit `mem::size_of` / `mem::align_of` tests. Default true. |
| `.size_t_is_usize(bool)` | Map C `size_t` to Rust `usize` rather than `c_ulong`. Default true since 0.60. |
| `.use_core()` | Generate `core::` prefixed paths for `no_std`. |
| `.ctypes_prefix(s)` | Prefix C primitives (e.g. `"libc"` to use `libc::c_int` instead of `std::ffi::c_int`). |
| `.parse_callbacks(Box<dyn ParseCallbacks>)` | Hook into parsing. `bindgen::CargoCallbacks::new()` emits `cargo:rerun-if-changed` for included headers. |
| `.formatter(Formatter)` | Choose `Rustfmt`, `Prettyplease`, or `None`. |
| `.merge_extern_blocks(bool)` | Merge `extern` blocks of the same ABI for cleaner output. |
| `.wrap_unsafe_ops(bool)` | Wrap individual unsafe ops in `unsafe { ... }` (for `unsafe_op_in_unsafe_fn` compatibility). |

---

## 7. `cbindgen::Config` field index

Top-level fields in `cbindgen.toml`. Verified against cbindgen 0.27.

| Field | Type | Effect |
|-------|------|--------|
| `language` | `"C"` / `"C++"` / `"Cython"` | Target output language. |
| `header` | string | Top-of-file banner. |
| `trailer` | string | Bottom-of-file banner. |
| `include_guard` | string | `#ifndef`/`#define` guard for C. |
| `pragma_once` | bool | Emit `#pragma once` instead of an include guard. |
| `autogen_warning` | string | Comment near the top warning that the file is generated. |
| `no_includes` | bool | Do not auto-emit `#include`. |
| `sys_includes` | array of strings | Force `#include <...>` lines. |
| `includes` | array of strings | Force `#include "..."` lines. |
| `cpp_compat` | bool | Wrap in `extern "C" { ... }` when compiled as C++. |
| `style` | `"type"` / `"tag"` / `"both"` | Whether to emit `typedef struct Foo Foo;`, `struct Foo;`, or both. |
| `usize_is_size_t` | bool | Map Rust `usize` to C `size_t`. Default true since 0.20. |

### `[export]` table

| Field | Effect |
|-------|--------|
| `prefix` | Prepended to every exported symbol. |
| `rename = { ... }` | Per-symbol renames. |
| `include = [...]` | Force-include items the walker would otherwise skip. |
| `exclude = [...]` | Hide items from the header. |

### `[fn]`, `[struct]`, `[enum]` tables

| Field | Effect |
|-------|--------|
| `rename_args` | Rename function arg styles : `"PascalCase"`, `"camelCase"`, etc. |
| `prefix_with_name` (`[enum]`) | Variant names are emitted with the enum name as a prefix. |
| `derive_helper_methods` (`[enum]`) | Emit `is_X()` predicates per variant. |
| `derive_const_casts` (`[enum]`) | Emit `As<U>` casts. |

### `[parse]` table

| Field | Effect |
|-------|--------|
| `parse_deps` | Parse the crate's dependencies for `#[no_mangle] extern "C"` items. |
| `include = [...]` | Limit which dep crates are walked. |
| `expand = { crates = [...] }` | Run `cargo expand` to see macro-generated exports. |

---

## 8. Function pointer types

A function pointer in Rust is a *type* (`fn(args) -> Ret`), zero-sized when statically known and pointer-sized when stored in a variable / struct.

| Form | Properties |
|------|------------|
| `fn(i32) -> i32` | Safe Rust ABI. NOT FFI-safe. |
| `extern "C" fn(i32) -> i32` | C ABI. FFI-safe. Implements `Copy`. |
| `unsafe extern "C" fn(*mut c_void) -> ()` | Calling requires `unsafe`. |
| `Option<extern "C" fn(...)>` | The standard way to express a nullable C function pointer (niche optimisation makes the layout identical to a bare `extern "C" fn`). |

A `*const ()` or `*mut c_void` is NOT a function pointer; transmuting between data pointers and function pointers is implementation-defined and forbidden on some targets.

---

## 9. Sources

- Rust Reference, External blocks : https://doc.rust-lang.org/reference/items/external-blocks.html
- Rust Reference, Type layout (repr) : https://doc.rust-lang.org/reference/type-layout.html
- Rust Edition Guide, Unsafe extern : https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-extern.html
- Rust Edition Guide, Unsafe attributes : https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-attributes.html
- `std::ffi` module : https://doc.rust-lang.org/std/ffi/index.html
- `std::os::fd` module : https://doc.rust-lang.org/std/os/fd/index.html
- bindgen user guide : https://rust-lang.github.io/rust-bindgen/
- cbindgen documentation : https://github.com/mozilla/cbindgen
