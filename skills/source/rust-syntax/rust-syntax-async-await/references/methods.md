# Methods reference: async / Future / Pin API surface

Complete signatures for `Future`, `Context`, `Waker`, `Poll`, `Pin`, the `pin!` macro, and the `AsyncFn` family. Verified against std (Rust 1.85+, edition 2024) and the rust-blog 1.75 / 1.85 release notes.

---

## `std::future::Future`

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Members:

| Item | Signature | Notes |
|------|-----------|-------|
| `type Output` | associated type | Final value produced when the future completes |
| `fn poll` | `(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>` | Must store `cx.waker()` clone on `Pending`; UB on poll-after-`Ready` |

[Source: std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html)

Related free items in `std::future`:

| Item | Signature | Purpose |
|------|-----------|---------|
| `fn ready<T>(t: T) -> Ready<T>` | returns a `Future` that yields `t` immediately | Sync-to-async adapter |
| `fn pending<T>() -> Pending<T>` | returns a `Future` that never completes | Test stub |
| `fn poll_fn<T, F>(f: F) -> PollFn<F>` | `where F: FnMut(&mut Context<'_>) -> Poll<T>` | Build a future from a poll closure |
| `trait IntoFuture` | `type Output; type IntoFuture: Future<Output = Self::Output>; fn into_future(self) -> Self::IntoFuture` | `.await` lowers to `IntoFuture::into_future(_).await`. In the edition-2024 prelude. |

[Source: std::future](https://doc.rust-lang.org/std/future/index.html)

---

## `std::task::Poll`

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Poll::is_ready` | `&self -> bool` | True iff `Ready(_)` |
| `Poll::is_pending` | `&self -> bool` | True iff `Pending` |
| `Poll::map<U, F>` | `self, f: F where F: FnOnce(T) -> U -> Poll<U>` | Map the success value |
| `Poll::map_ok` | (for `Poll<Result<T, E>>`) | Map Ok of inner result |

[Source: std::task::Poll](https://doc.rust-lang.org/std/task/enum.Poll.html)

---

## `std::task::Context` / `Waker`

```rust
pub struct Context<'a> { /* fields private */ }
```

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Context::from_waker` | `(waker: &Waker) -> Context<'_>` | Construct a Context (executor-side) |
| `Context::waker` | `&self -> &Waker` | Borrow the contained waker |

```rust
pub struct Waker { /* fields private */ }
```

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Waker::wake` | `self -> ()` | Schedule the task; consumes the waker |
| `Waker::wake_by_ref` | `&self -> ()` | Schedule without consuming |
| `Waker::will_wake` | `&self, other: &Waker -> bool` | Cheap equivalence check |
| `Waker::clone` | (`Clone`) | Cheap clone |
| `Waker::data` | `&self -> *const ()` (1.83) | Inspect raw data ptr |
| `Waker::vtable` | `&self -> &'static RawWakerVTable` (1.83) | Inspect vtable |
| `Waker::new` | `data: *const (), vtable: &'static RawWakerVTable -> Self` (1.83) | Safe constructor |
| `Waker::noop` | `() -> &'static Waker` (1.85) | A waker that does nothing, useful for tests |

[Source: std::task::Waker](https://doc.rust-lang.org/std/task/struct.Waker.html)

---

## `std::pin::Pin`

```rust
pub struct Pin<P> { /* private */ }
```

Constructors:

| Method | Signature | When safe |
|--------|-----------|-----------|
| `Pin::new` | `pointer: P -> Pin<P> where <P as Deref>::Target: Unpin` | Only `Unpin` pointees |
| `Pin::new_unchecked` | `pointer: P -> Pin<P>` | `unsafe`. Caller asserts the pointee will not move until dropped |
| `Pin::static_ref` | `r: &'static T -> Pin<&'static T>` | `'static` values are trivially pinnable |
| `Pin::static_mut` | `r: &'static mut T -> Pin<&'static mut T>` | Same as above for mutable refs |

Projection / borrow:

| Method | Signature | Purpose |
|--------|-----------|---------|
| `Pin::as_ref` | `&self -> Pin<&P::Target>` | Reborrow as `Pin<&T>` |
| `Pin::as_mut` | `&mut self -> Pin<&mut P::Target>` | Reborrow as `Pin<&mut T>` |
| `Pin::as_deref_mut` | `&mut self -> Pin<&mut <P::Target as Deref>::Target>` (1.84) | Project through a layer of `Deref` |
| `Pin::get_ref` | `self -> &P::Target` | Discard pin guarantee (always safe) |
| `Pin::get_mut` | `self -> &mut P::Target where P::Target: Unpin` | `Unpin` only |
| `Pin::get_unchecked_mut` | `self -> &mut P::Target` | `unsafe`. Caller MUST NOT use the ref to move the value |
| `Pin::into_inner` | `pin: Pin<P> -> P where P::Target: Unpin` | `Unpin` only |
| `Pin::into_inner_unchecked` | `pin: Pin<P> -> P` | `unsafe` |
| `Pin::map_unchecked` | `f: F -> Pin<&U>` | `unsafe` projection to a field |
| `Pin::map_unchecked_mut` | `f: F -> Pin<&mut U>` | `unsafe` mutable projection |
| `Pin::set` | `self: &mut Pin<P>, value: P::Target` | Replace the pointee in place. Safe iff `P::Target: Sized` |

[Source: std::pin::Pin](https://doc.rust-lang.org/std/pin/struct.Pin.html)

---

## `std::pin::pin!` macro (1.68)

```rust
macro_rules! pin {
    ($value:expr $(,)?) => { ... };
}
```

Behaviour: binds the expression to an anonymous local with `'static`-like pinning guarantees within the current scope and yields `Pin<&mut T>`. Stack-pin without heap allocation.

```rust
use std::pin::pin;

async fn demo() {
    let fut = some_future();
    let mut fut = pin!(fut);          // Pin<&mut _>
    poll_with_some_executor(fut.as_mut());
}
```

[Source: std::pin::pin!](https://doc.rust-lang.org/std/pin/macro.pin.html)

---

## `std::marker::Unpin` and `PhantomPinned`

| Item | Definition | Effect |
|------|------------|--------|
| `trait Unpin` | `auto trait Unpin` | Implemented for every type whose every field is `Unpin` |
| `struct PhantomPinned` | zero-sized marker; `!Unpin` | Including a field of this type opts the containing struct out of `Unpin` |

Almost every type in Rust is `Unpin`. State machines generated by `async fn` are `!Unpin` because they may be self-referential.

[Source: std::marker::Unpin](https://doc.rust-lang.org/std/marker/trait.Unpin.html) [Source: std::marker::PhantomPinned](https://doc.rust-lang.org/std/marker/struct.PhantomPinned.html)

---

## `AsyncFn` / `AsyncFnMut` / `AsyncFnOnce` (Rust 1.85)

Stabilized parallel to `Fn` / `FnMut` / `FnOnce`:

```rust
pub trait AsyncFnOnce<Args: Tuple> {
    type Output;
    type CallOnceFuture: Future<Output = Self::Output>;
    fn async_call_once(self, args: Args) -> Self::CallOnceFuture;
}

pub trait AsyncFnMut<Args: Tuple>: AsyncFnOnce<Args> {
    type CallRefFuture<'a>: Future<Output = Self::Output> where Self: 'a;
    fn async_call_mut(&mut self, args: Args) -> Self::CallRefFuture<'_>;
}

pub trait AsyncFn<Args: Tuple>: AsyncFnMut<Args> {
    fn async_call(&self, args: Args) -> Self::CallRefFuture<'_>;
}
```

Usage: declare a generic bound with the parenthesised sugar form:

```rust
fn run<F>(_f: F) where F: AsyncFn(u32, u32) -> u32 { /* ... */ }
fn run_mut<F>(_f: F) where F: AsyncFnMut(u32) -> () { /* ... */ }
fn run_once<F>(_f: F) where F: AsyncFnOnce() -> String { /* ... */ }
```

Closures written as `async || { ... }`, `async move || { ... }` implement these traits depending on how they capture.

[Source: Rust 1.85 release notes](https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/) [Source: std::ops::AsyncFn](https://doc.rust-lang.org/std/ops/trait.AsyncFn.html)

---

## AFIT and RPITIT (Rust 1.75)

Two stabilized features in trait definitions:

### AFIT (async fn in trait)

```rust
trait T {
    async fn m(&self, x: u32) -> u32;
}
```

Desugar (conceptual):

```rust
trait T {
    fn m<'a>(&'a self, x: u32) -> impl Future<Output = u32> + use<'a, Self> + 'a;
}
```

Constraints:

- Not dyn-compatible by itself.
- `Send`-ness of the returned future is structural; cannot be declared.

### RPITIT (return-position impl Trait in trait)

```rust
trait T {
    fn m(&self) -> impl Future<Output = u32> + Send;
}
```

Constraints:

- Each impl may return a different concrete future type, subject to the declared bounds.
- May be combined with edition-2024 `+ use<>` precise-capture.

[Source: Rust 1.75 release notes](https://blog.rust-lang.org/2023/12/28/Rust-1.75.0/)

---

## Helpful free items used in async code

| Item | Where | Signature | Use |
|------|-------|-----------|-----|
| `std::future::ready` | `std::future` | `<T>(t: T) -> Ready<T>` | Already-resolved future |
| `std::future::pending` | `std::future` | `<T>() -> Pending<T>` | Never-resolves future (test) |
| `std::future::poll_fn` | `std::future` | `<T, F>(f: F) -> PollFn<F> where F: FnMut(&mut Context<'_>) -> Poll<T>` | Build a future from a closure |
| `std::pin::pin!` | macro | `pin!(expr) -> Pin<&mut T>` | Stack-pin |
| `Box::pin` | inherent | `<T>(t: T) -> Pin<Box<T>>` | Heap-pin |

For runtime-side surface (`tokio::spawn`, `JoinHandle`, `JoinSet`, `tokio::select!`, `tokio::sync::Mutex`, `tokio::time::sleep`) see [[rust-impl-async-tokio]].
