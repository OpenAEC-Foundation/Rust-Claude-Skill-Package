# Examples: async / await / Future / Pin

Every snippet targets Rust 1.85+ on edition 2024 and is compilable as-is unless noted. Examples that require an executor use `tokio` with the `full` feature set.

```toml
# Cargo.toml (example)
[package]
name = "demo"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"

[dependencies]
tokio = { version = "1", features = ["full"] }
```

---

## 1. Plain async function

```rust
async fn add(a: u32, b: u32) -> u32 {
    a + b
}

#[tokio::main]
async fn main() {
    let n: u32 = add(2, 3).await;
    println!("{n}");
}
```

`add` returns `impl Future<Output = u32>`. `.await` is required to drive it; calling `add(2, 3)` without `.await` just produces an unstarted future and the compiler warns ("unused `Future`").

---

## 2. Async block, with and without `move`

```rust
#[tokio::main]
async fn main() {
    let name = String::from("alice");

    // Borrow-capturing
    let fut1 = async {
        println!("hi {name}");
    };
    fut1.await;

    // Move-capturing (required for spawn)
    let name2 = String::from("bob");
    let handle = tokio::spawn(async move {
        println!("hi {name2}");
    });
    handle.await.unwrap();
}
```

`async move` is required whenever the future outlives the current scope (e.g. handed to `tokio::spawn`, which demands `'static`).

---

## 3. AFIT: async fn in trait (Rust 1.75)

```rust
trait HttpClient {
    async fn get(&self, url: &str) -> Result<String, std::io::Error>;
}

struct DummyClient;
impl HttpClient for DummyClient {
    async fn get(&self, _url: &str) -> Result<String, std::io::Error> {
        Ok(String::from("ok"))
    }
}

async fn fetch_with<C: HttpClient>(c: &C, url: &str) -> Result<String, std::io::Error> {
    c.get(url).await
}
```

This works with **generic dispatch** (`<C: HttpClient>`). It does NOT work with `&dyn HttpClient`: AFIT methods are not dyn-compatible.

---

## 4. RPITIT with explicit `Send` bound (for `spawn`)

```rust
use std::future::Future;

trait Worker {
    fn run(&self) -> impl Future<Output = u32> + Send;
}

struct AddOne;
impl Worker for AddOne {
    fn run(&self) -> impl Future<Output = u32> + Send {
        async { 42 }
    }
}

async fn drive<W: Worker + Send + Sync + 'static>(w: std::sync::Arc<W>) {
    let h = tokio::spawn(async move { w.run().await });
    println!("{}", h.await.unwrap());
}
```

The `+ Send` bound on the returned future is what makes `tokio::spawn` accept it on the multi-thread runtime.

---

## 5. Async closure (Rust 1.85)

```rust
#[tokio::main]
async fn main() {
    let prefix = String::from(">> ");

    // async closure capturing `prefix` by move
    let printer = async move |line: &str| {
        tokio::task::yield_now().await;
        println!("{prefix}{line}");
    };

    printer("hello").await;
    printer("world").await;
}

// Generic function accepting an AsyncFn
async fn run_each<F>(items: &[&str], f: F)
where
    F: for<'a> AsyncFn(&'a str) -> (),
{
    for item in items {
        f(item).await;
    }
}
```

`async ||` solves the long-standing "closure that returns a future and borrows from the environment" expressibility problem.

---

## 6. The MutexGuard trap and its fix

```rust
use std::sync::Mutex;

// BAD: future cannot be sent between threads safely
async fn bad(m: &Mutex<u32>) -> u32 {
    let guard = m.lock().unwrap();   // MutexGuard is !Send
    tokio::task::yield_now().await;  // suspension point with guard alive
    *guard
}

// GOOD: scope the guard so it is dropped before .await
async fn good(m: &Mutex<u32>) -> u32 {
    let v = { let g = m.lock().unwrap(); *g };
    tokio::task::yield_now().await;
    v
}

// ALSO GOOD: use the async-aware mutex
async fn good_async(m: &tokio::sync::Mutex<u32>) -> u32 {
    let g = m.lock().await; // tokio::sync guard is Send-safe
    tokio::task::yield_now().await;
    *g
}
```

---

## 7. Cancellation via drop

```rust
use tokio::time::{sleep, Duration};

async fn long_running() -> &'static str {
    sleep(Duration::from_secs(10)).await;
    "done"
}

#[tokio::main]
async fn main() {
    let handle = tokio::spawn(long_running());
    sleep(Duration::from_millis(10)).await;
    handle.abort();
    let outcome = handle.await;
    assert!(outcome.is_err()); // JoinError::is_cancelled
}
```

`handle.abort()` schedules cancellation. The future is **dropped** at the next `.await`; locals run their destructors and `long_running` simply ceases to exist.

---

## 8. Manual `Future` impl (leaf future)

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

struct ReadyOnce<T>(Option<T>);

impl<T: Unpin> Future for ReadyOnce<T> {
    type Output = T;
    fn poll(mut self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<T> {
        Poll::Ready(self.0.take().expect("polled after Ready"))
    }
}

#[tokio::main]
async fn main() {
    let n: u32 = ReadyOnce(Some(7)).await;
    println!("{n}");
}
```

`T: Unpin` lets us safely use `self.0.take()`. For self-referential leaves see [pinning.md](pinning.md).

---

## 9. `pin!` macro for stack pinning

```rust
use std::future::Future;
use std::pin::pin;
use std::task::{Context, Poll};

async fn do_thing() -> u32 { 1 }

fn poll_now<F: Future>(mut fut: Pin<&mut F>, cx: &mut Context<'_>) -> Poll<F::Output> {
    fut.as_mut().poll(cx)
}

// Inside an executor or test harness:
async fn driver() {
    let fut = do_thing();
    let mut pinned = pin!(fut);
    let waker = std::task::Waker::noop();
    let mut cx = Context::from_waker(&waker);
    let _ = poll_now(pinned.as_mut(), &mut cx);
}
```

`pin!` avoids the `Box::pin` heap allocation when stack lifetime suffices.

---

## 10. `BoxFuture` type-erasure

```rust
use std::future::Future;
use std::pin::Pin;

type BoxFuture<'a, T> = Pin<Box<dyn Future<Output = T> + Send + 'a>>;

fn pick(flag: bool) -> BoxFuture<'static, u32> {
    if flag {
        Box::pin(async { 1 })
    } else {
        Box::pin(async {
            tokio::task::yield_now().await;
            2
        })
    }
}
```

Use this when you need to choose between heterogeneous futures at runtime, or store futures in a `Vec`.

---

## 11. Edition 2024: precise capture with `+ use<>`

```rust
use std::future::Future;

// Default in edition 2024: captures 'a implicitly
fn echo<'a>(buf: &'a str) -> impl Future<Output = &'a str> + Send {
    async move { buf }
}

// Spelled explicitly: capture 'a only, do not capture any type parameter
fn echo_explicit<'a>(buf: &'a str) -> impl Future<Output = &'a str> + Send + use<'a> {
    async move { buf }
}
```

The empty form `+ use<>` would compile here only if the body did not borrow `buf`; we keep `'a` so the borrow is captured.

---

## 12. `IntoFuture` for await-on-non-future

```rust
use std::future::{Future, IntoFuture};

struct Built { n: u32 }

impl IntoFuture for Built {
    type Output = u32;
    type IntoFuture = std::future::Ready<u32>;
    fn into_future(self) -> Self::IntoFuture {
        std::future::ready(self.n)
    }
}

#[tokio::main]
async fn main() {
    let n: u32 = Built { n: 5 }.await; // .await calls IntoFuture::into_future
    assert_eq!(n, 5);
}
```

Most builder-style APIs (e.g. `reqwest::RequestBuilder`) use `IntoFuture` so that `.await` works directly on the builder. `IntoFuture` is in the edition-2024 prelude.

---

## 13. `tokio::pin!` versus `std::pin::pin!`

```rust
async fn demo() {
    let fut = tokio::time::sleep(std::time::Duration::from_millis(10));

    // Option A: tokio macro, re-pins on the stack
    tokio::pin!(fut);
    fut.as_mut().await; // fut is Pin<&mut Sleep>

    // Option B: std macro, same effect, no tokio dependency
    let fut2 = tokio::time::sleep(std::time::Duration::from_millis(10));
    let mut fut2 = std::pin::pin!(fut2);
    fut2.as_mut().await;
}
```

For library code prefer `std::pin::pin!`. For application code either is fine.
