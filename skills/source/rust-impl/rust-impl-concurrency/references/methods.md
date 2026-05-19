# rust-impl-concurrency : Methods

Exact API surface for the concurrency primitives covered by this skill. All signatures verified against the Rust 1.85 / edition-2024 standard library on 2026-05-19.

---

## std::sync::Mutex<T>

```rust
pub struct Mutex<T: ?Sized> { /* private fields */ }
```

Auto-trait impls:

```rust
impl<T: ?Sized + Send> Send for Mutex<T>
impl<T: ?Sized + Send> Sync for Mutex<T>
```

Key methods:

```rust
pub const fn new(t: T) -> Mutex<T>
pub fn lock(&self) -> LockResult<MutexGuard<'_, T>>
pub fn try_lock(&self) -> TryLockResult<MutexGuard<'_, T>>
pub fn into_inner(self) -> LockResult<T> where T: Sized
pub fn get_mut(&mut self) -> LockResult<&mut T>
pub fn is_poisoned(&self) -> bool
pub fn clear_poison(&self)
```

Where:

```rust
pub type LockResult<G>    = Result<G, PoisonError<G>>;
pub type TryLockResult<G> = Result<G, TryLockError<G>>;

pub enum TryLockError<G> {
    Poisoned(PoisonError<G>),
    WouldBlock,
}
```

`PoisonError<G>` methods:

```rust
pub fn new(guard: G) -> PoisonError<G>
pub fn into_inner(self) -> G          // recover the guard despite poisoning
pub fn get_ref(&self) -> &G
pub fn get_mut(&mut self) -> &mut G
```

`MutexGuard<'_, T>` is an RAII guard that derefs to `T`. It is `!Send` (cannot move guards between threads) but is `Sync` when `T: Sync`.

### Poisoning rule

A `Mutex<T>` becomes poisoned when a thread panics while holding its `MutexGuard`. After that, every `.lock()` returns `Err(PoisonError<...>)`. Poisoning is **advisory** : "Poisoning is not guaranteed in all panic scenarios (e.g., panics in Drop implementations or panic hooks during a second panic)."

---

## std::sync::RwLock<T>

```rust
pub struct RwLock<T: ?Sized> { /* private fields */ }
```

Auto-trait impls (stricter than Mutex):

```rust
impl<T: ?Sized + Send>         Send for RwLock<T>
impl<T: ?Sized + Send + Sync>  Sync for RwLock<T>   // multiple readers expose &T
```

Key methods:

```rust
pub const fn new(t: T) -> RwLock<T>
pub fn read(&self)  -> LockResult<RwLockReadGuard<'_, T>>
pub fn write(&self) -> LockResult<RwLockWriteGuard<'_, T>>
pub fn try_read(&self)  -> TryLockResult<RwLockReadGuard<'_, T>>
pub fn try_write(&self) -> TryLockResult<RwLockWriteGuard<'_, T>>
pub fn into_inner(self) -> LockResult<T> where T: Sized
pub fn get_mut(&mut self) -> LockResult<&mut T>
pub fn is_poisoned(&self) -> bool
pub fn clear_poison(&self)
```

### RwLock poisoning rule (different from Mutex)

> "An `RwLock` may only be poisoned if a panic occurs while it is locked exclusively (write mode). If a panic occurs in any reader, the lock will NOT be poisoned."

Implication: reader panics are silently absorbed; only writer panics propagate as a poisoned flag.

### Priority policy

> "The priority policy of the lock is dependent on the underlying operating system's implementation, and this type does not guarantee that any particular policy will be used."

On glibc this means writer starvation is possible under sustained reader load. ALWAYS measure if writer latency matters.

---

## std::sync::atomic

Atomic primitive types:

| Type | Wraps | Stable since |
|------|-------|--------------|
| `AtomicBool` | `bool` | 1.0 |
| `AtomicI8` | `i8` | 1.34 |
| `AtomicI16` | `i16` | 1.34 |
| `AtomicI32` | `i32` | 1.34 |
| `AtomicI64` | `i64` | 1.34 |
| `AtomicIsize` | `isize` | 1.0 |
| `AtomicU8` | `u8` | 1.34 |
| `AtomicU16` | `u16` | 1.34 |
| `AtomicU32` | `u32` | 1.34 |
| `AtomicU64` | `u64` | 1.34 |
| `AtomicUsize` | `usize` | 1.0 |
| `AtomicPtr<T>` | `*mut T` | 1.0 |

All integer atomics share this method shape (showing `AtomicUsize` as canonical):

```rust
pub const fn new(v: usize) -> Self
pub fn load(&self, order: Ordering) -> usize
pub fn store(&self, val: usize, order: Ordering)
pub fn swap(&self, val: usize, order: Ordering) -> usize

pub fn compare_exchange(
    &self,
    current: usize,
    new:     usize,
    success: Ordering,
    failure: Ordering,
) -> Result<usize, usize>

pub fn compare_exchange_weak(
    &self,
    current: usize,
    new:     usize,
    success: Ordering,
    failure: Ordering,
) -> Result<usize, usize>

pub fn fetch_add(&self, val: usize, order: Ordering) -> usize
pub fn fetch_sub(&self, val: usize, order: Ordering) -> usize
pub fn fetch_and(&self, val: usize, order: Ordering) -> usize
pub fn fetch_or (&self, val: usize, order: Ordering) -> usize
pub fn fetch_xor(&self, val: usize, order: Ordering) -> usize
pub fn fetch_min(&self, val: usize, order: Ordering) -> usize  // 1.45+
pub fn fetch_max(&self, val: usize, order: Ordering) -> usize  // 1.45+

pub fn fetch_update<F>(
    &self,
    set_order:   Ordering,
    fetch_order: Ordering,
    f: F,
) -> Result<usize, usize>
where F: FnMut(usize) -> Option<usize>

pub fn get_mut(&mut self) -> &mut usize
pub fn into_inner(self) -> usize
pub fn as_ptr(&self) -> *mut usize     // 1.70+
```

`AtomicBool` differs by also offering: `fetch_and`, `fetch_or`, `fetch_xor`, `fetch_nand`.

`AtomicPtr<T>` differs by also offering pointer arithmetic helpers stabilised in the 1.7x range : `fetch_ptr_add`, `fetch_ptr_sub`, `fetch_byte_add`, `fetch_byte_sub` (target-dependent, check the docs page for your channel).

### Deprecation

`compare_and_swap` was deprecated in 1.50 and removed-in-spirit. ALWAYS use `compare_exchange` (one-shot CAS) or `compare_exchange_weak` (in loops). The `_weak` variant is allowed to fail spuriously and generates better code on weak-memory architectures using LL/SC (ARM, RISC-V, PowerPC).

### Ordering enum

```rust
pub enum Ordering {
    Relaxed,
    Acquire,
    Release,
    AcqRel,
    SeqCst,
}
```

Compatibility for `compare_exchange` orderings:

| `success` | Allowed `failure` orderings |
|-----------|-----------------------------|
| `Relaxed` | `Relaxed` |
| `Acquire` | `Relaxed`, `Acquire` |
| `Release` | `Relaxed` |
| `AcqRel`  | `Relaxed`, `Acquire` |
| `SeqCst`  | `Relaxed`, `Acquire`, `SeqCst` |

ALWAYS pick the failure ordering equal-or-weaker than the success ordering. The compiler enforces this at runtime via `debug_assert` in older releases; modern releases reject invalid combinations at compile time when the orderings are constants.

---

## std::thread::scope (stable 1.63+)

```rust
pub fn scope<'env, F, T>(f: F) -> T
where
    F: for<'scope> FnOnce(&'scope Scope<'scope, 'env>) -> T,
```

`Scope<'scope, 'env>` methods:

```rust
pub fn spawn<F, T>(&'scope self, f: F) -> ScopedJoinHandle<'scope, T>
where
    F: FnOnce() -> T + Send + 'scope,
    T: Send + 'scope,
```

`ScopedJoinHandle<'scope, T>` methods:

```rust
pub fn join(self) -> Result<T, Box<dyn Any + Send + 'static>>
pub fn is_finished(&self) -> bool
pub fn thread(&self) -> &Thread
```

Key contract:

> "All threads spawned within the scope that haven't been manually joined will be automatically joined before this function returns."
>
> "Unlike non-scoped threads, scoped threads can borrow non-`'static` data, as the scope guarantees all threads will be joined at the end of the scope."

---

## thread_local!

```rust
thread_local! {
    static NAME: TYPE = INIT_EXPR;
    static OTHER: RefCell<Vec<u8>> = const { RefCell::new(Vec::new()) };  // const-init since 1.59
}
```

`LocalKey<T>` methods:

```rust
pub fn with<F, R>(&'static self, f: F) -> R where F: FnOnce(&T) -> R
pub fn with_borrow<F, R>(&'static self, f: F) -> R where ... // RefCell shortcut, 1.73+
pub fn with_borrow_mut<F, R>(&'static self, f: F) -> R       // RefCell shortcut, 1.73+
pub fn try_with<F, R>(&'static self, f: F) -> Result<R, AccessError>
```

`AccessError` occurs when accessing a thread-local during destruction of another thread-local on the same thread.

---

## std::sync::Condvar

```rust
pub fn new() -> Condvar
pub fn wait<'a, T>(&self, guard: MutexGuard<'a, T>) -> LockResult<MutexGuard<'a, T>>
pub fn wait_while<'a, T, F>(
    &self, guard: MutexGuard<'a, T>, mut condition: F,
) -> LockResult<MutexGuard<'a, T>>
where F: FnMut(&mut T) -> bool
pub fn wait_timeout<'a, T>(
    &self, guard: MutexGuard<'a, T>, dur: Duration,
) -> LockResult<(MutexGuard<'a, T>, WaitTimeoutResult)>
pub fn notify_one(&self)
pub fn notify_all(&self)
```

ALWAYS use `wait_while` over a manual `while !cond { wait }` loop. Spurious wakeups exist; the closure-form handles them correctly.

---

## std::sync::Barrier, std::sync::OnceLock, std::sync::LazyLock

`Barrier::new(n).wait()` synchronises N threads at a checkpoint.

`OnceLock<T>` (stable 1.70+):

```rust
pub const fn new() -> OnceLock<T>
pub fn get(&self) -> Option<&T>
pub fn set(&self, value: T) -> Result<(), T>
pub fn get_or_init<F>(&self, f: F) -> &T where F: FnOnce() -> T
pub fn get_or_try_init<F, E>(&self, f: F) -> Result<&T, E>
    where F: FnOnce() -> Result<T, E>
```

`LazyLock<T, F = fn() -> T>` (stable 1.80+):

```rust
pub const fn new(f: F) -> LazyLock<T, F>
// Deref impl: &*lazy returns &T after initialising on first access.
```

ALWAYS prefer `OnceLock` / `LazyLock` over the older `lazy_static!` / `once_cell` crate for new code on 1.80+.

---

## parking_lot (third-party, drop-in)

```rust
// parking_lot 0.12+
pub struct Mutex<T: ?Sized> { /* ... */ }

impl<T> Mutex<T> {
    pub const fn new(val: T) -> Self
    pub fn lock(&self) -> MutexGuard<'_, T>           // no Result, no poisoning
    pub fn try_lock(&self) -> Option<MutexGuard<'_, T>>
    pub fn into_inner(self) -> T
}
```

Differences from `std::sync::Mutex` :

- `.lock()` returns the guard directly (no `Result`).
- `const fn new` works in `static` items (no `OnceLock` wrapper needed).
- `Mutex<()>` is one word.
- `parking_lot::RwLock` offers `upgradable_read`, `try_upgrade`, fair-mode.
- `parking_lot::Condvar` has the same notify/wait API but without poisoning.

Note : `parking_lot::ReentrantMutex` exists. It is the only safe way to take the same lock twice from one thread; `std::sync::Mutex` deadlocks instead.

---

## Verified 2026-05-19

- https://doc.rust-lang.org/std/sync/struct.Mutex.html
- https://doc.rust-lang.org/std/sync/struct.RwLock.html
- https://doc.rust-lang.org/std/sync/atomic/index.html
- https://doc.rust-lang.org/std/thread/fn.scope.html
- https://doc.rust-lang.org/std/sync/index.html
