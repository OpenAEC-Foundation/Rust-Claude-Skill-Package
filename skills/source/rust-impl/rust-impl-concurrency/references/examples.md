# rust-impl-concurrency : Examples

Worked end-to-end examples. All compile against Rust 1.85, edition 2024. `Cargo.toml` minimal additions: `parking_lot = "0.12"` (only the parking_lot examples need it). No `unsafe` is used.

---

## 1. Atomic counter shared across N threads

The classic case where `Mutex<usize>` would be wrong. `AtomicUsize::fetch_add` is lock-free and faster.

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::thread;

fn main() {
    let counter = Arc::new(AtomicUsize::new(0));
    let mut handles = Vec::new();

    for _ in 0..8 {
        let c = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1_000_000 {
                c.fetch_add(1, Ordering::Relaxed);
            }
        }));
    }
    for h in handles { h.join().unwrap(); }

    // We only need atomicity, no happens-before with anything else, so Relaxed is fine.
    println!("final = {}", counter.load(Ordering::Relaxed));
}
```

Why `Relaxed` here: no thread reads the counter to gate access to other data. If a thread *did* read it and then accessed protected state, we would need `Acquire` on the reader and `Release` on the writer.

---

## 2. Cache with Arc<RwLock<HashMap>>

Read-heavy lookup table. Many readers in parallel, occasional writer.

```rust
use std::collections::HashMap;
use std::sync::{Arc, RwLock};
use std::thread;

fn main() {
    let cache: Arc<RwLock<HashMap<String, u64>>> = Arc::new(RwLock::new(HashMap::new()));

    // Writer
    {
        let c = Arc::clone(&cache);
        thread::spawn(move || {
            let mut w = c.write().expect("rwlock write-poisoned");
            w.insert("alpha".into(), 1);
            w.insert("beta".into(),  2);
        }).join().unwrap();
    }

    // Many concurrent readers
    let mut readers = Vec::new();
    for i in 0..8 {
        let c = Arc::clone(&cache);
        readers.push(thread::spawn(move || {
            let r = c.read().expect("rwlock write-poisoned");
            let alpha = r.get("alpha").copied();
            let beta  = r.get("beta").copied();
            println!("reader {i}: alpha={alpha:?} beta={beta:?}");
        }));
    }
    for h in readers { h.join().unwrap(); }
}
```

Key rule: readers do NOT poison the lock. Only a writer panic poisons it. Reader code can `.expect("rwlock write-poisoned")` to make the intent explicit.

---

## 3. Mutex poisoning: recovery strategies

Three strategies: recover, reset, propagate.

```rust
use std::sync::{Arc, Mutex, PoisonError};
use std::thread;

#[derive(Debug, Default)]
struct State { count: u32, valid: bool }

fn main() {
    let state = Arc::new(Mutex::new(State { count: 5, valid: true }));

    // Poison the lock.
    let s = Arc::clone(&state);
    let _ = thread::spawn(move || {
        let mut g = s.lock().unwrap();
        g.count = 99;
        g.valid = false;            // partial mutation
        panic!("intentional");
    }).join();

    // STRATEGY A : recover, accept partial state.
    let g = state.lock().unwrap_or_else(PoisonError::into_inner);
    println!("A recovered: {g:?}");
    drop(g);

    // STRATEGY B : reset to a known good default.
    {
        let mut g = state.lock().unwrap_or_else(PoisonError::into_inner);
        *g = State::default();
        state.clear_poison();
        println!("B reset: {g:?}");
    }

    // STRATEGY C : propagate as an error (in a function returning Result).
    fn read_state(m: &Mutex<State>) -> Result<u32, &'static str> {
        let g = m.lock().map_err(|_| "state was poisoned by a panicking thread")?;
        Ok(g.count)
    }
    println!("C propagated: {:?}", read_state(&state));
}
```

ALWAYS pick the strategy that matches your invariant model. Strategy A is appropriate when the mutated fields are self-consistent. Strategy B is correct when the panic could have left the state half-written. Strategy C is correct in library code that should not make recovery decisions for its callers.

---

## 4. CAS loop with compare_exchange_weak

Update a running maximum atomically. `compare_exchange_weak` generates better code than `compare_exchange` inside a loop on ARM/RISC-V.

```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;
use std::thread;

fn update_max(slot: &AtomicU64, candidate: u64) {
    let mut current = slot.load(Ordering::Relaxed);
    while candidate > current {
        match slot.compare_exchange_weak(
            current,
            candidate,
            Ordering::AcqRel,   // success: publish AND observe
            Ordering::Acquire,  // failure: still observe latest
        ) {
            Ok(_)        => return,
            Err(latest)  => current = latest,   // retry with the value we just observed
        }
    }
}

fn main() {
    let max = Arc::new(AtomicU64::new(0));
    let mut handles = Vec::new();
    for i in 0..16 {
        let m = Arc::clone(&max);
        handles.push(thread::spawn(move || update_max(&m, i * 7 % 50)));
    }
    for h in handles { h.join().unwrap(); }
    println!("max = {}", max.load(Ordering::Acquire));
}
```

---

## 5. Scoped threads borrowing local data (1.63+)

The pattern that replaces `Arc::clone(&shared)` when threads only need a local borrow.

```rust
use std::thread;

fn main() {
    let mut numbers = vec![10, 20, 30, 40, 50];
    let mut total   = 0i64;

    thread::scope(|s| {
        // Immutable borrow shared across two threads.
        s.spawn(|| {
            let sum: i64 = numbers.iter().map(|&n| n as i64).sum();
            println!("worker 1 sum = {sum}");
        });
        s.spawn(|| {
            let max = numbers.iter().max().copied().unwrap();
            println!("worker 2 max = {max}");
        });

        // Exclusive borrow held by the main thread until scope joins.
        for n in &numbers { total += *n as i64; }
    });

    // After scope returns, `numbers` is again exclusive to the main thread.
    numbers.push(60);
    println!("after-scope numbers = {numbers:?}, total = {total}");
}
```

The compiler proves that no `ScopedJoinHandle` can leak. If you forget to call `.join()`, `thread::scope` does it for you at the end.

---

## 6. Condvar: wait for a condition

Producer fills a queue, consumers wait for items.

```rust
use std::collections::VecDeque;
use std::sync::{Arc, Condvar, Mutex};
use std::thread;

struct Queue<T> {
    items: Mutex<VecDeque<T>>,
    cv:    Condvar,
}

impl<T> Queue<T> {
    fn new() -> Self { Self { items: Mutex::new(VecDeque::new()), cv: Condvar::new() } }
    fn push(&self, x: T) {
        self.items.lock().unwrap().push_back(x);
        self.cv.notify_one();
    }
    fn pop(&self) -> T {
        let mut g = self.items.lock().unwrap();
        // wait_while handles spurious wakeups correctly.
        g = self.cv.wait_while(g, |q| q.is_empty()).unwrap();
        g.pop_front().unwrap()
    }
}

fn main() {
    let q = Arc::new(Queue::<u32>::new());

    let producer = {
        let q = Arc::clone(&q);
        thread::spawn(move || {
            for i in 0..5 {
                thread::sleep(std::time::Duration::from_millis(20));
                q.push(i);
            }
        })
    };
    let consumer = {
        let q = Arc::clone(&q);
        thread::spawn(move || {
            for _ in 0..5 {
                println!("got {}", q.pop());
            }
        })
    };

    producer.join().unwrap();
    consumer.join().unwrap();
}
```

ALWAYS use `wait_while` instead of a manual `while !cond { wait }` loop. The closure form is spurious-wakeup-safe.

---

## 7. Lock-free flag with AtomicBool (Acquire/Release pairing)

Producer fills a buffer, then sets a flag. Consumer reads the flag, then the buffer.

```rust
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;
use std::thread;
use std::cell::UnsafeCell;

// SAFETY wrapper: the buffer is written exactly once by the producer before the flag
// flips, and read by the consumer only after observing the flag. The Release store
// on the flag synchronises-with the Acquire load on the flag, making the buffer
// write visible.
struct Slot { value: UnsafeCell<u64>, ready: AtomicBool }
unsafe impl Sync for Slot {}

fn main() {
    let slot = Arc::new(Slot { value: UnsafeCell::new(0), ready: AtomicBool::new(false) });

    let producer = {
        let s = Arc::clone(&slot);
        thread::spawn(move || {
            // SAFETY: producer is the only writer, before the Release store.
            unsafe { *s.value.get() = 42; }
            s.ready.store(true, Ordering::Release);
        })
    };

    let consumer = {
        let s = Arc::clone(&slot);
        thread::spawn(move || {
            while !s.ready.load(Ordering::Acquire) {
                std::hint::spin_loop();
            }
            // SAFETY: we observed `ready == true` with Acquire, so the producer's
            // Release-store happens-before this read.
            let v = unsafe { *s.value.get() };
            println!("consumer saw {v}");
        })
    };

    producer.join().unwrap();
    consumer.join().unwrap();
}
```

Why Acquire/Release: a `Relaxed` flag would not establish happens-before, so the consumer could legally observe `ready = true` while still seeing `value = 0`. Acquire on the load + Release on the store form the synchronisation edge.

ALWAYS prefer a channel (`std::sync::mpsc` or `crossbeam-channel`) over hand-rolled `UnsafeCell + AtomicBool`. This example exists to make the memory-ordering rule concrete; production code rarely needs it.

---

## 8. parking_lot: const-init Mutex in a static

```rust
use parking_lot::Mutex;

static REGISTRY: Mutex<Vec<&'static str>> = Mutex::new(Vec::new());

fn register(name: &'static str) {
    REGISTRY.lock().push(name);   // no Result, no .unwrap()
}

fn main() {
    register("alpha");
    register("beta");
    println!("registry = {:?}", REGISTRY.lock());
}
```

With `std::sync::Mutex` this same pattern requires `OnceLock<Mutex<...>>` or `LazyLock<Mutex<...>>` because `Mutex::new` is `const fn` but `Vec::new()` was only `const fn` from 1.39 onward, and the `static` initialiser must be evaluable. `parking_lot::Mutex::new` accepts any expression that fits a `const fn`. Both work on 1.85, but `parking_lot` keeps the syntax flat.

---

## 9. Per-thread RNG with thread_local!

```rust
use std::cell::RefCell;

thread_local! {
    static COUNTER: RefCell<u64> = const { RefCell::new(0) };  // const-init since 1.59
}

fn next_local_id() -> u64 {
    COUNTER.with_borrow_mut(|c| { *c += 1; *c })  // 1.73+ ergonomic shortcut
}

fn main() {
    for _ in 0..3 { println!("main: {}", next_local_id()); }

    std::thread::spawn(|| {
        for _ in 0..3 { println!("other: {}", next_local_id()); }
    }).join().unwrap();
}
```

Output starts at 1 in each thread. Thread-local state is genuinely per-thread; no cross-thread coordination happens.

---

## 10. Send + Sync diagnosis: rejected patterns

These all fail to compile. The errors document the underlying type-system rule.

```rust
// REJECTED: Rc is !Send, so it cannot cross thread boundaries.
//   error[E0277]: `Rc<i32>` cannot be sent between threads safely
// use std::rc::Rc;
// use std::thread;
// let x = Rc::new(1);
// thread::spawn(move || println!("{x}"));

// REJECTED: RefCell is !Sync, Arc requires Send + Sync.
//   error[E0277]: `RefCell<i32>` cannot be shared between threads safely
// use std::cell::RefCell;
// use std::sync::Arc;
// let x = Arc::new(RefCell::new(1));
// std::thread::spawn(move || { *x.borrow_mut() += 1; });

// REJECTED: MutexGuard is !Send, cannot be carried across .await on multi-thread tokio.
//   help: use tokio::sync::Mutex instead
// async fn bad(m: &std::sync::Mutex<u32>) {
//     let g = m.lock().unwrap();
//     some_async_call().await;   // <- borrow of !Send guard across .await
//     drop(g);
// }
```

The fix patterns:

- `Rc<T>` between threads -> `Arc<T>`.
- `Arc<RefCell<T>>` between threads -> `Arc<Mutex<T>>` (or `Arc<RwLock<T>>`).
- `std::sync::Mutex` across `.await` -> `tokio::sync::Mutex`, OR drop the guard before awaiting.

See [[rust-core-memory-model]] for the full Send/Sync auto-trait rules and [[rust-impl-async-tokio]] for async-mutex specifics.
