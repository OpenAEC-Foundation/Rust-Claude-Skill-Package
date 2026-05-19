# rust-syntax-unsafe : Methods / API surface

This file is the deep reference for unsafe Rust as of Rust 1.85 / edition 2024. Cross-reference SKILL.md for the deterministic rules; this file is for "what is the exact API surface" and "what is the exact contract".

## 1. The 8 superpowers in detail

The Reference [unsafety][ref-unsafety] page is the only normative source. The historical "5 superpowers" wording from earlier editions of The Book is INCOMPLETE for edition 2024.

### 1. Dereferencing a raw pointer (`*const T`, `*mut T`)

Syntax: `*ptr` inside an `unsafe { }` block. UB unless ALL four of:

- `ptr` is non-null.
- `ptr` is properly aligned for `T` (alignment is `align_of::<T>()`).
- `ptr` points into a single live allocation that covers at least `size_of::<T>()` bytes starting at `ptr`.
- The bytes at `ptr` form a valid value of `T` (relevant for `bool`, `char`, references, enums, `NonZero*`, function pointers).

ALWAYS prove all four in the `// SAFETY:` comment, even if some are trivial.

### 2. Calling an unsafe function

Syntax: `unsafe { f() }`. The `unsafe fn` signature delegates ALL its preconditions to the caller. The caller's `// SAFETY:` comment MUST enumerate which precondition is satisfied at this call site, not merely restate "we are calling an unsafe fn".

The `unsafe_op_in_unsafe_fn` lint (warn-by-default in edition 2024) requires that calls to unsafe fns from inside another `unsafe fn` ALSO appear in an inner `unsafe { }` block.

### 3. Reading or writing a mutable (or unsafe external) `static`

Syntax: `unsafe { COUNTER += 1; }`. UB if any thread races with this access. Single-threaded programs may use this soundly with `// SAFETY: single-threaded program`. Multi-threaded code MUST use atomics (`AtomicX`), a `Mutex<T>`, or `OnceLock<T>` instead.

Edition 2024: `static_mut_refs` is `deny`-by-default. NEVER take a `&` or `&mut` to a `static mut`; use raw pointers via `addr_of!` / `addr_of_mut!` / `&raw const` / `&raw mut`.

### 4. Implementing an `unsafe trait`

Syntax: `unsafe impl Trait for T { }`. Used for `Send`, `Sync`, `GlobalAlloc`, `Allocator` (unstable), and user-defined unsafe traits. The `unsafe impl` declaration asserts that the type satisfies the trait's documented invariants beyond what the compiler can verify.

Auto-traits (`Send`, `Sync`, `Unpin`) are implemented automatically based on field structure; the `unsafe impl` form is used only when overriding (e.g. asserting `Send` for a type that contains raw pointers, where the compiler defaults to `!Send`).

### 5. Accessing a `union` field

Syntax: `unsafe { u.field }` for reads or non-assigning writes. Assignment to a union field of `Copy` type is safe. Reading a field produces the bytes interpreted as that field's type; if those bytes are not a valid value of that type, this is UB (category 9, invalid value).

### 6. Declaring items inside `unsafe extern { ... }`

Syntax in edition 2024:

```rust
unsafe extern "C" {
    pub fn frequency() -> u64;                  // implicitly unsafe to call
    pub unsafe fn read_unchecked(p: *const u8); // explicitly unsafe
    pub safe fn audited_fn(x: i32) -> i32;      // per-item safe (2024)
}
```

The block is `unsafe extern` because declaring an extern signature ASSERTS to the linker / loader that the symbol has the declared ABI and signature. Each item defaults to `unsafe fn`; the `safe` per-item modifier is new in edition 2024 and removes the need for an `unsafe { }` block at the call site.

### 7. Calling a `#[target_feature]`-gated function

Syntax: `unsafe { _mm_add_ps(a, b) }`. The callee uses CPU features not present in the caller's compilation target. Calling it on a CPU without those features is UB (category 7).

Pattern: gate at runtime with `is_x86_feature_detected!("avx2")` and ensure the unsafe call is only reachable through that gate. See [references/examples.md](examples.md) for the runtime-dispatch pattern.

Rust 1.86 introduced `#[target_feature]` on safe functions: when the caller and callee agree on a feature set via the attribute, the call site need not be `unsafe`. This is forward-compatible only; on stable Rust 1.85 the call site IS unsafe.

### 8. Applying an unsafe attribute

Syntax:

```rust
#[unsafe(no_mangle)]
#[unsafe(link_section = ".init_array")]
#[unsafe(export_name = "my_symbol")]
#[unsafe(used)]
```

These attributes affect the linker output in ways that can introduce symbol collisions, undefined linker behavior, or violations of the calling-program's assumptions. Edition 2024 made the `unsafe(...)` wrapper mandatory; pre-2024 the bare attributes were allowed.

The compiler does NOT enforce a `// SAFETY:` comment above these, but EVERY reviewer SHOULD reject changes without one.

## 2. Undefined Behavior, category by category (Reference verbatim contracts)

### Category 1 : Data races

> "A data race is defined as one or more concurrent accesses to a memory location, at least one of which is a write, that are not synchronized by a happens-before relation."

The atomics in `core::sync::atomic` provide the happens-before relations: `Ordering::Relaxed` synchronizes the access itself but not surrounding memory; `Ordering::AcqRel` / `Ordering::SeqCst` synchronize surrounding memory.

### Category 2 : Dangling or misaligned pointer access

> "A pointer is dangling if not all of the bytes it points to are part of the same live allocation. Allocations of size zero are also considered live, and a pointer pointing past the end of an allocation does not refer to bytes that are part of that allocation."

A zero-sized read from a properly-aligned non-null `*const T` where `size_of::<T>() == 0` is SOUND (the bytes pointed to are vacuously in-allocation). All other cases require proof of in-allocation status.

Alignment: `align_of::<T>()` bytes. Use `<*const T>::is_aligned()` (Rust 1.79+) to check at runtime. NEVER cast `*const u8` to `*const u32` without first checking alignment.

### Category 3 : Out-of-bounds place projection

> "An out-of-bounds place projection occurs when a place expression is evaluated whose computed address is outside the allocation that gave rise to the place."

Indexing past the end of an array is UB even WITHOUT dereferencing the resulting pointer in source: `arr[10]` for `arr: [u8; 5]` is UB because the place projection itself is out of bounds. Use `slice::get(i)` for bounds-checked access.

### Category 4 : Breaking pointer aliasing rules

> "`&T` must point to memory that is not mutated while they are live (except for data inside an `UnsafeCell<U>`), and `&mut T` must point to memory that is not read or written by any pointer not derived from the reference and that no other reference points to while they are live."

This is the MOST COMMON UB in unsafe code. The Stacked Borrows / Tree Borrows model in Miri operationalizes this. ANY time you have both a `&mut T` and a `*mut T` to the same memory active in the same unsafe block, you have potential aliasing UB.

The fix: either use raw pointers exclusively for the duration of the unsafe operation, or use safe references exclusively. NEVER mix.

### Category 5 : Mutating immutable bytes

> "The bytes pointed to by a shared reference, including transitively through other references and `Box`es, are immutable. The bytes pointed to by a non-`UnsafeCell` shared reference are also immutable through any pointer derived from the reference."

Even casting `&T` to `*mut T` and writing through it is UB unless the underlying memory was reached via `UnsafeCell<T>`. ALWAYS go through `UnsafeCell::get` to obtain a writable `*mut T` from a shared reference.

### Category 6 : Invoking UB via compiler intrinsics

Examples:

- `core::hint::unreachable_unchecked()` when reached.
- `core::intrinsics::transmute_unchecked` (unstable) with incompatible types.
- `core::intrinsics::assume(false)`.
- `<*const T>::offset` producing a result outside the original allocation.
- `<*const T>::offset_from` between pointers from different allocations.

### Category 7 : Executing code compiled with unsupported platform features

The `target_feature` superpower exists precisely because the compiler emits instructions assuming the listed features are available. Calling such a function on a CPU that lacks them is UB. Runtime-dispatch via `is_x86_feature_detected!` etc. is the correct pattern.

### Category 8 : Wrong call ABI or disallowed unwind

`extern "C"` functions in Rust are `panic = abort` by default for callbacks. Unwinding a panic across an `extern "C"` boundary that disallows it is UB. Use `extern "C-unwind"` (stable since 1.71) when the callee may unwind.

### Category 9 : Producing an invalid value

The Reference lists, verbatim, what counts as invalid:

- `bool` whose byte is not 0 or 1.
- A null `fn` pointer.
- A `char` outside the Unicode scalar value range or a surrogate.
- A `!` value (the never type has NO valid representation).
- An uninitialized integer, float, or raw pointer.
- An enum discriminant out of range.
- A null, unaligned, or dangling reference (`&T`, `&mut T`) or `Box<T>`.
- A wide pointer (slice, trait object) whose metadata is invalid.

"Producing" means creating the value in source. `let b: bool = mem::transmute(2u8)` is UB even if `b` is never read.

### Category 10 : Incorrect inline assembly use

The `asm!` macro requires precise register-constraint declarations. Violating them is UB. See the [Reference inline-asm chapter][ref-asm] for the per-platform contract.

### Category 11 : Violating Rust runtime assumptions

Examples:

- `longjmp` (via FFI) skipping Rust destructors.
- `exit(3)` while other threads hold non-mem locks the kernel does not release.
- Crossing thread boundaries with `MutexGuard` or other `!Send` values.

### Category 12 : Const-context provenance violations

In a `const` evaluator context, producing a pointer whose ordering with another pointer cannot be statically determined is UB. This is relevant when writing `const fn` that does pointer arithmetic.

## 3. Strict-provenance API surface (Rust 1.84+)

### Methods on `*const T` and `*mut T`

- `addr(self) -> usize` : observe the integer address. Does NOT expose provenance. The result CANNOT be round-tripped to a usable pointer.
- `expose_provenance(self) -> usize` : observe AND publish provenance into the global provenance pool. Use this when you NEED an int-to-ptr round-trip.
- `with_addr(self, addr: usize) -> Self` : produce a new pointer with the receiver's provenance and the specified address. Preferred over `(ptr as usize + n) as *const T`.
- `map_addr(self, f: impl FnOnce(usize) -> usize) -> Self` : same, in closure form.
- `is_null(self) -> bool` : runtime null check.
- `is_aligned(self) -> bool` (1.79+) : runtime alignment check for `align_of::<T>()`.

### Free functions in `core::ptr`

- `with_exposed_provenance::<T>(addr: usize) -> *const T` : materialize a `*const T` from an integer that was previously exposed via `expose_provenance`.
- `with_exposed_provenance_mut::<T>(addr: usize) -> *mut T` : mutable variant.
- `null::<T>() -> *const T` : null pointer constructor.
- `null_mut::<T>() -> *mut T` : mutable variant.
- `addr_of!(place) -> *const T` : raw pointer to a place WITHOUT going through a reference. Critical for `static mut` and packed-struct fields.
- `addr_of_mut!(place) -> *mut T` : mutable variant.

### Native syntax (Rust 1.82+, stable)

- `&raw const place` : equivalent to `core::ptr::addr_of!(place)`.
- `&raw mut place` : equivalent to `core::ptr::addr_of_mut!(place)`.

### Provenance rules (informal)

1. Every pointer has a provenance: a token identifying the allocation it was derived from.
2. Two pointers with the same address but different provenance are NOT interchangeable.
3. `<*const T>::offset(n)` preserves provenance.
4. `<*const T>::with_addr(addr)` keeps THIS pointer's provenance, changes the address.
5. `ptr as usize` (plain cast) loses provenance silently. The integer cannot be used to reconstruct a working pointer on strict-provenance hardware.
6. `addr as *const T` (plain cast) produces a pointer with synthesized "no provenance" provenance. Dereferencing it is UB unless the allocator happens to expose this address via `with_exposed_provenance` semantics.

## 4. `unsafe_op_in_unsafe_fn` lint (edition 2024 warn-by-default)

Before edition 2024:

```rust
unsafe fn old(p: *const i32) -> i32 { *p }  // bare deref allowed
```

In edition 2024:

```rust
unsafe fn new(p: *const i32) -> i32 {
    // SAFETY: caller upholds `p` is non-null, aligned, in-allocation, and
    // points to an initialized `i32`.
    unsafe { *p }
}
```

The lint can be set to `deny`:

```rust
#![deny(unsafe_op_in_unsafe_fn)]
```

Most production lint configurations do this; it elevates the warning to a hard error and prevents the pre-2024 pattern from re-entering the codebase.

The rationale: `unsafe fn` declares a PUBLIC unsafe contract; the inner `unsafe { }` block marks WHICH operations are actually unsafe. Conflating these (pre-2024 default) hurts code review and makes it harder to discover the actual unsafe ops in a long function.

## 5. Miri verification

### Installation

```bash
rustup toolchain install nightly --component miri
cargo +nightly miri setup    # one-time, downloads stdlib MIR
```

### Run

```bash
cargo +nightly miri test     # run all tests under Miri
cargo +nightly miri run      # run the main binary under Miri
```

### Environment

```bash
# Treat warnings as errors:
MIRIFLAGS="-Zmiri-strict-provenance" cargo +nightly miri test

# More aggressive aliasing model (Tree Borrows):
MIRIFLAGS="-Zmiri-tree-borrows" cargo +nightly miri test
```

### What Miri detects

- Use after free, double free, leaks.
- Out-of-bounds memory accesses.
- Invalid uses of uninitialized memory.
- Violation of aliasing rules (Stacked Borrows / Tree Borrows).
- Provenance violations (with `-Zmiri-strict-provenance`).
- Data races (in `-Zmiri-isolation-error=warn-nobacktrace` mode for std threading).
- Invalid values per Reference category 9.

### What Miri does NOT detect

- UB that depends on the specific machine (e.g. category 7, missing target features).
- UB introduced by FFI code that Miri does not interpret.
- All possible code paths (Miri runs only the paths your tests exercise).

CI baseline: every crate containing `unsafe` MUST run `cargo +nightly miri test` and treat Miri failures as build failures. See [[rust-impl-testing]] for the workflow.

## 6. Soundness contract template

When writing `unsafe fn`, the docstring MUST include a `# Safety` section enumerating every precondition:

```rust
/// Returns a slice over `len` `u8` values starting at `ptr`.
///
/// # Safety
///
/// 1. `ptr` MUST be non-null.
/// 2. `ptr` MUST be properly aligned (any address satisfies `align_of::<u8>()`).
/// 3. `ptr` MUST point into a single live allocation of at least `len`
///    bytes starting at `ptr`.
/// 4. The bytes MUST be initialized (any byte pattern is a valid `u8`).
/// 5. The memory MUST NOT be mutated through any other pointer for the
///    duration `'a` of the returned slice.
pub unsafe fn from_raw_bytes<'a>(ptr: *const u8, len: usize) -> &'a [u8] {
    // SAFETY: preconditions 1, 2, 3, 4, 5 from `# Safety` are upheld by caller.
    unsafe { core::slice::from_raw_parts(ptr, len) }
}
```

This pattern is enforced by `clippy::missing_safety_doc` (default category `style`, often elevated to `deny` in production).

[ref-unsafety]: https://doc.rust-lang.org/reference/unsafety.html
[ref-ub]: https://doc.rust-lang.org/reference/behavior-considered-undefined.html
[ref-asm]: https://doc.rust-lang.org/reference/inline-assembly.html
