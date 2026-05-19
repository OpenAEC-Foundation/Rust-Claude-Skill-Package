# Anti-patterns: async / Future / Pin

Real footguns that compile-error or run-buggy. Each entry: surface symptom, the wrong code, why it fails, the fix.

---

## AP-1: Holding `std::sync::MutexGuard` across `.await`

**Surface symptom**: `tokio::spawn` rejects the future with "future cannot be sent between threads safely". On `current_thread` runtime the future may compile, but the lock is held across an arbitrarily long suspension, throttling every other task that wants the same mutex.

**Bad**:

```rust
use std::sync::Mutex;

async fn handle(m: &Mutex<u32>) {
    let g = m.lock().unwrap();   // std::sync::MutexGuard is !Send
    do_io().await;               // suspension; future becomes !Send
    println!("{}", *g);
}
```

**Why it fails**: `std::sync::MutexGuard` is `!Send` because the OS-level mutex must be unlocked by the same thread that locked it. Multi-thread `tokio::spawn` requires `Send` futures. Even on `current_thread`, holding a sync mutex across `.await` blocks every other task that contends for it.

**Fix A**: scope the guard so it is dropped before the `.await`:

```rust
async fn handle(m: &Mutex<u32>) {
    let v = { let g = m.lock().unwrap(); *g };
    do_io().await;
    println!("{v}");
}
```

**Fix B**: use the async-aware mutex from tokio:

```rust
async fn handle(m: &tokio::sync::Mutex<u32>) {
    let g = m.lock().await; // guard is Send
    do_io().await;
    println!("{}", *g);
}
```

Pick `std::sync::Mutex` + scoping for short critical sections that do not need to outlive an `.await`. Pick `tokio::sync::Mutex` only when the critical section genuinely needs to span an `.await`.

---

## AP-2: Calling `.poll()` directly

**Surface symptom**: undefined behaviour, panics, or "implementation of `Future` is not general enough" errors. Often surfaced as a fight with `Pin`.

**Bad**:

```rust
use std::future::Future;
use std::task::{Context, Poll};

async fn run() -> u32 { 42 }

fn drive_wrong() {
    let mut fut = run();
    let mut cx: Context<'_> = todo!();
    // ERROR: Future::poll requires Pin<&mut Self>; also: poll-after-Ready is UB
    let _ = Pin::new(&mut fut).poll(&mut cx);
}
```

**Why it fails**: the trait contract says `poll` MUST NOT be called after a previous call returned `Ready`. It also requires a `Pin<&mut Self>` receiver, which for `!Unpin` types (any state machine compiled from `async`) cannot be obtained safely with `Pin::new`.

**Fix**: never call `poll` by hand. Use `.await` (in an `async` context) or hand the future to an executor. For unit tests of leaf futures use `tokio::test`:

```rust
#[tokio::test]
async fn test_run() {
    assert_eq!(run().await, 42);
}
```

If you truly need to drive a future from sync code, use `tokio::runtime::Runtime::block_on`:

```rust
let rt = tokio::runtime::Runtime::new().unwrap();
let v = rt.block_on(run());
```

---

## AP-3: `block_on` inside a tokio runtime

**Surface symptom**: `Cannot start a runtime from within a runtime` panic, or silent deadlock.

**Bad**:

```rust
#[tokio::main]
async fn main() {
    // PANIC: runtime is already active
    let v = tokio::runtime::Handle::current().block_on(async { 1 });
    println!("{v}");
}
```

**Why it fails**: `block_on` parks the current OS thread until the inner future resolves. Inside a tokio runtime the current thread is already a worker; parking it can starve the runtime, and tokio's runtime explicitly refuses to nest in many cases.

**Fix**: stay async. Use `.await`:

```rust
#[tokio::main]
async fn main() {
    let v = (async { 1 }).await;
    println!("{v}");
}
```

If you genuinely need to run blocking code from inside async, use `tokio::task::spawn_blocking`:

```rust
let v = tokio::task::spawn_blocking(|| 1 + 2).await.unwrap();
```

---

## AP-4: Missing `#[tokio::main]` on async `main`

**Surface symptom**: "main function is not allowed to be async" (E0752).

**Bad**:

```rust
async fn main() {
    println!("hello");
}
```

**Why it fails**: Rust's entry-point convention requires `main` to be `fn main() -> T` for a `T: Termination`, and synchronous. There is no built-in runtime.

**Fix A**: add the macro attribute:

```rust
#[tokio::main]
async fn main() {
    println!("hello");
}
```

**Fix B**: build the runtime manually:

```rust
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        println!("hello");
    });
}
```

Use Fix A for application code, Fix B when you need explicit control over runtime configuration (worker count, blocking-pool size).

---

## AP-5: Mixing tokio with async-std (or smol) in the same project

**Surface symptom**: timers never fire, IO hangs forever, "no reactor running" panics, or `block_on` from one runtime inside the other.

**Bad**:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
async-std = "1"
```

```rust
#[tokio::main]
async fn main() {
    // async-std timer requires async-std's reactor; tokio's runtime does not poll it
    async_std::task::sleep(std::time::Duration::from_secs(1)).await;
}
```

**Why it fails**: each runtime has its own reactor (IO event source) and timer wheel. A future produced by crate `X-tokio` only makes progress under a tokio reactor; one produced by `X-async-std` only under async-std's reactor. The Future trait is shared but the runtime services are not.

**Fix**: pick **one** runtime per binary and use its ecosystem (`tokio::time::sleep`, `tokio::net`, etc.). Library crates should be runtime-agnostic where possible; if a crate must depend on a runtime, expose it as an optional Cargo feature.

```rust
#[tokio::main]
async fn main() {
    tokio::time::sleep(std::time::Duration::from_secs(1)).await;
}
```

---

## AP-6: Returning a `&T` from an `async fn` that does not outlive the future

**Surface symptom**: "borrowed value does not live long enough", or "lifetime may not live long enough" after upgrading to edition 2024.

**Bad**:

```rust
async fn first_word(s: String) -> &str {
    s.split_whitespace().next().unwrap_or("")
}
```

**Why it fails**: `s` is owned by the future's state. The returned `&str` borrows from `s`. After the future resolves, `s` is dropped (it lives inside the state machine), so the returned reference would dangle.

**Fix A**: own the returned data:

```rust
async fn first_word(s: String) -> String {
    s.split_whitespace().next().unwrap_or("").to_string()
}
```

**Fix B**: borrow from the caller, not the future's state:

```rust
async fn first_word(s: &str) -> &str {
    s.split_whitespace().next().unwrap_or("")
}
```

In edition 2024 the returned future captures `'a` from `&'a str` automatically; in edition 2021 you may need to spell out `-> impl Future<Output = &'a str> + 'a` instead of using `async fn`.

---

## AP-7: Spawning a future that holds `Rc<T>`

**Surface symptom**: "the trait `Send` is not implemented for `Rc<...>`" when calling `tokio::spawn`.

**Bad**:

```rust
use std::rc::Rc;

#[tokio::main]
async fn main() {
    let data = Rc::new(vec![1, 2, 3]);
    tokio::spawn(async move {
        println!("{:?}", data); // Rc is !Send
    });
}
```

**Why it fails**: `Rc<T>` has non-atomic reference counting; sending it between threads would race on the count. The multi-thread `tokio::spawn` requires `Send`.

**Fix A**: switch to `Arc<T>`:

```rust
use std::sync::Arc;

#[tokio::main]
async fn main() {
    let data = Arc::new(vec![1, 2, 3]);
    tokio::spawn(async move {
        println!("{:?}", data);
    });
}
```

**Fix B**: spawn on a `current_thread` runtime via `tokio::task::spawn_local` (`!Send` allowed):

```rust
let local = tokio::task::LocalSet::new();
local.run_until(async {
    tokio::task::spawn_local(async move {
        let data = std::rc::Rc::new(vec![1, 2, 3]);
        println!("{:?}", data);
    }).await.unwrap();
}).await;
```

Use Fix A unless you have a hard reason to keep `Rc` (typical: integrating with non-`Send` GUI types).

---

## AP-8: Implementing `Future` manually and forgetting to register the waker

**Surface symptom**: the future returns `Pending` once and is never polled again. Looks like a hang.

**Bad**:

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use std::sync::atomic::{AtomicBool, Ordering};

struct Flag<'a> { ready: &'a AtomicBool }

impl Future for Flag<'_> {
    type Output = ();
    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<()> {
        if self.ready.load(Ordering::Acquire) {
            Poll::Ready(())
        } else {
            Poll::Pending // BUG: never registered cx.waker() with a notifier
        }
    }
}
```

**Why it fails**: the `Future` contract requires that on `Pending` the future arranges for the waker to be invoked when progress is possible. Without registering it, no one will re-poll the future, even when `ready` flips to true.

**Fix**: own the waker. Either store it and have the producer call `wake_by_ref` on flip, or schedule via a runtime primitive (`tokio::sync::Notify`):

```rust
use tokio::sync::Notify;

struct Flag<'a> { ready: &'a std::sync::atomic::AtomicBool, notify: &'a Notify }

async fn wait(f: &Flag<'_>) {
    loop {
        if f.ready.load(std::sync::atomic::Ordering::Acquire) {
            return;
        }
        f.notify.notified().await;
    }
}
```

For leaf futures that drive a hardware/OS event source, see the `tokio-util` `PollSender` and `AsyncFd` patterns.

---

## AP-9: Trying to use AFIT through `dyn Trait`

**Surface symptom**: "the trait `Foo` is not dyn compatible because method `m` returns `impl Future`".

**Bad**:

```rust
trait Foo {
    async fn m(&self) -> u32;
}

fn use_dyn(_f: &dyn Foo) {} // ERROR: not dyn-compatible
```

**Why it fails**: each impl returns a different anonymous future type, so the size at the `dyn` call site is unknown.

**Fix A**: use the `async-trait` crate (boxes the future):

```rust
#[async_trait::async_trait]
trait Foo {
    async fn m(&self) -> u32;
}

fn use_dyn(_f: &dyn Foo) {} // OK
```

**Fix B**: hand-write RPITIT returning a boxed future:

```rust
use std::future::Future;
use std::pin::Pin;

trait Foo {
    fn m<'a>(&'a self) -> Pin<Box<dyn Future<Output = u32> + Send + 'a>>;
}
```

Use Fix A for ergonomics, Fix B when you want to avoid the macro and keep the boxing explicit.

---

## AP-10: Forgetting `async move` when spawning

**Surface symptom**: "closure may outlive the current function, but it borrows ..." or "captured variable cannot escape `FnOnce` closure body".

**Bad**:

```rust
#[tokio::main]
async fn main() {
    let s = String::from("hi");
    tokio::spawn(async {
        println!("{s}"); // ERROR: borrows s, but the spawned future is 'static
    });
}
```

**Why it fails**: `tokio::spawn` requires the future to be `'static`. A bare `async { ... }` block borrows from the surrounding scope; that borrow is not `'static`.

**Fix**:

```rust
#[tokio::main]
async fn main() {
    let s = String::from("hi");
    tokio::spawn(async move {
        println!("{s}");
    });
}
```

If you need shared ownership across multiple spawned tasks, wrap in `Arc`.
