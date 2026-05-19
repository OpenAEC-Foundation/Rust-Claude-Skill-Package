# Borrowing: API Reference

Signatures and behavior for the borrow-related primitives. All signatures verified against `std` documentation for Rust 1.85+, edition 2024.

---

## Reference types: `&T` and `&mut T`

The compiler-built reference types. Neither is a struct: their behavior is rooted in the language itself.

### `&T` (shared / immutable reference)

```text
&'a T
```

- Many simultaneous `&T` to the same `T` are allowed.
- `&T: Copy`. Copying a shared reference is free; it does not affect the borrow set.
- Implements `Deref<Target = T>`: `*r` reads the pointee.
- `&T` is `Send` iff `T: Sync`. `&T` is `Sync` iff `T: Sync`.

### `&mut T` (exclusive / mutable reference)

```text
&'a mut T
```

- Exactly **one** live `&mut T` to a given `T` may exist at a time. No `&T` may coexist.
- `&mut T: !Copy`. Passing it moves it; the caller must reborrow (often implicit) to use it after a call.
- Implements `Deref<Target = T>` and `DerefMut<Target = T>`.
- `&mut T` is `Send` iff `T: Send`. `&mut T` is `Sync` iff `T: Sync`.

---

## `std::cell::Cell<T>`

Source: https://doc.rust-lang.org/std/cell/struct.Cell.html

Interior mutability with no runtime cost. Does not expose references to its contents.

```rust
pub struct Cell<T: ?Sized> { /* fields */ }
```

### Construction

```rust
impl<T> Cell<T> {
    pub const fn new(value: T) -> Cell<T>;
}
```

### Reading and writing

```rust
impl<T> Cell<T> {
    pub fn set(&self, val: T);
    pub fn replace(&self, val: T) -> T;
    pub fn swap(&self, other: &Cell<T>);
    pub fn into_inner(self) -> T;
    pub fn take(&self) -> T where T: Default;
}

impl<T: Copy> Cell<T> {
    pub fn get(&self) -> T;
    pub fn update<F: FnOnce(T) -> T>(&self, f: F) -> T; // since 1.71
}
```

### Properties

- `Cell<T>: !Sync` always.
- `Cell<T>: Send` iff `T: Send`.
- ALWAYS prefer `Cell` over `RefCell` when `T: Copy` or swap-only semantics suffice. Zero runtime cost.

---

## `std::cell::RefCell<T>`

Source: https://doc.rust-lang.org/std/cell/struct.RefCell.html

Interior mutability with runtime borrow tracking. Panics on violation.

```rust
pub struct RefCell<T: ?Sized> { /* fields */ }
```

### Construction

```rust
impl<T> RefCell<T> {
    pub const fn new(value: T) -> RefCell<T>;
    pub fn into_inner(self) -> T;
}
```

### Borrowing

```rust
impl<T: ?Sized> RefCell<T> {
    pub fn borrow(&self) -> Ref<'_, T>;
    pub fn borrow_mut(&self) -> RefMut<'_, T>;
    pub fn try_borrow(&self) -> Result<Ref<'_, T>, BorrowError>;
    pub fn try_borrow_mut(&self) -> Result<RefMut<'_, T>, BorrowMutError>;
    pub fn replace(&self, t: T) -> T;
    pub fn replace_with<F: FnOnce(&mut T) -> T>(&self, f: F) -> T;
    pub fn swap(&self, other: &RefCell<T>);
    pub fn get_mut(&mut self) -> &mut T;     // statically safe, no runtime check
}
```

### `Ref<'_, T>` and `RefMut<'_, T>`

```rust
pub struct Ref<'b, T: ?Sized + 'b> { /* fields */ }
pub struct RefMut<'b, T: ?Sized + 'b> { /* fields */ }
```

Both impl `Deref<Target = T>`. `RefMut` also impls `DerefMut`. Borrow ends when the smart pointer drops.

Associated functions of note:

```rust
impl<'b, T: ?Sized> Ref<'b, T> {
    pub fn map<U: ?Sized, F: FnOnce(&T) -> &U>(orig: Ref<'b, T>, f: F) -> Ref<'b, U>;
    pub fn clone(orig: &Ref<'b, T>) -> Ref<'b, T>;
}

impl<'b, T: ?Sized> RefMut<'b, T> {
    pub fn map<U: ?Sized, F: FnOnce(&mut T) -> &mut U>(orig: RefMut<'b, T>, f: F) -> RefMut<'b, U>;
}
```

### Properties

- `RefCell<T>: !Sync` always. Use `Mutex<T>` or `RwLock<T>` for multi-thread.
- `RefCell<T>: Send` iff `T: Send`.
- ALWAYS use `try_borrow*` when re-entry is plausible. Otherwise panics.

---

## `std::cell::UnsafeCell<T>`

Source: https://doc.rust-lang.org/std/cell/struct.UnsafeCell.html

The only **sound primitive** for interior mutability. All higher-level cells (`Cell`, `RefCell`, `Mutex`, `RwLock`, `Atomic*`) wrap `UnsafeCell` internally.

```rust
pub struct UnsafeCell<T: ?Sized> { /* fields */ }

impl<T> UnsafeCell<T> {
    pub const fn new(value: T) -> UnsafeCell<T>;
    pub fn into_inner(self) -> T;
}

impl<T: ?Sized> UnsafeCell<T> {
    pub const fn get(&self) -> *mut T;
    pub fn get_mut(&mut self) -> &mut T;
    pub fn raw_get(this: *const UnsafeCell<T>) -> *mut T;
}
```

Building on `UnsafeCell::get()` to obtain `&mut T` from `&UnsafeCell<T>` requires `unsafe` and the caller must uphold the no-aliasing invariant manually. NEVER use `UnsafeCell` directly unless you are building a new sync primitive. Use `Cell` / `RefCell` / `Mutex` instead.

---

## `std::sync::Mutex<T>`

Source: https://doc.rust-lang.org/std/sync/struct.Mutex.html

Thread-safe interior mutability. Blocking lock.

```rust
pub struct Mutex<T: ?Sized> { /* fields */ }
```

### Construction

```rust
impl<T> Mutex<T> {
    pub const fn new(t: T) -> Mutex<T>;
    pub fn into_inner(self) -> LockResult<T>;
}
```

### Locking

```rust
impl<T: ?Sized> Mutex<T> {
    pub fn lock(&self) -> LockResult<MutexGuard<'_, T>>;
    pub fn try_lock(&self) -> TryLockResult<MutexGuard<'_, T>>;
    pub fn is_poisoned(&self) -> bool;
    pub fn clear_poison(&self);            // since 1.61
    pub fn get_mut(&mut self) -> LockResult<&mut T>;
}
```

### `MutexGuard<'_, T>`

```rust
pub struct MutexGuard<'a, T: ?Sized + 'a> { /* fields */ }
```

- Impls `Deref<Target = T>` and `DerefMut<Target = T>`.
- Drop releases the lock.
- `MutexGuard<'_, T>: !Send`. The thread that locked must unlock.
- `MutexGuard<'_, T>: Sync` iff `T: Sync`.

### Properties

- `Mutex<T>: Send + Sync` iff `T: Send`.
- Poisoning: if a thread panics while holding the lock, `Mutex` enters the poisoned state. `lock()` returns `Err(PoisonError)`; call `.into_inner()` on the error to proceed.
- NEVER hold a `std::sync::MutexGuard` across `.await` in async code. Use `tokio::sync::Mutex` instead.

---

## Slice splitters (returns disjoint `&mut [T]` halves)

Source: https://doc.rust-lang.org/std/primitive.slice.html

```rust
impl<T> [T] {
    pub fn split_at_mut(&mut self, mid: usize) -> (&mut [T], &mut [T]);
    pub fn split_at_mut_checked(&mut self, mid: usize) -> Option<(&mut [T], &mut [T])>;  // since 1.80
    pub fn split_first_mut(&mut self) -> Option<(&mut T, &mut [T])>;
    pub fn split_last_mut(&mut self) -> Option<(&mut T, &mut [T])>;
    pub fn chunks_mut(&mut self, chunk_size: usize) -> ChunksMut<'_, T>;
    pub fn chunks_exact_mut(&mut self, chunk_size: usize) -> ChunksExactMut<'_, T>;
    pub fn split_mut<F: FnMut(&T) -> bool>(&mut self, pred: F) -> SplitMut<'_, T, F>;
    pub fn iter_mut(&mut self) -> IterMut<'_, T>;
}
```

- `split_at_mut(mid)` **panics** if `mid > len`. Use `split_at_mut_checked` for fallible variant.
- `chunks_mut`, `iter_mut`, etc. yield disjoint `&mut T` items lazily.
- ALWAYS use these for two-mutable-pieces-of-one-Vec. NEVER attempt `(&mut v[0], &mut v[1])`: both reborrow the entire Vec.

---

## `Borrow` and `BorrowMut` traits

Source: https://doc.rust-lang.org/std/borrow/trait.Borrow.html

Generic trait used for hash-map keys and similar abstractions. Different from the language-level `&` operator.

```rust
pub trait Borrow<Borrowed: ?Sized> {
    fn borrow(&self) -> &Borrowed;
}

pub trait BorrowMut<Borrowed: ?Sized>: Borrow<Borrowed> {
    fn borrow_mut(&mut self) -> &mut Borrowed;
}
```

Standard impls:

- `String: Borrow<str>`.
- `Vec<T>: Borrow<[T]>`.
- `Box<T>: Borrow<T>`.
- Blanket: `T: Borrow<T>` for every type.

Hash and Eq requirement: `Borrow::borrow(x)` and `Borrow::borrow(y)` must produce values whose `Hash` and `Eq` results agree with `x.hash()` and `x == y`. This is what allows `HashMap<String, V>::get(&str)` to work.

---

## `AsRef` and `AsMut` traits

Source: https://doc.rust-lang.org/std/convert/trait.AsRef.html

Used for cheap conversion, especially in function signatures.

```rust
pub trait AsRef<T: ?Sized> {
    fn as_ref(&self) -> &T;
}

pub trait AsMut<T: ?Sized> {
    fn as_mut(&mut self) -> &mut T;
}
```

Common impls:

- `String: AsRef<str>`, `String: AsRef<[u8]>`, `String: AsRef<Path>`.
- `PathBuf: AsRef<Path>`.
- `Vec<T>: AsRef<[T]>`.
- `&T: AsRef<U>` whenever `T: AsRef<U>` (transitive).

ALWAYS prefer `Borrow` for hash-map/key contexts (semantic equivalence required). ALWAYS prefer `AsRef` for generic conversion in function arguments (`fn read<P: AsRef<Path>>(p: P)`).
