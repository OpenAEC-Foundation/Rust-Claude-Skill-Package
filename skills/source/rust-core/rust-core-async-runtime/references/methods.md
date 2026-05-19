# Methods : rust-core-async-runtime

Trait signatures and runtime entry points relevant to the conceptual async model. All signatures verified against [`std::future`](https://doc.rust-lang.org/std/future/), [`std::pin`](https://doc.rust-lang.org/std/pin/), [`std::task`](https://doc.rust-lang.org/std/task/), and [tokio docs](https://docs.rs/tokio/latest/tokio/) on 2026-05-19.

---

## `std::future::Future`

```rust
pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Contract :

- `poll` returns `Poll::Ready(value)` once : after that the future MUST NOT be polled again.
- `poll` may return `Poll::Pending` any number of times. On `Pending`, the future MUST have arranged for `cx.waker()` (or a clone) to be invoked when progress is possible.
- The runtime hands `poll` a `Pin<&mut Self>` so the future cannot be moved between polls.

---

## `std::future::IntoFuture`

```rust
pub trait IntoFuture {
    type Output;
    type IntoFuture: Future<Output = Self::Output>;

    fn into_future(self) -> Self::IntoFuture;
}
```

- Blanket impl : every `Future` is also `IntoFuture`.
- Added to the prelude in edition 2024. Lets `.await` work on any `IntoFuture` (e.g. builder types that produce a future on `.await`).

---

## `std::task::Poll`

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

Provided methods :

```rust
impl<T> Poll<T> {
    pub const fn is_ready(&self) -> bool;
    pub const fn is_pending(&self) -> bool;
    pub fn map<U, F>(self, f: F) -> Poll<U>
        where F: FnOnce(T) -> U;
}
```

`std::task::ready!(expr)` macro : early-returns `Poll::Pending` from the surrounding function if `expr` is `Pending`, otherwise unwraps `Poll::Ready(_)`.

---

## `std::task::Context` and `Waker`

```rust
pub struct Context<'a> { /* ... */ }

impl<'a> Context<'a> {
    pub fn from_waker(waker: &'a Waker) -> Context<'a>;
    pub fn waker(&self) -> &'a Waker;
}
```

```rust
pub struct Waker { /* ... */ }

impl Waker {
    pub fn wake(self);
    pub fn wake_by_ref(&self);
    pub fn clone_from(&mut self, source: &Self);
    pub fn will_wake(&self, other: &Waker) -> bool;
    pub fn noop() -> &'static Waker;          // since Rust 1.85
    pub unsafe fn from_raw(waker: RawWaker) -> Waker;
}
```

- `wake(self)` consumes the waker; `wake_by_ref(&self)` does not. Use `wake_by_ref` when waking from a place that needs to keep the waker.
- `Waker::noop()` is the standard waker for testing futures without a runtime: stores nothing, wakes nothing.
- `Waker::will_wake` is a fast-path check that lets a future skip cloning the waker if the new one would wake the same task.

---

## `std::pin::Pin`

```rust
pub struct Pin<P> { /* ... */ }

impl<P: Deref> Pin<P> {
    pub unsafe fn new_unchecked(pointer: P) -> Pin<P>;
    pub fn as_ref(&self) -> Pin<&P::Target>;
}

impl<P: DerefMut> Pin<P> {
    pub fn as_mut(&mut self) -> Pin<&mut P::Target>;
}

impl<P: Deref<Target: Unpin>> Pin<P> {
    pub fn new(pointer: P) -> Pin<P>;             // safe constructor when target is Unpin
    pub fn into_inner(pin: Pin<P>) -> P;
}
```

The `std::pin::pin!` macro :

```rust
pub macro pin($value:expr) { /* stack-pins the value */ }
```

- Pins a value to the current stack frame, returning `Pin<&mut T>`.
- Stable since Rust 1.68.

`Box::pin(value)` :

```rust
impl<T> Box<T> {
    pub fn pin(x: T) -> Pin<Box<T>>;
}
```

- Allocates on the heap and returns `Pin<Box<T>>`. Standard way to produce an owned pinned future.

---

## `std::marker::Unpin`

```rust
pub auto trait Unpin {}
```

- Auto-implemented for almost every type.
- Compiler-generated async futures are `!Unpin`.
- Opt-out marker : `std::marker::PhantomPinned` (a ZST `!Unpin` type to embed in self-referential structs).

---

## Tokio runtime entry points (overview)

Full API surface lives in [[rust-impl-async-tokio]]. This file only lists the entry signatures relevant to the runtime model.

```rust
// tokio::runtime
pub struct Runtime { /* ... */ }

impl Runtime {
    pub fn new() -> io::Result<Runtime>;                  // multi-thread
    pub fn block_on<F: Future>(&self, future: F) -> F::Output;
    pub fn spawn<F>(&self, future: F) -> JoinHandle<F::Output>
        where F: Future + Send + 'static,
              F::Output: Send + 'static;
    pub fn handle(&self) -> &Handle;
    pub fn shutdown_background(self);
    pub fn shutdown_timeout(self, duration: Duration);
}

// tokio::runtime::Builder
pub struct Builder { /* ... */ }

impl Builder {
    pub fn new_current_thread() -> Builder;
    pub fn new_multi_thread() -> Builder;
    pub fn worker_threads(&mut self, val: usize) -> &mut Self;
    pub fn enable_all(&mut self) -> &mut Self;
    pub fn enable_io(&mut self) -> &mut Self;
    pub fn enable_time(&mut self) -> &mut Self;
    pub fn thread_name(&mut self, val: impl Into<String>) -> &mut Self;
    pub fn build(&mut self) -> io::Result<Runtime>;
}
```

```rust
// tokio::task
pub fn spawn<F>(future: F) -> JoinHandle<F::Output>
    where F: Future + Send + 'static,
          F::Output: Send + 'static;

pub fn spawn_local<F>(future: F) -> JoinHandle<F::Output>
    where F: Future + 'static,                            // no Send bound
          F::Output: 'static;

pub fn spawn_blocking<F, R>(f: F) -> JoinHandle<R>
    where F: FnOnce() -> R + Send + 'static,
          R: Send + 'static;

pub async fn yield_now();
```

The two bounds that matter for the conceptual model :

- **Multi-thread spawn requires `Send`** on the future and its output.
- **`spawn_local` drops the `Send` bound** but only runs inside a `LocalSet` on the current thread.
- **`spawn_blocking` returns a `JoinHandle`** of a closure run on the blocking-thread pool, NOT on the async worker threads.

---

## Tokio `JoinHandle` (overview)

```rust
pub struct JoinHandle<T> { /* ... */ }

impl<T> JoinHandle<T> {
    pub fn abort(&self);
    pub fn is_finished(&self) -> bool;
    pub fn abort_handle(&self) -> AbortHandle;
    pub fn id(&self) -> Id;
}

impl<T> Future for JoinHandle<T> {
    type Output = Result<T, JoinError>;
    // .await yields Ok(value) on success,
    // Err(JoinError) on panic-or-cancel.
}
```

- Dropping a `JoinHandle` **detaches** the task; it keeps running.
- `abort()` schedules cancellation; the task observes it at its next `.await`.

---

## Tokio `JoinSet` (structured concurrency)

```rust
pub struct JoinSet<T> { /* ... */ }

impl<T: 'static> JoinSet<T> {
    pub fn new() -> Self;

    pub fn spawn<F>(&mut self, future: F) -> AbortHandle
        where F: Future<Output = T> + Send + 'static,
              T: Send;

    pub fn spawn_local<F>(&mut self, future: F) -> AbortHandle
        where F: Future<Output = T> + 'static;

    pub fn spawn_blocking<F>(&mut self, f: F) -> AbortHandle
        where F: FnOnce() -> T + Send + 'static,
              T: Send;

    pub async fn join_next(&mut self) -> Option<Result<T, JoinError>>;
    pub async fn shutdown(&mut self);
    pub fn abort_all(&self);
    pub fn detach_all(&mut self);
    pub fn len(&self) -> usize;
    pub fn is_empty(&self) -> bool;
}

impl<T> Drop for JoinSet<T> {
    // Aborts every still-running task in the set.
}
```

The `Drop` impl is the structured-concurrency guarantee : children cannot outlive the set.

---

## What other runtimes call themselves

For completeness, the conceptual model applies identically across runtimes. The naming differs :

| Concept | tokio | smol / async-executor | embassy |
|---------|-------|-----------------------|---------|
| Runtime | `tokio::runtime::Runtime` | `async_executor::Executor` | `embassy_executor::Executor` |
| Spawn | `tokio::spawn` | `Executor::spawn` | `#[embassy_executor::task]` + `Spawner::spawn` |
| Block-on | `Runtime::block_on` | `smol::block_on` / `futures::executor::block_on` | not applicable (embedded main-loop) |
| Blocking shim | `tokio::task::spawn_blocking` | `smol::unblock` / `blocking::unblock` | not provided (embedded) |
| Structured group | `tokio::task::JoinSet` | `async_executor::Executor` + manual collection | task tree built from the executor itself |

ALWAYS verify the exact spelling against the target runtime's docs before generating code.
