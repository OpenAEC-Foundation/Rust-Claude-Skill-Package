# Channel Anti-Patterns

Each anti-pattern: a one-line summary, the broken code, the WHY, and the FIX. All references trace to `SKILL.md` and to the official docs cited in `SOURCES.md`.

---

## AP-1: `std::sync::mpsc::Receiver::recv()` inside an async function

**Broken:**

```rust
use std::sync::mpsc;

async fn consume(rx: mpsc::Receiver<u32>) {
    while let Ok(v) = rx.recv() {     // <- blocks the OS thread
        process(v).await;
    }
}
```

**WHY:** `std::sync::mpsc::Receiver::recv` is a **synchronous** call that parks the OS thread. Inside a Tokio task it parks the worker thread, which stalls every other task scheduled on it. The async runtime appears "hung". This is the single most common Tokio bug.

**FIX (preferred):** Use `tokio::sync::mpsc` end-to-end.

```rust
use tokio::sync::mpsc;

async fn consume(mut rx: mpsc::Receiver<u32>) {
    while let Some(v) = rx.recv().await {
        process(v).await;
    }
}
```

**FIX (if the sender side is in a non-async thread):** Move the blocking `recv` into a dedicated thread, or bridge with `tokio::task::spawn_blocking`.

```rust
let v = tokio::task::spawn_blocking(move || rx.recv()).await??;
```

---

## AP-2: `unbounded_channel()` to "fix" a slowdown

**Broken:**

```rust
let (tx, mut rx) = tokio::sync::mpsc::unbounded_channel::<Vec<u8>>();
// Bounded send().await was "too slow", so we removed it.
```

**WHY:** A slow `send().await` is backpressure doing its job: the consumer cannot keep up. Switching to unbounded removes the symptom but trades a CPU/latency problem for unbounded memory growth and an eventual OOM. The producer keeps queuing forever.

**FIX:** Keep the bounded channel. Either accelerate the consumer (more tasks, batching, less per-message work) or apply a drop policy with `try_send`.

```rust
let (tx, mut rx) = tokio::sync::mpsc::channel::<Vec<u8>>(64);
// If "drop on full" is acceptable:
if let Err(tokio::sync::mpsc::error::TrySendError::Full(_)) = tx.try_send(payload) {
    metrics::dropped().inc();
}
```

---

## AP-3: `mpsc::channel(1)` as a substitute for `oneshot`

**Broken:**

```rust
let (resp_tx, mut resp_rx) = tokio::sync::mpsc::channel::<u32>(1);
worker_tx.send(Request { reply: resp_tx }).await?;
let val = resp_rx.recv().await.unwrap();
```

**WHY:** `mpsc::Receiver::recv` can be polled repeatedly; the type does **not** encode "exactly one value". A second `send` (a bug in the worker) silently queues a second reply that the caller would happily read on a future iteration. The semantics are wrong and the type system cannot help.

**FIX:** Use `oneshot`. It models exactly-one-value at the type level.

```rust
let (resp_tx, resp_rx) = tokio::sync::oneshot::channel::<u32>();
worker_tx.send(Request { reply: resp_tx }).await?;
let val = resp_rx.await?;
```

---

## AP-4: `.unwrap()` on `Sender::send` / `SendError`

**Broken:**

```rust
loop {
    let v = produce();
    tx.send(v).await.unwrap();   // <- panics when consumer is gone
}
```

**WHY:** `SendError` means the receiver was dropped. That is a **normal life-cycle event**, not a bug: the consumer task may have shut down, the user may have cancelled, the request may have been aborted. `.unwrap()` turns this graceful end-of-life into a panic.

**FIX:** Match on the error and exit the producer cleanly.

```rust
loop {
    let v = produce();
    if tx.send(v).await.is_err() {
        break; // consumer gone, shut down gracefully
    }
}
```

For `oneshot::Sender::send`: ignore the error if losing the reply is acceptable.

```rust
let _ = resp.send(answer);
```

---

## AP-5: Forgetting to drop the original Sender, then waiting on Receiver

**Broken:**

```rust
let (tx, rx) = std::sync::mpsc::channel::<u32>();
for i in 0..4 {
    let tx = tx.clone();
    std::thread::spawn(move || tx.send(i).unwrap());
}
for v in rx { println!("{v}"); }   // <- hangs forever
```

**WHY:** `for v in rx` ends only when **every** `Sender` is dropped. The original `tx` (held by the main thread) is still alive, so the receiver waits indefinitely even after all worker threads have finished.

**FIX:** Drop the original sender after cloning.

```rust
let (tx, rx) = std::sync::mpsc::channel::<u32>();
for i in 0..4 {
    let tx = tx.clone();
    std::thread::spawn(move || tx.send(i).unwrap());
}
drop(tx); // CRITICAL
for v in rx { println!("{v}"); }
```

---

## AP-6: Holding `watch::Receiver::borrow()` across `.await`

**Broken:**

```rust
let cfg_guard = rx.borrow();              // <- read-lock
some_future.await;                        // <- holds lock across await
println!("{}", cfg_guard.threshold);
```

**WHY:** `watch::Ref<'_, T>` is a read-lock guard. While it is alive the **sender** cannot publish a new value: `tx.send(...)` blocks waiting for the lock. If the awaited future itself ends up waiting on a `tx.send`, the system deadlocks.

**FIX:** Clone the value out and drop the guard before the await.

```rust
let cfg = rx.borrow().clone();             // borrow released at end of statement
some_future.await;
println!("{}", cfg.threshold);
```

---

## AP-7: Ignoring `broadcast::RecvError::Lagged`

**Broken:**

```rust
loop {
    let v = rx.recv().await.unwrap();    // panics on Lagged AND on Closed
    handle(v);
}
```

**WHY:** `broadcast::recv()` returns `Err(Lagged(n))` when the receiver fell `n` messages behind the ring buffer. That is a **recoverable signal** that messages were skipped, not a fatal error. `.unwrap()` panics; a plain `if let Ok(v) = ...` silently swallows it; neither tells the consumer it lost data.

**FIX:** Match the variants explicitly. Recover from `Lagged` (continue the loop), break on `Closed`.

```rust
loop {
    match rx.recv().await {
        Ok(v) => handle(v),
        Err(tokio::sync::broadcast::error::RecvError::Lagged(n)) => {
            metrics::broadcast_lag().inc_by(n);
        }
        Err(tokio::sync::broadcast::error::RecvError::Closed) => break,
    }
}
```

---

## AP-8: `broadcast` for "current state" / `watch` for "every event"

**Broken (broadcast for state):**

```rust
let (tx, _) = tokio::sync::broadcast::channel::<Config>(1024);
// Push every config change to subscribers...
```

**WHY:** Two problems.
1. Subscribers that started later miss the "current" config until the next change.
2. With many config updates in a burst, slow subscribers either see all of them in order (memory cost) or lag and miss intermediate ones, but they never get an automatic "skip to latest".

**FIX (for "current state"):** Use `watch`. It coalesces intermediate values and every subscriber sees the latest value as their starting point.

```rust
let (tx, mut rx) = tokio::sync::watch::channel(Config::default());
// rx.borrow() always reads the current value; changed().await fires only on real changes.
```

**Broken (watch for events):**

```rust
let (tx, mut rx) = tokio::sync::watch::channel(Event::Start);
// Push every event...
```

**WHY:** `watch` overwrites; intermediate events are lost. If subscribers care about every event, use `broadcast`.

---

## AP-9: Busy-loop on `try_recv` in async code

**Broken:**

```rust
loop {
    match rx.try_recv() {
        Ok(v)  => process(v).await,
        Err(_) => tokio::time::sleep(Duration::from_millis(1)).await,
    }
}
```

**WHY:** A sleep-poll loop spins the runtime at 1ms granularity, burning CPU and adding latency. The async runtime is built precisely so a task can park on a future and be woken by the channel's internal `Waker` when a value is ready.

**FIX:** `recv().await`.

```rust
while let Some(v) = rx.recv().await {
    process(v).await;
}
```

For multiple sources, use `tokio::select!`.

---

## AP-10: Sharing one channel for unrelated message kinds

**Broken:**

```rust
enum Msg { Telemetry(f64), Command(String), Shutdown }
let (tx, mut rx) = tokio::sync::mpsc::channel::<Msg>(64);
```

**WHY:** Three problems.
1. Backpressure granularity collapses: a flood of `Telemetry` fills the queue, blocking critical `Command` and `Shutdown` messages behind it.
2. Slow consumers cannot prioritize different message kinds without a custom select.
3. Mixing high-frequency telemetry with rare control messages forces a buffer size that is either wasteful for control or starves telemetry.

**FIX:** One channel per logical stream, joined with `select!`.

```rust
let (tel_tx, mut tel_rx) = tokio::sync::mpsc::channel::<f64>(1024);
let (cmd_tx, mut cmd_rx) = tokio::sync::mpsc::channel::<String>(16);
let (shutdown_tx, mut shutdown_rx) = tokio::sync::oneshot::channel::<()>();

loop {
    tokio::select! {
        biased;                                              // poll cmd first if both ready
        _ = &mut shutdown_rx => break,
        Some(c) = cmd_rx.recv() => handle_command(c).await,
        Some(t) = tel_rx.recv() => handle_telemetry(t),
        else => break,
    }
}
```

---

## AP-11: `oneshot::Sender::send(...)` and then ignoring `is_closed()` upstream

**Broken:**

```rust
async fn handle(req: Request) {
    let result = expensive_work().await;  // 5s of CPU
    let _ = req.resp.send(result);        // caller may have given up 4.9s ago
}
```

**WHY:** Doing 5s of work before noticing the caller cancelled is wasted compute. `oneshot::Sender::is_closed()` (and `closed().await`) lets the worker check or wait for receiver-dropped.

**FIX:** Either poll `is_closed` at safe points, or race against `sender.closed()`.

```rust
async fn handle(mut req: Request) {
    tokio::select! {
        _ = req.resp.closed() => {
            // Caller cancelled; abandon work.
        }
        result = expensive_work() => {
            let _ = req.resp.send(result);
        }
    }
}
```

---

## AP-12: Using `tokio::sync::Mutex` to share state when an actor + channel would do

**Broken:**

```rust
let state = Arc::new(tokio::sync::Mutex::new(HashMap::new()));

let s = state.clone();
tokio::spawn(async move {
    let mut g = s.lock().await;       // contended lock
    g.insert("a", 1);
});
```

**WHY:** `tokio::sync::Mutex` serializes access via a lock that is held across `.await`. Under contention every task queues at the lock, and lock-holding-across-await is a frequent source of subtle deadlocks (especially if any awaited operation itself tries to lock).

**FIX:** Move the state into a dedicated task and talk to it through an `mpsc + oneshot` actor. The state has a single owner, no lock is needed, and contention becomes channel backpressure (which has well-defined semantics). See `examples.md` §4 ("Actor with mpsc + oneshot"). See also [[rust-impl-concurrency]] for when a `Mutex` *is* the right answer.
