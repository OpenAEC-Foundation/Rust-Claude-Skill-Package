# Tokio anti-patterns

Field-tested mistakes with the failure mode and the fix. Cross-checked against `https://docs.rs/tokio/latest/tokio/` and the Tokio Tutorial on 2026-05-19.

---

## AP-1 : `std::thread::sleep` inside an `async fn`

```rust
async fn bad() {
    std::thread::sleep(std::time::Duration::from_secs(1));   // BLOCKS the worker
}
```

**Why it fails** : the current async worker thread parks for the full duration. Every other task scheduled on that worker is starved. On `current_thread` the entire runtime freezes.

**Fix** : `tokio::time::sleep(...).await`. For non-tokio time sources, wrap them in `spawn_blocking`.

---

## AP-2 : Holding `std::sync::Mutex` across `.await`

```rust
async fn bad(m: &std::sync::Mutex<State>) {
    let mut guard = m.lock().unwrap();
    network_call(&mut guard).await;                          // guard held across .await
}
```

**Why it fails** : the worker yields while holding an OS mutex. If the runtime resumes the task on a different worker (multi_thread) the guard's thread-affinity is broken; with `parking_lot::Mutex` you avoid the affinity issue but still serialize every other task that needs the lock. Compiler will also complain that `MutexGuard` is `!Send`, so the future is `!Send` and `tokio::spawn` rejects it.

**Fix** : use `tokio::sync::Mutex`, whose `MutexGuard` is `Send`. If you only need short critical sections, drop the std mutex guard BEFORE the `.await`:

```rust
let value = {
    let guard = m.lock().unwrap();
    guard.snapshot()                                          // copy out, then drop
};
network_call(value).await;
```

---

## AP-3 : `tokio::spawn` for CPU-bound work

```rust
tokio::spawn(async move {
    let hash = sha256_of_huge_blob(&data);                    // pure CPU, no .await
    sink.send(hash).await;
});
```

**Why it fails** : the future never yields until the CPU work finishes; the worker is monopolized; other tasks on that worker are blocked. Throughput drops to 1 / (worker count) for the CPU phase.

**Fix** : `spawn_blocking` for the CPU phase, then `.await` the handle:

```rust
let hash = tokio::task::spawn_blocking(move || sha256_of_huge_blob(&data)).await?;
sink.send(hash).await?;
```

Or use `rayon::spawn_fifo` and a `oneshot` to bridge back. For very small CPU bursts (<100 microseconds) inline is fine.

---

## AP-4 : `select!` without `biased;` when priority matters

```rust
tokio::select! {
    msg = rx.recv() => handle(msg),
    _ = shutdown.cancelled() => return,
}
```

**Why it fails** : default polling is randomized. Under load the `rx.recv()` branch may keep winning and the shutdown signal is starved indefinitely. Symptom: SIGTERM ignored.

**Fix** : add `biased;` and put the high-priority branch first:

```rust
tokio::select! {
    biased;
    _ = shutdown.cancelled() => return,
    msg = rx.recv() => handle(msg),
}
```

---

## AP-5 : Wrapping a non-cancellation-safe future in `timeout`

```rust
let mut tx = conn.begin().await?;                            // SQL transaction
tokio::time::timeout(Duration::from_secs(1), async {
    tx.execute("INSERT ...").await?;
    tx.execute("UPDATE ...").await?;
    tx.commit().await
}).await?;
```

**Why it fails** : on timeout the inner future is dropped between the two `execute` calls. The transaction is left open until the driver detects it. Database locks may persist, the connection may be poisoned.

**Fix** : either run the entire critical block under a server-side timeout statement (e.g. `SET LOCAL statement_timeout`), or spawn the work on its own task and use a `CancellationToken` to ask for cooperative cancellation. Or accept the timeout but explicitly `tx.rollback().await` in the cancellation handler via `select!` with cleanup.

---

## AP-6 : Forgetting that dropping a `JoinHandle` does not abort

```rust
async fn fire_and_forget(work: impl Future<Output = ()> + Send + 'static) {
    tokio::spawn(work);                                       // handle dropped immediately
}
```

**Why it fails** : the dropped `JoinHandle` does **not** cancel the task. The spawned future keeps running, possibly past the lifetime of the calling component, possibly past program shutdown attempts that rely on join. Logs surface stale tasks. Test suites leak workers between cases.

**Fix** : keep the handle, or call `.abort_handle()` and store that; or use a `JoinSet` to own the task and abort it on drop:

```rust
struct Worker {
    set: tokio::task::JoinSet<()>,
}
impl Worker {
    fn spawn(&mut self, fut: impl Future<Output = ()> + Send + 'static) {
        self.set.spawn(fut);
    }
}
// JoinSet dropped -> every task aborted.
```

---

## AP-7 : Starting a nested tokio runtime

```rust
fn sync_helper() -> u32 {
    let rt = tokio::runtime::Runtime::new().unwrap();        // PANICS if already inside tokio
    rt.block_on(async { compute().await })
}

#[tokio::main]
async fn main() {
    sync_helper();
}
```

**Why it fails** : `Runtime::new()` called from inside a tokio context panics with `Cannot start a runtime from within a runtime. This happens because a function (like block_on) attempted to block the current thread while the thread is being used to drive asynchronous tasks.`

**Fix** : take `Handle::current()` and schedule on it. For sync-over-async with the existing runtime use `tokio::task::block_in_place(|| Handle::current().block_on(fut))` on multi_thread. The clean solution is to make the helper `async` and `.await` it directly.

---

## AP-8 : Ignoring `JoinError::is_panic`

```rust
let result = handle.await.unwrap();                          // discards panic vs cancel
```

**Why it fails** : `JoinError` collapses three distinct failure modes (panic, abort, cancellation) into one. Unwrapping loses the panic payload, swallows the panic message in logs, and prevents downstream code from re-raising on a real bug. Tests pass on cancelled tasks that should have failed.

**Fix** :

```rust
match handle.await {
    Ok(value) => value,
    Err(e) if e.is_panic() => std::panic::resume_unwind(e.into_panic()),
    Err(e) => return Err(format!("task aborted: id={:?}", e.id())),
}
```

`resume_unwind` preserves the original panic message and backtrace.

---

## AP-9 : Using `thread_local!` for per-request data

```rust
thread_local! {
    static REQ_ID: RefCell<String> = RefCell::new(String::new());
}

async fn handler(id: String) {
    REQ_ID.with(|r| *r.borrow_mut() = id);                   // bleeds between tasks
    other().await;
}
```

**Why it fails** : tokio multiplexes many tasks onto one worker thread. The thread-local survives `.await` and is overwritten by whichever task runs next. Request IDs in logs become non-deterministic.

**Fix** : use `tokio::task_local!`. The value is scoped to the future, not the thread:

```rust
tokio::task_local! { static REQ_ID: String; }
REQ_ID.scope(id, handler_body()).await;
```

---

## AP-10 : `futures::executor::block_on` inside tokio

```rust
async fn bad() {
    let value = futures::executor::block_on(other_fut());    // foreign executor
}
```

**Why it fails** : `futures::executor::block_on` parks the current thread on a different executor's wake mechanism. Wakers issued by tokio do not signal it, so deadlocks are common. Even when it works, the parked thread is a tokio worker and the runtime loses a worker for the duration.

**Fix** : if `other_fut` is a real tokio future, just `.await` it. If it is from a foreign runtime, schedule it on its own runtime instance using `Handle::current()` of that runtime, then bridge with a `oneshot` channel.

---

## AP-11 : `select!` over non-cancellation-safe streams

```rust
tokio::select! {
    item = my_stream.next() => handle(item),                 // my_stream may be unsafe
    _ = shutdown.cancelled() => return,
}
```

**Why it fails** : many stream implementations are not cancellation-safe. When `shutdown` wins, the in-progress `next()` future is dropped. Partial reads can leave the stream in an unrecoverable state (missing framing, corrupted protocol state).

**Fix** : prefer `tokio_stream::StreamExt::next` on `tokio::sync::mpsc::Receiver` (cancellation-safe) or wrap the stream in a `tokio::sync::mpsc::channel` forwarded by a dedicated task. Verify cancellation safety in the docstring before placing any future inside `select!`.

---

## AP-12 : `spawn_blocking` for IO that has an async equivalent

```rust
tokio::task::spawn_blocking(|| std::fs::read_to_string("/etc/hosts")).await?;
```

**Why it fails** : the blocking thread pool is finite (default 512). Filling it with IO that tokio could perform asynchronously caps your concurrency at pool size. Under load, async IO tasks queue waiting for a blocking thread.

**Fix** : `tokio::fs::read_to_string("/etc/hosts").await?`. Reserve `spawn_blocking` for sync APIs that have no async counterpart (e.g. `rusqlite`, legacy FFI).
