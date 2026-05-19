# Smart Pointers: API Reference

Method signatures and behavior for `Box`, `Rc`, `Arc`, `Weak`, `Cell`, `RefCell`, `OnceCell`, `OnceLock`, `LazyLock`, `LazyCell`, and `Pin`. All signatures verified against the Rust standard library for Rust 1.85+, edition 2024.

---

## `std::boxed::Box<T>`

Source: https://doc.rust-lang.org/std/boxed/struct.Box.html

```rust
pub struct Box<T: ?Sized, A: Allocator = Global>(/* fields */);
```

### Construction

```rust
impl<T> Box<T> {
    pub fn new(x: T) -> Box<T>;
    pub fn new_uninit() -> Box<MaybeUninit<T>>;
    pub fn pin(x: T) -> Pin<Box<T>>
        where T: Unpin;                // when T: Unpin, Pin<Box<T>> behaves like Box<T>
}
```

### Useful associated functions

```rust
impl<T: ?Sized> Box<T> {
    pub fn leak<'a>(b: Box<T>) -> &'a mut T
        where T: 'a;                   // promotes to 'static-ish reference; memory leaked
    pub fn into_raw(b: Box<T>) -> *mut T;
    pub unsafe fn from_raw(raw: *mut T) -> Box<T>;
    pub fn as_ref(&self) -> &T;
    pub fn as_mut(&mut self) -> &mut T;
}
```

### Trait impls (most important)

- `Deref<Target = T>` and `DerefMut<Target = T>`: `*b` accesses the value.
- `Drop`: deallocates the heap memory and drops `T`.
- `Send` iff `T: Send`. `Sync` iff `T: Sync`.
- `Clone` iff `T: Clone`. Clones the contents into a new heap allocation.

### Boxed trait objects

```rust
let e: Box<dyn std::error::Error> = "boom".into();
let f: Box<dyn Fn(i32) -> i32 + Send> = Box::new(|x| x + 1);
```

`Box<dyn Trait>` stores `(data_ptr, vtable_ptr)`. Two words wide on 64-bit.

---

## `std::rc::Rc<T>`

Source: https://doc.rust-lang.org/std/rc/struct.Rc.html

```rust
pub struct Rc<T: ?Sized, A: Allocator = Global>(/* fields */);
```

### Construction

```rust
impl<T> Rc<T> {
    pub fn new(value: T) -> Rc<T>;
    pub fn new_cyclic<F>(data_fn: F) -> Rc<T>
        where F: FnOnce(&Weak<T>) -> T;
    pub fn pin(value: T) -> Pin<Rc<T>>;
}
```

### Cloning and counts

```rust
impl<T: ?Sized> Rc<T> {
    pub fn clone(this: &Rc<T>) -> Rc<T>;
    pub fn strong_count(this: &Rc<T>) -> usize;
    pub fn weak_count(this: &Rc<T>) -> usize;
    pub fn downgrade(this: &Rc<T>) -> Weak<T>;
    pub fn get_mut(this: &mut Rc<T>) -> Option<&mut T>; // Some only if strong=1, weak=0
    pub fn try_unwrap(this: Rc<T>) -> Result<T, Rc<T>>;
}
```

### `Weak<T>` (from `std::rc`)

```rust
impl<T> Weak<T> {
    pub fn new() -> Weak<T>;            // dangling weak that never upgrades
}
impl<T: ?Sized> Weak<T> {
    pub fn upgrade(&self) -> Option<Rc<T>>;
    pub fn strong_count(&self) -> usize;
    pub fn weak_count(&self) -> usize;
}
```

### Trait impls

- `!Send` and `!Sync` (single thread only).
- `Deref<Target = T>`. NOT `DerefMut`. Mutation requires interior mutability.

---

## `std::sync::Arc<T>`

Source: https://doc.rust-lang.org/std/sync/struct.Arc.html

```rust
pub struct Arc<T: ?Sized, A: Allocator = Global>(/* fields */);
```

API parallels `Rc<T>`. Differences:

```rust
impl<T> Arc<T> {
    pub fn new(value: T) -> Arc<T>;
    pub fn new_cyclic<F>(data_fn: F) -> Arc<T>
        where F: FnOnce(&Weak<T>) -> T;
    pub fn pin(data: T) -> Pin<Arc<T>>;
}
impl<T: ?Sized> Arc<T> {
    pub fn clone(this: &Arc<T>) -> Arc<T>;       // atomic increment
    pub fn strong_count(this: &Arc<T>) -> usize;
    pub fn weak_count(this: &Arc<T>) -> usize;
    pub fn downgrade(this: &Arc<T>) -> Weak<T>;  // sync::Weak
    pub fn get_mut(this: &mut Arc<T>) -> Option<&mut T>;
    pub fn try_unwrap(this: Arc<T>) -> Result<T, Arc<T>>;
    pub fn into_inner(this: Arc<T>) -> Option<T>;
}
```

### Trait impls

- `Arc<T>: Send` iff `T: Send + Sync`. `Arc<T>: Sync` iff `T: Send + Sync`.
- `Deref<Target = T>`. NOT `DerefMut`.
- Cloning is one atomic CAS; cheap but not free.

### `sync::Weak<T>`

Same surface as `rc::Weak<T>` but `Send + Sync` if `T: Send + Sync`.

---

## `std::cell::Cell<T>`

Source: https://doc.rust-lang.org/std/cell/struct.Cell.html

```rust
pub struct Cell<T: ?Sized> { /* fields */ }
```

### `T: Copy` path

```rust
impl<T: Copy> Cell<T> {
    pub fn get(&self) -> T;
}
```

### General methods

```rust
impl<T> Cell<T> {
    pub const fn new(value: T) -> Cell<T>;
    pub fn set(&self, val: T);
    pub fn swap(&self, other: &Cell<T>);
    pub fn replace(&self, val: T) -> T;
    pub fn into_inner(self) -> T;
}
impl<T: Default> Cell<T> {
    pub fn take(&self) -> T;            // replace with Default::default()
}
```

### Trait impls

- `!Sync`.
- `Send` iff `T: Send`.
- No `Deref`.

---

## `std::cell::RefCell<T>`

Source: https://doc.rust-lang.org/std/cell/struct.RefCell.html

```rust
pub struct RefCell<T: ?Sized> { /* fields */ }
```

### Methods

```rust
impl<T> RefCell<T> {
    pub const fn new(value: T) -> RefCell<T>;
    pub fn into_inner(self) -> T;
}
impl<T: ?Sized> RefCell<T> {
    pub fn borrow(&self) -> Ref<'_, T>;             // panics if mut-borrowed
    pub fn borrow_mut(&self) -> RefMut<'_, T>;      // panics if any borrow held
    pub fn try_borrow(&self) -> Result<Ref<'_, T>, BorrowError>;
    pub fn try_borrow_mut(&self) -> Result<RefMut<'_, T>, BorrowMutError>;
    pub fn replace(&self, t: T) -> T;               // requires no outstanding borrow
    pub fn swap(&self, other: &RefCell<T>);
    pub fn get_mut(&mut self) -> &mut T;            // &mut self bypasses runtime check
}
```

### Guard types

- `Ref<'b, T>`: derefs to `&T`. Drop releases the borrow.
- `RefMut<'b, T>`: derefs to `&mut T`. Drop releases the borrow.

### Trait impls

- `!Sync`.
- `Send` iff `T: Send`.

---

## `std::cell::OnceCell<T>`

Source: https://doc.rust-lang.org/std/cell/struct.OnceCell.html

```rust
pub struct OnceCell<T> { /* fields */ }

impl<T> OnceCell<T> {
    pub const fn new() -> OnceCell<T>;
    pub fn get(&self) -> Option<&T>;
    pub fn set(&self, value: T) -> Result<(), T>;
    pub fn get_or_init<F: FnOnce() -> T>(&self, f: F) -> &T;
    pub fn get_or_try_init<F, E>(&self, f: F) -> Result<&T, E>
        where F: FnOnce() -> Result<T, E>;
    pub fn into_inner(self) -> Option<T>;
    pub fn take(&mut self) -> Option<T>;
}
```

### Trait impls

- `!Sync`.
- `Send` iff `T: Send`.

---

## `std::sync::OnceLock<T>` (stable since 1.70)

Source: https://doc.rust-lang.org/std/sync/struct.OnceLock.html

```rust
pub struct OnceLock<T> { /* fields */ }

impl<T> OnceLock<T> {
    pub const fn new() -> OnceLock<T>;
    pub fn get(&self) -> Option<&T>;
    pub fn set(&self, value: T) -> Result<(), T>;
    pub fn get_or_init<F: FnOnce() -> T>(&self, f: F) -> &T;
    pub fn get_or_try_init<F, E>(&self, f: F) -> Result<&T, E>
        where F: FnOnce() -> Result<T, E>;
    pub fn wait(&self) -> &T;                   // since 1.86
    pub fn into_inner(self) -> Option<T>;
    pub fn take(&mut self) -> Option<T>;
}
```

### Trait impls

- `Sync` iff `T: Send + Sync`. Safe in `static`.
- `Send` iff `T: Send`.

---

## `std::sync::LazyLock<T, F>` (stable since 1.80)

Source: https://doc.rust-lang.org/std/sync/struct.LazyLock.html

```rust
pub struct LazyLock<T, F = fn() -> T> { /* fields */ }

impl<T, F: FnOnce() -> T> LazyLock<T, F> {
    pub const fn new(f: F) -> LazyLock<T, F>;
    pub fn force(this: &LazyLock<T, F>) -> &T;
    pub fn into_inner(this: LazyLock<T, F>) -> Result<T, F>;
}

impl<T, F: FnOnce() -> T> Deref for LazyLock<T, F> {
    type Target = T;
    fn deref(&self) -> &T;
}
```

### Trait impls

- `Sync` iff `T: Send + Sync` and `F: Send`.
- The `Deref` impl is what lets `static GREETING: LazyLock<String> = ...;` be used directly as `&*GREETING` (or `&GREETING` via auto-deref in many positions).

---

## `std::cell::LazyCell<T, F>` (stable since 1.80)

Source: https://doc.rust-lang.org/std/cell/struct.LazyCell.html

Single-thread variant of `LazyLock`. API is identical except types are `!Sync`.

```rust
pub struct LazyCell<T, F = fn() -> T> { /* fields */ }

impl<T, F: FnOnce() -> T> LazyCell<T, F> {
    pub const fn new(f: F) -> LazyCell<T, F>;
    pub fn force(this: &LazyCell<T, F>) -> &T;
    pub fn into_inner(this: LazyCell<T, F>) -> Result<T, F>;
}
```

---

## `std::pin::Pin<P>`

Source: https://doc.rust-lang.org/std/pin/struct.Pin.html

```rust
pub struct Pin<P> { /* fields */ }
```

### Safe constructors

```rust
impl<P: Deref<Target: Unpin>> Pin<P> {
    pub const fn new(pointer: P) -> Pin<P>;
}
impl<P: DerefMut<Target: Unpin>> Pin<P> {
    pub const fn new_unchecked(pointer: P) -> Pin<P>;   // unsafe constructor
}
```

For `T: Unpin`, `Pin::new(b: Box<T>)` is safe and trivial.

### Working methods

```rust
impl<P: Deref> Pin<P> {
    pub fn as_ref(&self) -> Pin<&P::Target>;
}
impl<P: DerefMut> Pin<P> {
    pub fn as_mut(&mut self) -> Pin<&mut P::Target>;
}
impl<P: Deref<Target: Unpin>> Pin<P> {
    pub fn into_inner(pin: Pin<P>) -> P;
}
```

### Macro: `std::pin::pin!`

```rust
let mut fut = std::pin::pin!(some_async_fn());        // stack-pins a future
```

Stack-pinning macro; produces a `Pin<&mut T>` from an expression, bound to the surrounding scope.

### The `Unpin` auto-trait

`Unpin` is automatically implemented for types that do not require pinning. Almost everything is `Unpin`. Opt OUT by including `PhantomPinned` as a field:

```rust
use std::marker::PhantomPinned;

struct SelfRef {
    data: String,
    ptr: *const String,
    _marker: PhantomPinned,    // !Unpin
}
```

For details on writing your own future and pin-projection, see [[rust-syntax-async-await]]/references/pinning.md.

---

## `std::sync::Mutex<T>` and `std::sync::RwLock<T>` (for `Arc<Mutex<T>>` / `Arc<RwLock<T>>` compositions)

Source: https://doc.rust-lang.org/std/sync/struct.Mutex.html, https://doc.rust-lang.org/std/sync/struct.RwLock.html

```rust
impl<T: ?Sized> Mutex<T> {
    pub fn lock(&self) -> LockResult<MutexGuard<'_, T>>;
    pub fn try_lock(&self) -> TryLockResult<MutexGuard<'_, T>>;
}
impl<T: ?Sized> RwLock<T> {
    pub fn read(&self) -> LockResult<RwLockReadGuard<'_, T>>;
    pub fn write(&self) -> LockResult<RwLockWriteGuard<'_, T>>;
    pub fn try_read(&self) -> TryLockResult<RwLockReadGuard<'_, T>>;
    pub fn try_write(&self) -> TryLockResult<RwLockWriteGuard<'_, T>>;
}
```

The `LockResult<G>` is `Result<G, PoisonError<G>>`. A poisoned mutex (panic while held) returns `Err`. Most code calls `.unwrap()` or `.expect("poisoned")` and treats poison as a programming error.

`MutexGuard` is `!Send` (the unlock must happen on the locking thread). NEVER hold a `std::sync::MutexGuard` across `.await` in async code.

---

## Quick `Send` / `Sync` cheat sheet for the smart pointers

| Type | `Send` | `Sync` |
|------|--------|--------|
| `Box<T>` | iff `T: Send` | iff `T: Sync` |
| `Rc<T>` | NO | NO |
| `rc::Weak<T>` | NO | NO |
| `Arc<T>` | iff `T: Send + Sync` | iff `T: Send + Sync` |
| `sync::Weak<T>` | iff `T: Send + Sync` | iff `T: Send + Sync` |
| `Cell<T>` | iff `T: Send` | NO |
| `RefCell<T>` | iff `T: Send` | NO |
| `OnceCell<T>` | iff `T: Send` | NO |
| `OnceLock<T>` | iff `T: Send` | iff `T: Send + Sync` |
| `LazyLock<T, F>` | iff `T, F: Send` | iff `T: Send + Sync, F: Send` |
| `Mutex<T>` | iff `T: Send` | iff `T: Send` |
| `RwLock<T>` | iff `T: Send` | iff `T: Send + Sync` |
| `MutexGuard<'_, T>` | NO | iff `T: Sync` |

Source: https://doc.rust-lang.org/std/sync/index.html and https://doc.rust-lang.org/std/cell/index.html.
