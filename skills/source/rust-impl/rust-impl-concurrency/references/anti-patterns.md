# rust-impl-concurrency : Anti-patterns

Real-world Rust concurrency mistakes. Each entry: pattern, why it fails, fix. Anti-patterns 1, 3 and 4 are flagged directly by `clippy` lints (`clippy::mutex_atomic`, `clippy::await_holding_lock`, `clippy::unwrap_used`). The remainder are detected only by review.

---

## 1. Arc<Mutex<usize>> for a counter

**Pattern**:

```rust
use std::sync::{Arc, Mutex};
let counter = Arc::new(Mutex::new(0usize));
// in worker thread:
*counter.lock().unwrap() += 1;
```

**Why it fails**: `Mutex` serialises every increment through OS-level locking. For a single primitive value, an atomic is lock-free, an order of magnitude faster on contention, and trivially correct. The clippy lint `clippy::mutex_atomic` (suspicious, warn) explicitly catches `Mutex<bool>`, `Mutex<usize>`, `Mutex<i32>`, etc.

**Fix**:

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
let counter = Arc::new(AtomicUsize::new(0));
counter.fetch_add(1, Ordering::Relaxed);
```

ALWAYS use the atomic type that matches the primitive. Only fall back to `Mutex` when the protected value is a *compound* type that has no atomic equivalent.

---

## 2. Lock-ordering deadlock

**Pattern**:

```rust
// Thread T1
let a = lock_a.lock().unwrap();
let b = lock_b.lock().unwrap();
// ... critical section
```

```rust
// Thread T2
let b = lock_b.lock().unwrap();
let a = lock_a.lock().unwrap();
// ... critical section
```

**Why it fails**: T1 holds `a` and waits for `b`; T2 holds `b` and waits for `a`. Both threads stall forever. No timeout, no diagnostic.

**Fix**: define a global lock order and ALWAYS acquire in that order. If the order depends on the values, sort by stable identity (pointer address or unique id):

```rust
fn transfer(from: &Mutex<Account>, to: &Mutex<Account>, amount: u64) {
    let (first, second) = if (from as *const _) < (to as *const _) { (from, to) } else { (to, from) };
    let mut a = first.lock().unwrap();
    let mut b = second.lock().unwrap();
    // ... operate on both
}
```

NEVER acquire two locks in data-dependent order without a total ordering. Prefer a single coarser-grained `Mutex` when the locks are always acquired together.

---

## 3. Ignoring `.lock()` Result via `.unwrap()` everywhere

**Pattern**:

```rust
let g = state.lock().unwrap();
```

**Why it fails by itself**: nothing, until a panic in a holding thread poisons the lock. Then every `.unwrap()` in the codebase panics, cascading the failure. The `.unwrap()` discards the `PoisonError`, losing the chance to recover the still-valid data.

**Fix**: pick a recovery strategy and document it.

```rust
// Recover-on-trust: accept partial mutation, continue.
let g = state.lock().unwrap_or_else(PoisonError::into_inner);

// Reset-on-distrust: throw away state, install default.
let mut g = state.lock().unwrap_or_else(PoisonError::into_inner);
*g = State::default();
state.clear_poison();

// Propagate: library code should not decide for callers.
let g = state.lock().map_err(|_| MyError::Poisoned)?;
```

ALWAYS handle `PoisonError` explicitly in library code. NEVER bury a poisoning event behind `.unwrap()` and hope it never fires.

---

## 4. Relaxed ordering used for synchronisation

**Pattern**:

```rust
// Producer
DATA.store(42, Ordering::Relaxed);
READY.store(true, Ordering::Relaxed);

// Consumer
while !READY.load(Ordering::Relaxed) {}
println!("{}", DATA.load(Ordering::Relaxed));  // may print 0
```

**Why it fails**: `Relaxed` only guarantees that each atomic operation is itself atomic (no torn read of the integer). It establishes NO happens-before edge between operations. The CPU or compiler is free to reorder `DATA.store` after `READY.store`, or to deliver `READY = true` to the consumer before `DATA = 42` is globally visible. The consumer can legally see `READY = true` and `DATA = 0`.

**Fix**: pair `Release` on the writer with `Acquire` on the reader for the flag that gates protected data:

```rust
// Producer
DATA.store(42, Ordering::Relaxed);      // protected data, no ordering needed in isolation
READY.store(true, Ordering::Release);    // <-- publishes everything written above

// Consumer
while !READY.load(Ordering::Acquire) {}  // <-- observes the publication
println!("{}", DATA.load(Ordering::Relaxed));  // now correctly sees 42
```

ALWAYS use Acquire on the reader, Release on the writer for any flag-gates-data pattern. Use `SeqCst` if you cannot prove the pairing.

---

## 5. Holding a Mutex guard across a long-running operation

**Pattern**:

```rust
let g = shared.lock().unwrap();
let result = expensive_io_call(&*g);    // network round-trip while holding lock
*g = result;                            // (this line never reached by other waiters)
```

**Why it fails**: every other thread that wants the lock is blocked for the full duration of the I/O call. Throughput collapses; in async contexts the runtime worker thread is also blocked, starving unrelated tasks.

**Fix**: clone or copy out the data you need, drop the guard, do the I/O, then re-acquire to write the result.

```rust
let snapshot = {
    let g = shared.lock().unwrap();
    g.clone()                            // pay one clone to release the lock fast
};
let result = expensive_io_call(&snapshot);
{
    let mut g = shared.lock().unwrap();
    *g = result;
}
```

ALWAYS treat the critical section as "as small as possible". NEVER call into unknown user code or do I/O while holding a `Mutex`/`RwLock` guard. In async code, NEVER hold a `std::sync::MutexGuard` across an `.await`; use `tokio::sync::Mutex` (the guard is async-safe and `Send`).

`clippy::await_holding_lock` (pedantic, warn-by-default off) catches the async variant.

---

## 6. Recursive locking on std::sync::Mutex

**Pattern**:

```rust
fn outer(m: &Mutex<State>) {
    let g = m.lock().unwrap();
    inner(m);                           // <-- inner locks the same Mutex again
}
fn inner(m: &Mutex<State>) {
    let g = m.lock().unwrap();          // <-- deadlock
}
```

**Why it fails**: `std::sync::Mutex` is NOT reentrant. The second `.lock()` from the same thread blocks waiting for itself, forever. The deadlock is silent; no panic, no diagnostic.

**Fix (preferred)**: restructure so the lock is acquired exactly once at the outermost level, and inner helpers take `&mut State` instead of `&Mutex<State>`.

```rust
fn outer(m: &Mutex<State>) {
    let mut g = m.lock().unwrap();
    inner(&mut g);                      // pass the guard's interior, not the mutex
}
fn inner(s: &mut State) { /* ... */ }
```

**Fix (if recursion is genuinely required)**: `parking_lot::ReentrantMutex` permits the same thread to lock multiple times. This is the only safe escape hatch. NEVER reach for `unsafe` to bypass the borrow checker on a non-reentrant `Mutex`; the data race is real and the compiler is right to reject it.

---

## 7. Arc<RefCell<T>> across threads

**Pattern**:

```rust
use std::cell::RefCell;
use std::sync::Arc;
let x = Arc::new(RefCell::new(0u32));
let y = Arc::clone(&x);
std::thread::spawn(move || { *y.borrow_mut() += 1; });   // compile error
```

**Why it fails (compile-time)**: `RefCell<T>` is `!Sync` because its runtime borrow counter is non-atomic. `Arc<U>` requires `U: Send + Sync` to itself be `Send`. The compiler rejects with `error[E0277]: \`RefCell<u32>\` cannot be shared between threads safely`. This is a correctness guarantee, not a nuisance.

**Fix**: replace `RefCell` with `Mutex` (or `RwLock` for read-heavy access):

```rust
use std::sync::{Arc, Mutex};
let x = Arc::new(Mutex::new(0u32));
let y = Arc::clone(&x);
std::thread::spawn(move || { *y.lock().unwrap() += 1; });
```

ALWAYS map the cell types one-to-one: `Cell` / `RefCell` for single-thread interior mutability, `Mutex` / `RwLock` / atomics for multi-thread. See [[rust-syntax-smart-pointers]] for the full mapping.

---

## 8. Rc<Mutex<T>> across threads

**Pattern**:

```rust
use std::rc::Rc;
use std::sync::Mutex;
let x = Rc::new(Mutex::new(0u32));
std::thread::spawn(move || { *x.lock().unwrap() += 1; });  // compile error
```

**Why it fails (compile-time)**: `Rc<T>` is `!Send` because its refcount is non-atomic. The clone in `move` would be a data race on the refcount. Wrapping a `Mutex` inside does not help; the outer pointer must be thread-safe.

**Fix**: replace `Rc` with `Arc`. Cost: one atomic increment per clone instead of a non-atomic one. Often negligible.

```rust
use std::sync::{Arc, Mutex};
let x = Arc::new(Mutex::new(0u32));
std::thread::spawn(move || { *x.lock().unwrap() += 1; });
```

ALWAYS use `Arc` for cross-thread sharing. Reserve `Rc` for single-thread refcounting, which is genuinely cheaper.

---

## 9. std::sync::MutexGuard held across an .await

**Pattern**:

```rust
async fn handler(state: &Mutex<u32>) {
    let mut g = state.lock().unwrap();
    *g += 1;
    do_io().await;                       // <-- guard alive across .await
    *g += 1;
}
```

**Why it fails**: on the multi-thread tokio runtime, the future may be polled on a different worker thread after the await. `std::sync::MutexGuard` is `!Send`, so the compiler rejects this with a `Send` bound on the spawned future. Even on single-thread runtimes, holding the guard across an await blocks every other task that wants the lock for the entire I/O duration, killing concurrency.

**Fix A (preferred)**: shrink the critical section so the guard does not cross the await.

```rust
async fn handler(state: &Mutex<u32>) {
    { let mut g = state.lock().unwrap(); *g += 1; }
    do_io().await;
    { let mut g = state.lock().unwrap(); *g += 1; }
}
```

**Fix B**: use `tokio::sync::Mutex`; its guard is `Send` and async-aware.

```rust
async fn handler(state: &tokio::sync::Mutex<u32>) {
    let mut g = state.lock().await;
    *g += 1;
    drop(g);
    do_io().await;
    let mut g = state.lock().await;
    *g += 1;
}
```

ALWAYS shrink the critical section first; reach for `tokio::sync::Mutex` only when the protected data must be accessed across an await. See [[rust-impl-async-tokio]] for the async-mutex tradeoffs.

---

## 10. compare_and_swap (deprecated since 1.50)

**Pattern**:

```rust
// Triggers a deprecation warning since 1.50:
let _ = my_atomic.compare_and_swap(0, 1, Ordering::SeqCst);
```

**Why it fails**: deprecated in 1.50. The API exposed only one `Ordering` and could not express the distinct success / failure orderings that LL/SC architectures (ARM, RISC-V) require for optimal codegen.

**Fix**: use `compare_exchange` (single attempt) or `compare_exchange_weak` (allowed to fail spuriously, used inside CAS loops).

```rust
// One-shot CAS.
let r = my_atomic.compare_exchange(0, 1, Ordering::AcqRel, Ordering::Acquire);

// CAS loop (always _weak in a retry loop).
let mut current = my_atomic.load(Ordering::Relaxed);
loop {
    match my_atomic.compare_exchange_weak(current, current + 1, Ordering::AcqRel, Ordering::Acquire) {
        Ok(_)        => break,
        Err(latest)  => current = latest,
    }
}
```

ALWAYS pick failure-ordering equal-or-weaker than success-ordering. ALWAYS use `_weak` in retry loops on weak-memory targets.

---

## 11. RwLock writer-starvation under sustained reader load

**Pattern**: a cache that is read from many threads at high QPS, with an occasional writer:

```rust
let cache: Arc<RwLock<HashMap<K, V>>> = Arc::new(RwLock::new(HashMap::new()));
// hot loop, hundreds of threads:
let v = cache.read().unwrap().get(&key).cloned();
// rare writer:
let mut w = cache.write().unwrap();
w.insert(k, v);     // may wait minutes if readers never let go
```

**Why it fails**: `std::sync::RwLock` makes no priority guarantee. On glibc Linux the implementation is reader-preference: a continuous stream of readers can starve a waiting writer indefinitely. The skill `std::sync::RwLock` docs state: "The priority policy of the lock is dependent on the underlying operating system's implementation, and this type does not guarantee that any particular policy will be used."

**Fix options**:

1. `parking_lot::RwLock` offers fair mode and explicit writer-preference APIs.
2. Switch to a sharded `Mutex` (e.g. `dashmap` crate) when the protected data is a map.
3. Use copy-on-write: writer builds a new map, atomically swaps an `Arc<HashMap>` (no lock during read).

ALWAYS measure writer latency under realistic reader load before deploying `std::sync::RwLock` to a hot path.

---

## 12. RefCell-style borrow_mut on parking_lot::Mutex

**Pattern**:

```rust
use parking_lot::Mutex;
let m = Mutex::new(0u32);
let g1 = m.lock();        // ok
let g2 = m.lock();        // <-- deadlocks: parking_lot::Mutex is also non-reentrant
```

**Why it fails**: `parking_lot::Mutex` is faster than `std::sync::Mutex` and has no poisoning, but it is still NOT reentrant. The second `.lock()` from the same thread blocks. Beginners sometimes assume that because `parking_lot` is "the better Mutex", reentrancy comes for free; it does not.

**Fix**: use `parking_lot::ReentrantMutex` when the same thread must lock more than once. Otherwise restructure to lock once. See anti-pattern 6.

---

## Cross-references

- `clippy::mutex_atomic` : flags `Mutex<bool>` / `Mutex<usize>` / `Mutex<i32>` (anti-pattern 1).
- `clippy::await_holding_lock` : flags a `std::sync::MutexGuard` held across an `.await` (anti-pattern 9).
- `clippy::mutex_integer` : alias of `clippy::mutex_atomic` in older versions.
- [[rust-syntax-smart-pointers]] : single-thread interior mutability (`Cell`, `RefCell`) versus multi-thread (`Mutex`, `RwLock`).
- [[rust-core-memory-model]] : Send/Sync auto-trait rules underlying anti-patterns 7 and 8.
- [[rust-impl-async-tokio]] : async-mutex (`tokio::sync::Mutex`) for anti-pattern 9.
- [[rust-impl-channels]] : channel-based design as an alternative to all of the above.
