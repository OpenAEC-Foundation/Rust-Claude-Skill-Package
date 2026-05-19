# rust-syntax-unsafe : Anti-patterns

Each anti-pattern below shows what NOT to write, why it is unsound, and the correct alternative. ALL examples are verified against Rust 1.85 / edition 2024.

## Anti-pattern 1 : dereferencing a dangling raw pointer

### Wrong

```rust
pub fn dangling_ref() -> i32 {
    let p: *const i32 = {
        let local = 42_i32;
        &local as *const i32
        // `local` is dropped here. `p` is now dangling.
    };
    // UB: deref of dangling pointer (category 2).
    unsafe { *p }
}
```

### Why it fails

The raw pointer `p` outlives the allocation it referenced. Reading through it after the allocation is freed is UB regardless of whether the memory has been reused. Miri catches this immediately:

```
error: Undefined Behavior: memory access failed: alloc1234 has been freed
```

### Right

NEVER let a raw pointer outlive its allocation. Either:

- Return owned data instead of a pointer.
- Tie the pointer's lifetime to a reference (return a `&i32` instead of `*const i32`).
- Use a heap allocation (`Box<i32>`) whose lifetime you control explicitly.

```rust
pub fn safe_ref() -> i32 {
    let local = 42_i32;
    local        // owned return, no pointer
}
```

## Anti-pattern 2 : `transmute` between types of different size

### Wrong

```rust
pub fn break_alignment(x: u32) -> u64 {
    // Compile error in stable Rust: `transmute` requires equal sizes.
    // But the more common silent footgun is *same-size, different validity*:
    unsafe { core::mem::transmute::<u32, u64>(x) }
}

pub fn invalid_bool(x: u8) -> bool {
    // Compiles. UB if `x` is not 0 or 1 (category 9, invalid value).
    unsafe { core::mem::transmute::<u8, bool>(x) }
}
```

### Why it fails

The first form fails at compile time because `size_of::<u32>() != size_of::<u64>()`. The second form is the dangerous one: it produces an invalid value when `x > 1`. UB poisons the program even if the resulting `bool` is never branched on (category 9 is about PRODUCING an invalid value, not about USING it).

### Right

Use safe conversions:

```rust
pub fn widen(x: u32) -> u64 { x as u64 }                // primitive widening
pub fn to_bool(x: u8) -> bool { x != 0 }                // explicit semantics
```

For genuinely reinterpreting bytes, use `MaybeUninit` plus per-field initialization, or use a `union` with a `// SAFETY:` comment that proves the validity invariant of the read field. NEVER reach for `transmute` first.

## Anti-pattern 3 : `unsafe fn` without `// SAFETY:` documentation

### Wrong

```rust
pub unsafe fn read_unchecked<T>(slice: &[T], i: usize) -> &T {
    slice.get_unchecked(i)
}
```

### Why it fails

Three problems:

1. No `# Safety` section in the docstring. The caller cannot know what to prove. `clippy::missing_safety_doc` flags this.
2. The inner unsafe op is bare. Edition 2024 `unsafe_op_in_unsafe_fn` lint warns. With `#![deny(unsafe_op_in_unsafe_fn)]` (recommended baseline) this is a hard error.
3. No `// SAFETY:` comment at the call site of the unsafe op, so reviewers cannot validate the contract is upheld.

### Right

```rust
/// Returns `&slice[i]` without bounds checking.
///
/// # Safety
///
/// `i < slice.len()` MUST hold. Otherwise UB (category 3, out-of-bounds
/// place projection).
pub unsafe fn read_unchecked<T>(slice: &[T], i: usize) -> &T {
    // SAFETY: caller upholds `i < slice.len()` per `# Safety`.
    unsafe { slice.get_unchecked(i) }
}
```

Three layers : (a) the `# Safety` docstring section describing the contract, (b) the inner `unsafe { }` block scoping the actual unsafe op, (c) the `// SAFETY:` comment confirming the contract at the call site.

## Anti-pattern 4 : plain `as usize` round-trip without strict provenance

### Wrong

```rust
pub fn round_trip<T>(p: *const T) -> *const T {
    let addr = p as usize;           // provenance LOST silently
    addr as *const T                 // synthetic "no provenance" pointer
    // Dereferencing the result is UB on strict-provenance hardware
    // (e.g. CHERI). On x86/ARM it usually "works" but Miri flags it
    // with -Zmiri-strict-provenance.
}
```

### Why it fails

Pointers in Rust's abstract machine are `(provenance, address)` pairs. A plain `ptr as usize` cast discards the provenance token; the round-trip `addr as *const T` synthesizes a pointer with NO provenance attached. Dereferencing such a pointer is UB on platforms that enforce provenance (CHERI, and Miri with strict-provenance mode).

The compiler does NOT warn on plain casts because they have legitimate uses (e.g. hashing an address). It IS UB to dereference the round-tripped pointer without going through the proper APIs.

### Right

Use the strict-provenance round-trip APIs:

```rust
pub fn round_trip_strict<T>(p: *const T) -> *const T {
    let addr = p.expose_provenance();                       // expose
    core::ptr::with_exposed_provenance::<T>(addr)           // recover
}

pub fn aligned_down<T>(p: *const T, align: usize) -> *const T {
    p.map_addr(|a| a & !(align - 1))                        // keep provenance
}
```

`expose_provenance` publishes the provenance into a global pool that `with_exposed_provenance` can read from. `with_addr` and `map_addr` preserve the original provenance while changing only the address; use these for pointer arithmetic where you stay within the original allocation.

## Anti-pattern 5 : aliasing a `&mut T` with a `*mut T`

### Wrong

```rust
pub fn alias_violation(v: &mut Vec<i32>) {
    let p: *mut i32 = v.as_mut_ptr();
    // The `&mut Vec<i32>` is still live. Writing through `p`
    // while `v` exists violates pointer aliasing rules (category 4).
    unsafe { *p = 99; }
    v.push(0);              // continues to use `v`
}
```

### Why it fails

The Reference: `&mut T` MUST be the only pointer that reads or writes the memory while it lives. Holding `v: &mut Vec<i32>` and writing through a `*mut i32` aliasing the same buffer breaks this. The optimizer is permitted to assume non-aliasing and may reorder or elide operations in ways that produce wrong results.

Stacked Borrows (Miri's aliasing model) flags this immediately:

```
error: Undefined Behavior: trying to retag from <... > for SharedReadWrite,
       but parent tag <...> does not have an appropriate item in the borrow stack
```

### Right

Either drop the reference before using the raw pointer:

```rust
pub fn no_alias(v: &mut Vec<i32>) {
    {
        let p: *mut i32 = v.as_mut_ptr();
        // SAFETY: at this point, `v` is not used through its reference
        // form below; we are exclusively using `p`. The block scope
        // makes this explicit (though the compiler doesn't enforce it).
        unsafe { *p = 99; }
    }
    v.push(0);
}
```

Or, the better answer, stay in safe Rust:

```rust
pub fn safe_form(v: &mut Vec<i32>) {
    if let Some(first) = v.first_mut() {
        *first = 99;
    }
    v.push(0);
}
```

When you really must mix `&mut` with raw pointers, use `core::ptr::write` from a fresh `*mut` derived inside an inner scope that does NOT overlap with the reference.

## Anti-pattern 6 : skipping inner unsafe block inside `unsafe fn` (edition 2024)

### Wrong

```rust
// File compiles in edition 2021 without warning.
// In edition 2024, this WARNS (and DENIES if you enable
// `#![deny(unsafe_op_in_unsafe_fn)]`, which most production
// configs do).
pub unsafe fn legacy_read(p: *const i32) -> i32 {
    *p                  // unsafe op, no inner block
}
```

### Why it fails

The `unsafe fn` signature marks the function's PUBLIC unsafe contract. The inner `unsafe { }` marks WHICH operations are actually unsafe. Pre-2024 conflated these, which hurt review: in a 200-line `unsafe fn`, reviewers could not tell which line was the unsafe op without re-reading every function call to check if it was `unsafe fn`. Edition 2024 disentangles the two by REQUIRING an inner block for every unsafe op.

### Right

```rust
pub unsafe fn modern_read(p: *const i32) -> i32 {
    // SAFETY: caller upholds `p` non-null, aligned, in-allocation,
    // points to an initialized i32.
    unsafe { *p }
}
```

In a project lint config (Cargo.toml `[lints.rust]` table):

```toml
[lints.rust]
unsafe_op_in_unsafe_fn = "deny"
```

This elevates the lint to a hard error and prevents the legacy pattern from re-entering the codebase. See [[rust-impl-cargo-project]] for the `[lints]` table reference.

## Anti-pattern 7 : `mem::zeroed::<T>()` for types with non-zero validity

### Wrong

```rust
use core::mem::zeroed;

#[repr(transparent)]
pub struct NonZero(core::num::NonZeroU32);

pub fn zero_init() -> NonZero {
    // UB: NonZero contains NonZeroU32, whose zero bit pattern is invalid
    // (category 9). The UB occurs at the moment `zeroed` produces the
    // value, NOT at first use.
    unsafe { zeroed::<NonZero>() }
}
```

### Why it fails

`core::mem::zeroed::<T>` produces all-zero bytes interpreted as `T`. For `T = NonZeroU32` (or any type with a niche optimization), the zero pattern is INVALID. Producing this value is UB even if the program never reads from the resulting variable.

The same applies to `&T`, `&mut T`, `Box<T>`, `NonNull<T>`, enum types with no zero discriminant, and types containing any of these.

### Right

Use `MaybeUninit<T>` and explicit initialization, OR use the type's safe constructor:

```rust
pub fn one_init() -> NonZero {
    NonZero(core::num::NonZeroU32::new(1).unwrap())
}

// For genuinely uninitialized memory:
use core::mem::MaybeUninit;
pub fn maybe_uninit_array() -> [MaybeUninit<NonZero>; 16] {
    // SAFETY: an array of `MaybeUninit<T>` is itself valid in any bit
    // pattern, including all-zero.
    unsafe { MaybeUninit::uninit().assume_init() }
    // The caller MUST initialize each element via `.write(...)` before
    // calling `.assume_init()` on it.
}
```

NEVER call `core::mem::zeroed::<T>` unless you can PROVE every byte-zero bit pattern is a valid `T`. The set of types for which this is true is very small : `u8..u64`, `i8..i64`, `f32`, `f64`, `[T; N]` where `T` is byte-zero-valid, ZSTs, and primitive arrays/tuples of these. For anything else, prefer `MaybeUninit` + per-field initialization.

## Cross-references

- For migration mechanics from edition 2021 to 2024 (including the `unsafe_op_in_unsafe_fn` switch), see [[rust-syntax-edition-2024]].
- For FFI specifics (`unsafe extern`, `BorrowedFd`/`OwnedFd`, `#[repr(C)]`), see [[rust-impl-ffi-bindgen]].
- For atomics as the safe replacement for `static mut` raw access, see [[rust-impl-concurrency]].
- For the borrow checker that `unsafe` does NOT disable, see [[rust-syntax-borrowing]].
- For Miri install/use, see [[rust-core-toolchain]].
