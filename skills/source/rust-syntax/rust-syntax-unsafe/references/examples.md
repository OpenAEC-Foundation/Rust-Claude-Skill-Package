# rust-syntax-unsafe : Working examples

All examples in this file are verified against Rust 1.85 with edition 2024 and compile cleanly with `cargo build` (and pass `cargo +nightly miri test` where applicable). See SKILL.md for the deterministic rules; see methods.md for the API surface. This file shows the canonical USE.

## Example 1 : safe `as_bytes<T>` wrapper around raw pointers (superpower 1)

```rust
use core::slice;

/// Reinterprets a slice of `T` as a byte slice.
pub fn as_bytes<T>(src: &[T]) -> &[u8] {
    let len_bytes = core::mem::size_of_val(src);
    let ptr = src.as_ptr().cast::<u8>();
    // SAFETY:
    //  - `ptr` is derived from a live `&[T]`, so it is non-null, aligned
    //    for `u8` (any address), and points into a single allocation of
    //    `len_bytes` bytes.
    //  - The lifetime of the returned slice is bound to `src` by elision.
    //  - Every byte is initialized (came from a `&[T]`).
    //  - `u8` has no validity invariants beyond "any byte pattern".
    unsafe { slice::from_raw_parts(ptr, len_bytes) }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn round_trip() {
        let data: [u32; 3] = [0xDEAD_BEEF, 1, 2];
        let bytes = as_bytes(&data);
        assert_eq!(bytes.len(), 12);
    }
}
```

## Example 2 : calling an unsafe FFI function (superpowers 2, 6)

```rust
unsafe extern "C" {
    // `strlen` reads bytes from `s` until it finds a NUL. The caller MUST
    // guarantee that the buffer contains a NUL within its allocation.
    pub unsafe fn strlen(s: *const core::ffi::c_char) -> usize;
}

/// Safe wrapper: takes a NUL-terminated CStr, returns its length.
pub fn cstr_len(s: &core::ffi::CStr) -> usize {
    let ptr = s.as_ptr();
    // SAFETY: `CStr::as_ptr` returns a pointer to a NUL-terminated
    // C string within a single allocation; `strlen` reads until NUL,
    // which it will find before walking off the allocation.
    unsafe { strlen(ptr) }
}
```

## Example 3 : mutable static via strict-provenance API (superpower 3)

```rust
static mut LAST_TICK: u64 = 0;

/// Single-threaded program: bump the counter and return the new value.
pub fn tick() -> u64 {
    // SAFETY: this program is single-threaded (asserted by build config).
    //  - `addr_of_mut!` does not materialize `&mut LAST_TICK`, so
    //    `static_mut_refs` is not triggered.
    //  - No other code path reads or writes LAST_TICK between these
    //    two operations.
    unsafe {
        let p = core::ptr::addr_of_mut!(LAST_TICK);
        let cur = p.read();
        let next = cur + 1;
        p.write(next);
        next
    }
}
```

In multi-threaded code, the correct answer is `AtomicU64`:

```rust
use core::sync::atomic::{AtomicU64, Ordering};

static LAST_TICK: AtomicU64 = AtomicU64::new(0);

pub fn tick_mt() -> u64 {
    LAST_TICK.fetch_add(1, Ordering::Relaxed) + 1
}
```

## Example 4 : `unsafe impl Send` for a wrapper newtype (superpower 4)

```rust
use core::ptr::NonNull;

/// A non-owning handle to a worker thread's mailbox.
///
/// `*mut T` is `!Send` by default. We provide our own `Send` impl
/// because the runtime guarantees that only one thread observes the
/// mailbox at any time, and ownership transfer is enforced externally.
pub struct MailboxHandle<T> { inner: NonNull<T> }

// SAFETY: the runtime guarantees exclusive access semantics described
// above. NEVER expose `MailboxHandle::inner` to user code.
unsafe impl<T: Send> Send for MailboxHandle<T> {}
```

NEVER write `unsafe impl<T> Send for MailboxHandle<T>` unconditionally; the `T: Send` bound preserves the auto-trait propagation rule that `T` itself must be `Send` for the wrapper to be.

## Example 5 : `union` field access (superpower 5)

```rust
#[repr(C)]
union FloatBits {
    f: f32,
    bits: u32,
}

pub fn float_to_bits(x: f32) -> u32 {
    let u = FloatBits { f: x };
    // SAFETY: `bits` is a `u32`. Every 32-bit pattern is a valid `u32`,
    // including NaN bit patterns. No invalid-value UB possible.
    unsafe { u.bits }
}
```

NEVER read a `bool`, `char`, or reference from a `union` without proving the bytes form a valid value of that type.

## Example 6 : `target_feature` with runtime dispatch (superpower 7)

```rust
#[cfg(target_arch = "x86_64")]
#[target_feature(enable = "avx2")]
unsafe fn sum_avx2(data: &[f32]) -> f32 {
    // ... AVX2 intrinsics ...
    data.iter().sum()
}

fn sum_scalar(data: &[f32]) -> f32 { data.iter().sum() }

/// Runtime dispatch: pick the fastest implementation the CPU supports.
pub fn sum(data: &[f32]) -> f32 {
    #[cfg(target_arch = "x86_64")]
    {
        if is_x86_feature_detected!("avx2") {
            // SAFETY: feature detection above guarantees the CPU
            // supports AVX2; calling `sum_avx2` is therefore well-defined.
            return unsafe { sum_avx2(data) };
        }
    }
    sum_scalar(data)
}
```

## Example 7 : unsafe attributes (superpower 8)

```rust
// SAFETY: this symbol is the only exported `my_init` in the crate
// graph; we audited the entire workspace.
#[unsafe(no_mangle)]
pub extern "C" fn my_init() {
    // ... C-visible initialization ...
}

// SAFETY: `.init_array` is the ELF section run before `main`; placing
// an `extern "C" fn` pointer here is the standard global-constructor
// pattern. The function must be `extern "C"` (audited).
#[unsafe(link_section = ".init_array")]
static INIT: extern "C" fn() = my_init;
```

## Example 8 : `MaybeUninit<T>` array initialization

```rust
use core::mem::MaybeUninit;

pub fn collect_array<T, I: Iterator<Item = T>, const N: usize>(
    mut iter: I,
) -> Option<[T; N]> {
    let mut uninit: [MaybeUninit<T>; N] =
        // SAFETY: an array of `MaybeUninit<T>` is itself defined to be
        // valid in any bit pattern, including uninitialized.
        unsafe { MaybeUninit::uninit().assume_init() };

    for i in 0..N {
        match iter.next() {
            Some(v) => { uninit[i].write(v); }
            None => {
                // Drop the values we already wrote.
                for j in 0..i {
                    // SAFETY: indices `0..i` were initialized above.
                    unsafe { uninit[j].assume_init_drop(); }
                }
                return None;
            }
        }
    }

    // SAFETY: every slot 0..N was written exactly once above.
    // The cast preserves layout because [T; N] and [MaybeUninit<T>; N]
    // are guaranteed to have the same layout.
    Some(unsafe { (&uninit as *const _ as *const [T; N]).read() })
}
```

## Example 9 : `UnsafeCell<T>` interior-mutability primitive

```rust
use core::cell::UnsafeCell;

pub struct SingleThreadedCell<T> { value: UnsafeCell<T> }

impl<T> SingleThreadedCell<T> {
    pub const fn new(v: T) -> Self { Self { value: UnsafeCell::new(v) } }

    pub fn set(&self, v: T) {
        // SAFETY: SingleThreadedCell is `!Sync` (UnsafeCell makes it so).
        // Only one thread has access; the `&mut *self.value.get()`
        // does not escape this function.
        unsafe { *self.value.get() = v; }
    }

    pub fn get(&self) -> T where T: Copy {
        // SAFETY: same as above. `T: Copy` lets us read without moving.
        unsafe { *self.value.get() }
    }
}
```

`SingleThreadedCell<T>` does NOT need `unsafe impl !Sync`; the compiler derives `!Sync` automatically because `UnsafeCell<T>` is `!Sync`.

## Example 10 : strict-provenance int-to-ptr round-trip (Rust 1.84+)

```rust
pub fn store_address_and_recover<T>(p: *const T) -> *const T {
    // Publish provenance into the global pool, get the address.
    let addr = p.expose_provenance();

    // Pass `addr` through anything that takes a `usize` (e.g. external
    // protocols, hash maps keyed by address, etc.).
    let stored = addr;

    // Round-trip: materialize a `*const T` with provenance previously
    // exposed by any pointer in the program.
    core::ptr::with_exposed_provenance::<T>(stored)
}

pub fn aligned_down<T>(p: *const T, align: usize) -> *const T {
    // Keep this pointer's provenance, change the address.
    p.map_addr(|a| a & !(align - 1))
}
```

`expose_provenance` is the only way to round-trip pointer-to-int-to-pointer soundly on strict-provenance hardware (e.g. CHERI). Plain `as usize` casts do NOT round-trip.

## Example 11 : `unsafe_op_in_unsafe_fn` in edition 2024

```rust
#![deny(unsafe_op_in_unsafe_fn)]

/// # Safety
///
/// `i < slice.len()` MUST hold.
pub unsafe fn read_unchecked<T>(slice: &[T], i: usize) -> &T {
    // SAFETY: precondition `i < slice.len()` from `# Safety`.
    unsafe { slice.get_unchecked(i) }
}

/// # Safety
///
/// `ptr` MUST be non-null, aligned, in-allocation, point to an
/// initialized `i32`.
pub unsafe fn read_i32(ptr: *const i32) -> i32 {
    // SAFETY: preconditions from `# Safety`.
    unsafe { *ptr }
}
```

Each unsafe operation inside an `unsafe fn` body has its own inner `unsafe { }` block AND its own `// SAFETY:` comment. The `deny` lint enforces this.

## Example 12 : verifying with Miri

```rust
// tests/raw_ptr.rs
use my_crate::as_bytes;

#[test]
fn miri_clean() {
    let data: [u32; 4] = [1, 2, 3, 4];
    let bytes = as_bytes(&data);
    assert_eq!(bytes.len(), 16);
    // Reading every byte must not be UB.
    let _sum: u32 = bytes.iter().map(|&b| b as u32).sum();
}
```

Run with:

```bash
cargo +nightly miri test                                  # baseline
MIRIFLAGS="-Zmiri-strict-provenance" cargo +nightly miri test  # stricter
```

A passing run produces output like:

```
running 1 test
test miri_clean ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured
```

A failing run produces a precise location and a description of the UB ("Undefined Behavior: out-of-bounds pointer arithmetic ...").
