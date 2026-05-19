# Anti-patterns : rust-core-async-runtime

Each entry shows the broken code, **why it fails at the runtime-model level**, and the deterministic fix. Sources : [`std::future::Future`](https://doc.rust-lang.org/std/future/trait.Future.html), [tokio docs](https://docs.rs/tokio/latest/tokio/), [Async Book](https://rust-lang.github.io/async-book/) verified 2026-05-19.

---

## AP-001 : Blocking the executor with sync I/O or sleep

### Broken

```rust
#[tokio::main]
async fn main() {
    // BAD: blocks the worker thread for 5 seconds.
    std::thread::sleep(std::time::Duration::from_secs(5));
    let bytes = std::fs::read("/etc/hosts").unwrap();
    println!("{}", bytes.len());
}
```

### Why it fails

- The tokio executor runs async tasks **cooperatively** on a fixed number of worker threads. `std::thread::sleep` and `std::fs::read` are **blocking** syscalls : they monopolise the worker thread for the entire duration.
- While the worker is blocked, every other task scheduled on that worker is starved. Latency-sensitive tasks (timers, network reads) miss their wakeup window.
- On the default multi-thread runtime with `worker_threads = N`, blocking N workers simultaneously deadlocks the entire async program.

### Fix

```rust
#[tokio::main]
async fn main() {
    // GOOD: tokio's async sleep yields control back to the executor.
    tokio::time::sleep(std::time::Duration::from_secs(5)).await;

    // GOOD: read on the blocking-thread pool, not on async workers.
    let bytes = tokio::task::spawn_blocking(|| std::fs::read("/etc/hosts"))
        .await
        .unwrap()
        .unwrap();
    println!("{}", bytes.len());

    // OR: use tokio::fs which delegates to spawn_blocking internally.
    let bytes2 = tokio::fs::read("/etc/hosts").await.unwrap();
    println!("{}", bytes2.len());
}
```

ALWAYS use the async equivalents (`tokio::fs`, `tokio::net`, `tokio::time::sleep`). For unavoidable sync work, wrap it in `spawn_blocking`.

---

## AP-002 : Holding `std::sync::MutexGuard` across `.await`

### Broken

```rust
use std::sync::Mutex;
use std::sync::Arc;

async fn bad(state: Arc<Mutex<u32>>) {
    let mut guard = state.lock().unwrap();
    *guard += 1;
    tokio::time::sleep(std::time::Duration::from_millis(10)).await; // !!
    *guard += 1;
}

#[tokio::main]
async fn main() {
    let s = Arc::new(Mutex::new(0));
    let s2 = s.clone();
    // error: future cannot be sent between threads safely
    tokio::spawn(bad(s2));
    bad(s).await;
}
```

### Why it fails

- `std::sync::MutexGuard<'_, T>` is **`!Send`** by design : the OS contract for some mutex implementations (e.g. pthreads recursive mutex semantics) requires the unlocking thread to be the locking thread.
- The compiler computes the `Send`-ness of an `async fn`'s future **structurally**, considering every value alive across each `.await` point. Holding `MutexGuard` across the await makes the future `!Send`.
- `tokio::spawn` requires `F: Send + 'static`, so the compiler rejects `bad(...)` with the famous "future cannot be sent between threads safely" diagnostic.

### Fix A : scope the guard before await

```rust
use std::sync::{Arc, Mutex};

async fn good(state: Arc<Mutex<u32>>) {
    {
        let mut guard = state.lock().unwrap();
        *guard += 1;
    }   // guard dropped here
    tokio::time::sleep(std::time::Duration::from_millis(10)).await;
    {
        let mut guard = state.lock().unwrap();
        *guard += 1;
    }
}
```

### Fix B : use `tokio::sync::Mutex` if you must hold across await

```rust
use std::sync::Arc;
use tokio::sync::Mutex;

async fn good(state: Arc<Mutex<u32>>) {
    let mut guard = state.lock().await;
    *guard += 1;
    tokio::time::sleep(std::time::Duration::from_millis(10)).await;
    *guard += 1;
}
```

ALWAYS prefer Fix A : it is cheaper and avoids holding the lock during the await. Use `tokio::sync::Mutex` only when correctness genuinely requires the lock to span the await (e.g. consistency invariants across the whole critical section).

NEVER mix `std::sync::Mutex` with code that may hold the guard across `.await`.

---

## AP-003 : Calling `block_on` from inside a running runtime

### Broken

```rust
#[tokio::main]
async fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    let v = rt.block_on(async { 42 });   // panics
    println!("{v}");
}
```

### Why it fails

- The outer `#[tokio::main]` macro already constructs and enters a tokio runtime.
- `tokio::runtime::Runtime::block_on` parks the **current thread** until the future completes. The current thread is already a tokio worker. Tokio detects this and panics with `Cannot start a runtime from within a runtime. This happens because a function (like 'block_on') attempted to block the current thread while the thread is being used to drive asynchronous tasks.`
- Even where the panic does not fire (third-party crate boundary), nesting runtimes corrupts the waker contract : the inner runtime hands out wakers that the outer runtime cannot meaningfully invoke.

### Fix

```rust
#[tokio::main]
async fn main() {
    // GOOD: just .await; the surrounding runtime polls it.
    let v = async { 42 }.await;
    println!("{v}");

    // If you genuinely need a blocking shim that calls block_on
    // (e.g. a sync FFI callback into async code), run it on a
    // dedicated thread that has its own runtime:
    let v2 = tokio::task::spawn_blocking(|| {
        let rt = tokio::runtime::Runtime::new().unwrap();
        rt.block_on(async { 7 })
    })
    .await
    .unwrap();
    println!("{v2}");
}
```

ALWAYS resolve futures via `.await` when you are already inside an async context. NEVER reach for `block_on` to convert "I have a future and I am async" into a sync call; just await it.

---

## AP-004 : Assuming `async fn` runs on its own

### Broken

```rust
async fn work() {
    println!("doing work");
}

fn main() {
    work();        // !!! returns a Future and drops it; nothing runs
    println!("done");
}
```

### Why it fails

- `async fn work()` desugars to a function `fn work() -> impl Future<Output = ()>`. Calling it just **constructs the future**; it does not run the body.
- Without an executor polling the future, the body never executes. Compiler warns : `unused implementer of Future that must be used`.
- This is one of the most common confusions for users coming from JavaScript / Python, where `async` calls are implicitly scheduled.

### Fix

```rust
async fn work() {
    println!("doing work");
}

#[tokio::main]
async fn main() {
    work().await;          // drive the future to completion
    println!("done");
}
```

Or, if entering async from sync `main` :

```rust
async fn work() { println!("doing work"); }

fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(work());
    println!("done");
}
```

ALWAYS heed the `unused_must_use` warning on async return values. NEVER treat the call expression of an `async fn` as the work happening; the work happens at `.await` (or `block_on`).

---

## AP-005 : Confusing `tokio::spawn` with rayon / thread parallelism

### Broken

```rust
fn cpu_heavy(n: u64) -> u64 {
    // pure CPU work, no I/O, no .await
    let mut sum = 0u64;
    for i in 0..n {
        sum = sum.wrapping_add(i.wrapping_mul(i));
    }
    sum
}

#[tokio::main]
async fn main() {
    let handles: Vec<_> = (0..8)
        .map(|_| tokio::spawn(async { cpu_heavy(50_000_000) }))
        .collect();
    for h in handles { let _ = h.await; }
}
```

### Why it fails

- `tokio::spawn` schedules **async tasks** on cooperative async workers. There is no preemption between `.await` points : a task that never awaits monopolises a worker until it returns.
- The eight tasks each occupy one worker for the entire CPU loop. On a default runtime with `worker_threads` ~= core count, every worker is monopolised : no other async work makes progress, network timers expire, channels back up.
- The runtime gives no speedup over running these CPU loops on one thread; in fact it pessimises latency for any unrelated async tasks.

### Fix A : `spawn_blocking` for CPU work that must coexist with async

```rust
#[tokio::main]
async fn main() {
    let handles: Vec<_> = (0..8)
        .map(|_| tokio::task::spawn_blocking(|| cpu_heavy(50_000_000)))
        .collect();
    for h in handles { let _ = h.await; }
}
```

### Fix B : rayon (or `std::thread::spawn`) for pure CPU parallelism

```rust
fn main() {
    use rayon::prelude::*;
    let sums: Vec<u64> = (0..8u64).into_par_iter().map(|_| cpu_heavy(50_000_000)).collect();
    let total: u64 = sums.iter().sum();
    println!("{total}");
}
```

ALWAYS reach for `rayon` or `spawn_blocking` for CPU-bound parallelism. NEVER use `tokio::spawn` as a "thread pool" : tokio's workers are designed around `.await` yield points, not preemptive CPU sharing.

---

## AP-006 : Returning `Pending` without registering a waker

### Broken

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

struct Stuck;

impl Future for Stuck {
    type Output = ();
    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<Self::Output> {
        Poll::Pending          // no waker stored, no wake_by_ref called
    }
}
```

### Why it fails

- The `Future` contract requires : on returning `Pending`, the future MUST arrange for `cx.waker()` (or a clone) to be invoked when progress is possible.
- If no waker is registered, the executor never re-polls this task. The task sits in the "waiting" state forever.
- Awaiting `Stuck` hangs the calling task indefinitely. On a current-thread runtime that has only this one task, the runtime stalls; on a multi-thread runtime, the worker thread idles waiting for events that never arrive for this task.

### Fix

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

struct YieldOnce { done: bool }

impl Future for YieldOnce {
    type Output = ();
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        if self.done {
            Poll::Ready(())
        } else {
            self.done = true;
            cx.waker().wake_by_ref();    // ensure another poll happens
            Poll::Pending
        }
    }
}
```

For waiting on an external event, the **resource** (socket, timer, channel) stores a clone of the waker and invokes it from its reactor callback. Examples : `mio::Token`, tokio's I/O drivers, timer wheels.

ALWAYS register or store `cx.waker()` BEFORE returning `Pending`. NEVER return `Pending` "to be polled later" without arranging the wake.

---

## AP-007 : Mixing two runtimes in the same process

### Broken

```rust
#[tokio::main]
async fn main() {
    // Spawn a smol task from a tokio runtime.
    let handle = std::thread::spawn(|| {
        smol::block_on(async {
            // This future uses tokio types internally.
            let _socket = tokio::net::TcpStream::connect("127.0.0.1:80").await;
        });
    });
    handle.join().unwrap();
}
```

### Why it fails

- `tokio::net::TcpStream` registers its readiness callbacks with the **tokio reactor**. Polled from a smol executor, it has no reactor to register with and either panics ("there is no reactor running") or returns `Pending` indefinitely.
- More generally : the two runtimes do not share waker infrastructure, time drivers, or I/O drivers. Cross-runtime futures observe inconsistent waker behaviour and deadlock.

### Fix

ALWAYS pick **one** runtime per process. If you need tokio types, run everything on tokio :

```rust
#[tokio::main]
async fn main() {
    let _socket = tokio::net::TcpStream::connect("127.0.0.1:80").await.ok();
}
```

If you need to bridge a smol-only library into a tokio program, use `tokio::task::spawn_blocking` and `smol::block_on` on a **separate OS thread that has its own smol executor**, and pass results back via a channel. Do not poll one runtime's futures from the other.

NEVER use `async-std` for new code (AP-007a) : the crate is mostly-deprecated since 2022 and lacks updates against modern tokio/smol ecosystem. Migrate existing async-std code to tokio or smol.
