# rust-errors-async: anti-patterns reference

Six recurring mistakes in async Rust, each with why it fails and the correct fix. Sourced from the clippy lint database, the Tokio docs, and the Async Book.

---

## AP-1: holding a `std::sync::MutexGuard` across `.await`

```rust
// WRONG
async fn bad(m: std::sync::Arc<std::sync::Mutex<i32>>) {
    let g = m.lock().unwrap();
    do_async_work().await; // g held across await -> future is !Send
    *g;
}
```

Why it fails: `std::sync::MutexGuard` is `!Send`. The desugared future stores it across the `.await`, so the whole future becomes `!Send` and cannot be `tokio::spawn`ed on a multi-thread runtime. Even on a single-thread runtime it is a latent deadlock: a blocking `std::sync::Mutex` held across a yield point can stall other tasks that need the same lock.

Fix: scope the guard so it drops before the `.await` (read the value out inside a `{ }` block). If the lock genuinely must be held across the `.await`, use `tokio::sync::Mutex`, whose guard is `Send` and whose `.lock()` is `async`. Reference: Async Book, Tokio `tokio::sync::Mutex` docs.

---

## AP-2: wrapping every future in `Box::pin` to silence pin errors

```rust
// WRONG: needless heap allocation
async fn bad() {
    let fut = Box::pin(some_async_op()); // not needed for local use
    fut.await;
}
```

Why it fails: `Box::pin` heap-allocates. A future used only within the current scope needs a stack pin, which is free. `select!` already pins its branch futures internally, and `.await` on a value pins it implicitly. Reflexive `Box::pin` adds an allocation per call for no benefit and hides the real question (is the future stored, returned, or type-erased).

Fix: use `std::pin::pin!` or `tokio::pin!` for stack-local futures. Reserve `Box::pin` for futures that are stored in a struct, returned, pushed into a `Vec`, or type-erased as `Pin<Box<dyn Future>>`. Reference: `std::pin` docs.

---

## AP-3: `#[async_trait]` on a trait used only with static dispatch

```rust
// WRONG: async_trait on a trait that is never used as dyn Trait
#[async_trait::async_trait]
trait Repo {
    async fn load(&self, id: u64) -> String;
}
// every caller is `fn use_it<R: Repo>(r: &R)` -- never `dyn Repo`
```

Why it fails: `#[async_trait]` rewrites every method to return `Pin<Box<dyn Future + Send>>`, which heap-allocates on every call. That cost only buys object safety. If the trait is only ever used through a generic bound (`T: Repo`) or `impl Repo`, native AFIT (stable since Rust 1.75) gives the same result with zero allocation and full monomorphization.

Fix: use native `async fn` in the trait. Add `#[async_trait]` ONLY when you need `dyn Trait`, `Box<dyn Trait>`, `&dyn Trait`, or a trait-level `Send` bound. Reference: Rust 1.75 release notes (AFIT/RPITIT).

---

## AP-4: calling `block_on` inside an async context

```rust
// WRONG
#[tokio::main]
async fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(work()); // panics: cannot start a runtime within a runtime
}
```

Why it fails: a Tokio runtime is bound to its worker threads. Creating a second `Runtime` and calling `block_on` from inside one panics with "Cannot start a runtime from within a runtime". `futures::executor::block_on` inside Tokio nests executors and can deadlock, because the inner executor blocks the worker thread that the outer runtime needs.

Fix: if you are already in `async` code, just `.await` the future. To bridge from a *synchronous* function that runs inside async code, get the running runtime with `tokio::runtime::Handle::current()` and call `handle.block_on(fut)` inside `tokio::task::block_in_place`. Reference: Tokio docs, clippy `clippy::manual_async_fn` discussion.

---

## AP-5: running CPU-bound work directly on an async worker

```rust
// WRONG
async fn bad() {
    let total: u64 = (0..100_000_000u64).sum(); // blocks the worker for seconds
    println!("{total}");
}
```

Why it fails: async worker threads make progress only when tasks reach an `.await` and yield. A long CPU-bound loop never yields, so it monopolizes the worker thread; every other task scheduled on that worker stops making progress. The runtime cannot detect this and emits no error. The symptom is unrelated tasks freezing.

Fix: move CPU-bound work to `tokio::task::spawn_blocking`, which runs it on the dedicated blocking thread pool and returns a `JoinHandle`. Use `tokio::task::block_in_place` only when the work must stay on the current task and the runtime is multi-thread (it panics on a `current_thread` runtime). Reference: Async Book, Tokio `spawn_blocking` / `block_in_place` docs, clippy async lints.

---

## AP-6: cloning large data to dodge a `Send` error

```rust
// WRONG: clones the whole Vec just to avoid holding a guard across .await
async fn bad(m: std::sync::Arc<std::sync::Mutex<Vec<u8>>>) {
    let snapshot = m.lock().unwrap().clone(); // deep copy of every byte
    do_async_work().await;
    process(&snapshot);
}
```

Why it fails: the `Send` error in this case is caused by the `MutexGuard` crossing `.await`, not by the data. Cloning the entire `Vec` removes the guard, but at the cost of a full deep copy on every call, which can dominate runtime. It treats a scoping problem as a memory-allocation problem.

Fix: scope the guard in a `{ }` block and extract only what you actually need across the `.await` (often a small value, an index, or a `Copy` field). Clone only when the awaited code genuinely needs an independent owned copy of the large structure, not as a reflex to silence the compiler. Reference: clippy `clippy::redundant_clone`, Async Book.
