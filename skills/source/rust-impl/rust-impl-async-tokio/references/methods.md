# Tokio runtime, task and concurrency APIs

All signatures verified against `https://docs.rs/tokio/latest/tokio/` on 2026-05-19. Tokio 1.x, Rust 1.85+, edition 2024.

---

## `tokio::runtime::Runtime`

```rust
impl Runtime {
    pub fn new() -> std::io::Result<Runtime>;                      // multi_thread, enable_all
    pub fn block_on<F: Future>(&self, future: F) -> F::Output;
    pub fn spawn<F>(&self, future: F) -> JoinHandle<F::Output>
        where F: Future + Send + 'static, F::Output: Send + 'static;
    pub fn spawn_blocking<F, R>(&self, func: F) -> JoinHandle<R>
        where F: FnOnce() -> R + Send + 'static, R: Send + 'static;
    pub fn handle(&self) -> &Handle;
    pub fn enter(&self) -> EnterGuard<'_>;
    pub fn shutdown_timeout(self, duration: Duration);
    pub fn shutdown_background(self);
}
```

`Runtime::new()` builds a multi_thread runtime with all drivers enabled. Use the `Builder` for anything else.

## `tokio::runtime::Builder`

```rust
impl Builder {
    pub fn new_multi_thread() -> Builder;
    pub fn new_current_thread() -> Builder;
    pub fn worker_threads(&mut self, n: usize) -> &mut Self;
    pub fn max_blocking_threads(&mut self, n: usize) -> &mut Self;
    pub fn thread_name(&mut self, name: impl Into<String>) -> &mut Self;
    pub fn thread_stack_size(&mut self, n: usize) -> &mut Self;
    pub fn enable_io(&mut self) -> &mut Self;
    pub fn enable_time(&mut self) -> &mut Self;
    pub fn enable_all(&mut self) -> &mut Self;                     // io + time
    pub fn on_thread_start(&mut self, f: impl Fn() + Send + Sync + 'static) -> &mut Self;
    pub fn on_thread_stop(&mut self, f: impl Fn() + Send + Sync + 'static) -> &mut Self;
    pub fn build(&mut self) -> std::io::Result<Runtime>;
}
```

## `tokio::runtime::Handle`

A cheap clone of a runtime entry-point. Use to schedule work onto a runtime from elsewhere.

```rust
impl Handle {
    pub fn current() -> Handle;                                    // panics if no runtime
    pub fn try_current() -> Result<Handle, TryCurrentError>;
    pub fn spawn<F>(&self, future: F) -> JoinHandle<F::Output>;
    pub fn spawn_blocking<F, R>(&self, func: F) -> JoinHandle<R>;
    pub fn block_on<F: Future>(&self, future: F) -> F::Output;     // panics from inside async
    pub fn enter(&self) -> EnterGuard<'_>;
    pub fn runtime_flavor(&self) -> RuntimeFlavor;
}
```

## `tokio::spawn`, `spawn_blocking`, `block_in_place`

```rust
pub fn tokio::spawn<F>(future: F) -> JoinHandle<F::Output>
    where F: Future + Send + 'static, F::Output: Send + 'static;

pub fn tokio::task::spawn_blocking<F, R>(func: F) -> JoinHandle<R>
    where F: FnOnce() -> R + Send + 'static, R: Send + 'static;

pub fn tokio::task::block_in_place<F, R>(f: F) -> R
    where F: FnOnce() -> R;                                        // multi_thread only

pub async fn tokio::task::yield_now();                             // cooperative reschedule
pub async fn tokio::task::unconstrained<F>(f: F) -> F::Output;     // bypass cooperative budget
```

`block_in_place` panics on `current_thread`. Use `spawn_blocking` instead when you can move ownership; `block_in_place` is for cases where the surrounding task must stay (e.g. you hold a non-Send guard).

## `tokio::task::JoinHandle<T>`

```rust
impl<T> JoinHandle<T> {
    pub fn abort(&self);                                           // schedule cancel
    pub fn is_finished(&self) -> bool;
    pub fn abort_handle(&self) -> AbortHandle;
    pub fn id(&self) -> Id;
}

impl<T> Future for JoinHandle<T> {
    type Output = Result<T, JoinError>;
}
```

Dropping a `JoinHandle` does NOT abort; the task is detached. Use `abort_handle()` to keep cancellation control after detaching.

## `tokio::task::AbortHandle`

```rust
impl AbortHandle {
    pub fn abort(&self);
    pub fn is_finished(&self) -> bool;
    pub fn id(&self) -> Id;
}
```

Clone-friendly; multiple abort handles per task are fine.

## `tokio::task::JoinError`

```rust
impl JoinError {
    pub fn is_panic(&self) -> bool;
    pub fn is_cancelled(&self) -> bool;
    pub fn into_panic(self) -> Box<dyn Any + Send + 'static>;      // panics if !is_panic
    pub fn try_into_panic(self) -> Result<Box<dyn Any + Send + 'static>, JoinError>;
    pub fn id(&self) -> Id;
}
```

To re-raise: `std::panic::resume_unwind(err.into_panic())`.

## `tokio::task::JoinSet<T>`

```rust
impl<T: 'static> JoinSet<T> {
    pub fn new() -> Self;
    pub fn spawn<F>(&mut self, future: F) -> AbortHandle
        where F: Future<Output = T> + Send + 'static, T: Send;
    pub fn spawn_on<F>(&mut self, future: F, handle: &Handle) -> AbortHandle;
    pub fn spawn_blocking<F>(&mut self, f: F) -> AbortHandle
        where F: FnOnce() -> T + Send + 'static, T: Send;
    pub fn spawn_local<F>(&mut self, future: F) -> AbortHandle
        where F: Future<Output = T> + 'static;                     // requires LocalSet
    pub async fn join_next(&mut self) -> Option<Result<T, JoinError>>;
    pub async fn join_next_with_id(&mut self) -> Option<Result<(Id, T), JoinError>>;
    pub fn try_join_next(&mut self) -> Option<Result<T, JoinError>>;
    pub fn abort_all(&mut self);
    pub async fn shutdown(&mut self);                              // abort + join all
    pub fn detach_all(&mut self);
    pub fn len(&self) -> usize;
    pub fn is_empty(&self) -> bool;
    pub fn poll_join_next(&mut self, cx: &mut Context<'_>) -> Poll<Option<Result<T, JoinError>>>;
}
```

`JoinSet` aborts every remaining task on drop. To keep tasks running after the set goes out of scope, call `detach_all()` first.

## `tokio::select!` macro

Syntax sketch:

```text
tokio::select! {
    [biased;]
    <pattern> = <future> [, if <guard>] => <handler>,
    <pattern> = <future> [, if <guard>] => <handler>,
    ...
    [else => <handler>,]
}
```

Semantics:

- Without `biased;`, polling order is randomized per call.
- With `biased;`, branches poll top-to-bottom every call.
- A branch with `if <guard>` is disabled when the guard is false; its future is not polled.
- `else` runs when every branch is disabled.
- Every non-winning future is dropped (cancelled) the moment a branch wins.

## `tokio::time` essentials

```rust
pub async fn tokio::time::sleep(duration: Duration);
pub async fn tokio::time::sleep_until(deadline: Instant);
pub async fn tokio::time::timeout<F: Future>(duration: Duration, future: F)
    -> Result<F::Output, Elapsed>;
pub async fn tokio::time::timeout_at<F: Future>(deadline: Instant, future: F)
    -> Result<F::Output, Elapsed>;
pub fn tokio::time::interval(period: Duration) -> Interval;        // ticks at fixed rate
pub fn tokio::time::interval_at(start: Instant, period: Duration) -> Interval;
```

`Interval` has `tick().await -> Instant` and supports `MissedTickBehavior::{Burst, Delay, Skip}`.

## `tokio::task_local!`

```rust
tokio::task_local! {
    static KEY: ValueType;
}

impl<T> LocalKey<T> {
    pub fn scope<F: Future>(&'static self, value: T, f: F) -> TaskLocalFuture<T, F>;
    pub fn sync_scope<F: FnOnce() -> R, R>(&'static self, value: T, f: F) -> R;
    pub fn with<R>(&'static self, f: impl FnOnce(&T) -> R) -> R;   // panics outside scope
    pub fn try_with<R>(&'static self, f: impl FnOnce(&T) -> R) -> Result<R, AccessError>;
    pub fn get(&'static self) -> T where T: Copy;
}
```

## `tokio_util::sync::CancellationToken`

External (`tokio-util` crate) but standard practice for cancellation:

```rust
impl CancellationToken {
    pub fn new() -> Self;
    pub fn child_token(&self) -> CancellationToken;
    pub fn cancel(&self);
    pub fn is_cancelled(&self) -> bool;
    pub async fn cancelled(&self);
    pub fn run_until_cancelled<F: Future>(&self, fut: F) -> impl Future<Output = Option<F::Output>>;
}
```

Cancelling a parent cascades to every child. ALWAYS hand `child_token()` clones to spawned tasks; keep the parent in the coordinator.
