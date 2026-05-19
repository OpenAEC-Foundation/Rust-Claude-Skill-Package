# Memory Model: Concept Surface

Trait signatures, smart pointer signatures, marker traits. All signatures verified against the Rust 1.85+ standard library (edition 2024).

---

## Marker traits

### `Copy`

```rust
pub trait Copy: Clone { }
```

- Empty trait, no methods.
- `Clone` is a **supertrait**: every `Copy` type also implements `Clone`.
- The compiler treats values of `Copy` types as **bit-by-bit copied** on assignment, function call, and return.
- Constraint: a type implementing `Drop` can NEVER implement `Copy`.
- Constraint: all fields/variants must be `Copy`.
- Auto-implemented for: tuples of `Copy` types, function pointers, function items, closures with `Copy`-only captures (or no captures).

Source: `https://doc.rust-lang.org/std/marker/trait.Copy.html`, `https://doc.rust-lang.org/reference/special-types-and-traits.html`

### `Clone`

```rust
pub trait Clone: Sized {
    fn clone(&self) -> Self;

    fn clone_from(&mut self, source: &Self) {
        *self = source.clone();
    }
}
```

- `clone()` returns a new owned `Self`.
- `clone_from(&mut self, source: &Self)` can be overridden to reuse the existing allocation (default impl just assigns the clone).
- Can be `#[derive(Clone)]` if all fields are `Clone`.
- For a `Copy` type, idiomatic impl is `fn clone(&self) -> Self { *self }`.

Source: `https://doc.rust-lang.org/std/clone/trait.Clone.html`

### `Drop`

```rust
pub trait Drop {
    fn drop(&mut self);
}
```

- Single required method.
- Called automatically when the owner goes out of scope.
- Cannot be invoked directly (compile error E0040).
- To drop early, use `std::mem::drop(value)` (a one-line function that takes the value by value).
- Calling `panic!()` inside `Drop::drop` during unwind triggers a double panic, which aborts.
- Mutually exclusive with `Copy`.

Source: `https://doc.rust-lang.org/std/ops/trait.Drop.html`

### `Sized`

```rust
pub trait Sized { }
```

- Marker, no methods.
- Implemented by the compiler for all statically-sized types.
- All generic type parameters carry an **implicit `Sized` bound** (except `Self` in traits).
- Relax with `T: ?Sized` for trait objects, slices `[T]`, `str`, dynamically sized types.

Source: `https://doc.rust-lang.org/std/marker/trait.Sized.html`

### `Send`

```rust
pub unsafe auto trait Send { }
```

- Auto-trait: implemented automatically by the compiler when all fields are `Send`.
- Meaning: it is safe to **transfer ownership** of a value of this type to another thread.
- Negative impl on raw pointers (`*const T`, `*mut T`).
- Manual implementation requires `unsafe impl`.

### `Sync`

```rust
pub unsafe auto trait Sync { }
```

- Auto-trait.
- Equivalence: `T: Sync` iff `&T: Send`.
- Meaning: it is safe to share `&T` between threads.
- Negative impl on `Cell<T>`, `RefCell<T>`, `OnceCell<T>`, `Rc<T>`, raw pointers.

Source for both: `https://doc.rust-lang.org/reference/special-types-and-traits.html`

---

## Smart pointer signatures

### `Box<T>`

```rust
pub struct Box<T: ?Sized, A: Allocator = Global> { /* private */ }

impl<T> Box<T> {
    pub fn new(x: T) -> Box<T>;
    pub fn pin(x: T) -> Pin<Box<T>>;
}

impl<T: ?Sized, A: Allocator> Box<T, A> {
    pub fn leak<'a>(b: Box<T, A>) -> &'a mut T where A: 'a;
    pub fn into_raw(b: Box<T, A>) -> *mut T;
    pub unsafe fn from_raw(raw: *mut T) -> Box<T>;
}
```

- `Send + Sync` if `T: Send + Sync`.
- Single owner; dropping the `Box` deallocates the heap memory and drops `T`.

Source: `https://doc.rust-lang.org/std/boxed/struct.Box.html`

### `Rc<T>`

```rust
pub struct Rc<T: ?Sized, A: Allocator = Global> { /* private */ }

impl<T> Rc<T> {
    pub fn new(value: T) -> Rc<T>;
    pub fn new_cyclic<F>(data_fn: F) -> Rc<T>
        where F: FnOnce(&Weak<T>) -> T;
}

impl<T: ?Sized> Rc<T> {
    pub fn clone(this: &Rc<T>) -> Rc<T>;            // associated form
    pub fn downgrade(this: &Rc<T>) -> Weak<T>;
    pub fn strong_count(this: &Rc<T>) -> usize;
    pub fn weak_count(this: &Rc<T>) -> usize;
    pub fn get_mut(this: &mut Rc<T>) -> Option<&mut T>;
    pub fn try_unwrap(this: Rc<T>) -> Result<T, Rc<T>>;
}
```

- `!Send + !Sync` (explicit negative impls).
- Non-atomic refcount.
- Many inherent methods are **associated functions** (called as `Rc::method(&rc)`) to avoid clashing with methods of inner `T`.

Source: `https://doc.rust-lang.org/std/rc/struct.Rc.html`

### `Arc<T>`

```rust
pub struct Arc<T: ?Sized, A: Allocator = Global> { /* private */ }

impl<T> Arc<T> {
    pub fn new(data: T) -> Arc<T>;
    pub fn new_cyclic<F>(data_fn: F) -> Arc<T>
        where F: FnOnce(&Weak<T>) -> T;
}

impl<T: ?Sized> Arc<T> {
    pub fn clone(this: &Arc<T>) -> Arc<T>;
    pub fn downgrade(this: &Arc<T>) -> Weak<T>;
    pub fn strong_count(this: &Arc<T>) -> usize;
    pub fn weak_count(this: &Arc<T>) -> usize;
    pub fn get_mut(this: &mut Arc<T>) -> Option<&mut T>;
    pub fn make_mut(this: &mut Arc<T>) -> &mut T where T: Clone;
    pub fn try_unwrap(this: Arc<T>) -> Result<T, Arc<T>>;
}
```

- `Send + Sync` when `T: Send + Sync`.
- Atomic refcount, more expensive than `Rc`.
- `Arc::make_mut` performs **clone-on-write**: clones if shared, returns `&mut` to inner.
- `Arc::get_mut`: returns `Some(&mut T)` only if refcount is exactly 1.

Source: `https://doc.rust-lang.org/std/sync/struct.Arc.html`

---

## Interior mutability primitives

### `UnsafeCell<T>`

```rust
pub struct UnsafeCell<T: ?Sized> { /* private */ }

impl<T> UnsafeCell<T> {
    pub const fn new(value: T) -> UnsafeCell<T>;
    pub fn into_inner(self) -> T;
}

impl<T: ?Sized> UnsafeCell<T> {
    pub const fn get(&self) -> *mut T;
    pub const fn raw_get(this: *const Self) -> *mut T;
    pub const fn get_mut(&mut self) -> &mut T;
}
```

- **Only sound primitive** for mutation through a shared reference.
- Implements `Send` if `T: Send`.
- Does NOT implement `Sync` (intentional; opt-in via wrapper types).
- All other interior-mutability types are built on this.

Source: `https://doc.rust-lang.org/std/cell/struct.UnsafeCell.html`

### `Cell<T>`

```rust
pub struct Cell<T: ?Sized> { /* private */ }

impl<T> Cell<T> {
    pub const fn new(value: T) -> Cell<T>;
    pub fn set(&self, val: T);
    pub fn replace(&self, val: T) -> T;
    pub fn into_inner(self) -> T;
}

impl<T: Copy> Cell<T> {
    pub fn get(&self) -> T;
}

impl<T: Default> Cell<T> {
    pub fn take(&self) -> T;
}
```

- Hands out **no references** to the inner value; only moves values in/out.
- `get()` requires `T: Copy`.
- `take()` requires `T: Default`.
- `!Sync`.

Source: `https://doc.rust-lang.org/std/cell/struct.Cell.html`

### `RefCell<T>`

```rust
pub struct RefCell<T: ?Sized> { /* private */ }

impl<T> RefCell<T> {
    pub const fn new(value: T) -> RefCell<T>;
    pub fn into_inner(self) -> T;
}

impl<T: ?Sized> RefCell<T> {
    pub fn borrow(&self) -> Ref<'_, T>;
    pub fn borrow_mut(&self) -> RefMut<'_, T>;
    pub fn try_borrow(&self) -> Result<Ref<'_, T>, BorrowError>;
    pub fn try_borrow_mut(&self) -> Result<RefMut<'_, T>, BorrowMutError>;
}
```

- Runtime borrow checking.
- `borrow()` and `borrow_mut()` panic on violation.
- `try_*` variants return a `Result` instead of panicking.
- `!Sync`.

Source: `https://doc.rust-lang.org/std/cell/struct.RefCell.html`

### Thread-safe equivalents

| Single-threaded | Thread-safe |
|-----------------|-------------|
| `Cell<T>` | (use `Mutex<T>` or `AtomicX` for primitives) |
| `RefCell<T>` | `RwLock<T>` (multi-reader) or `Mutex<T>` (exclusive) |
| `OnceCell<T>` | `OnceLock<T>` (Rust 1.70+) |

Mutex signature:

```rust
pub struct Mutex<T: ?Sized> { /* private */ }
impl<T> Mutex<T> {
    pub const fn new(t: T) -> Mutex<T>;
    pub fn lock(&self) -> LockResult<MutexGuard<'_, T>>;
    pub fn try_lock(&self) -> TryLockResult<MutexGuard<'_, T>>;
    pub fn into_inner(self) -> LockResult<T>;
    pub fn get_mut(&mut self) -> LockResult<&mut T>;
}
```

`MutexGuard<'_, T>` is `!Send`: it must be dropped on the thread that locked it.

Source: `https://doc.rust-lang.org/std/sync/struct.Mutex.html`

---

## Niche-optimization-friendly types

```rust
// In std::num
pub struct NonZeroU8(/* private */);
pub struct NonZeroU16(/* private */);
pub struct NonZeroU32(/* private */);
pub struct NonZeroU64(/* private */);
pub struct NonZeroU128(/* private */);
pub struct NonZeroUsize(/* private */);
// Plus signed variants.

// In std::ptr
pub struct NonNull<T: ?Sized> { /* private */ }
```

All of these have **layout-invariant niches** that the compiler uses to pack `Option<T>` into the same size as `T`:

```rust
use std::num::NonZeroU32;
use std::mem::size_of;

assert_eq!(size_of::<NonZeroU32>(), 4);
assert_eq!(size_of::<Option<NonZeroU32>>(), 4);   // niche optimization
assert_eq!(size_of::<Option<u32>>(), 8);          // padding for discriminant
```

Source: `https://doc.rust-lang.org/std/num/struct.NonZeroU32.html`
