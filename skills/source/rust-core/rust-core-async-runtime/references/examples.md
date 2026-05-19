# Examples : rust-core-async-runtime

Minimal working code that demonstrates the conceptual async model. All snippets target Rust 1.85+ edition 2024 and were checked against the live std and tokio documentation on 2026-05-19. Skill-level mechanics (`async fn` syntax, the `.await` operator) live in [[rust-syntax-async-await]]; full tokio patterns in [[rust-impl-async-tokio]].

---

## Example 1 : a future that completes immediately

A hand-written `Future` that always returns `Ready` on the first poll. Demonstrates the `Poll` enum and the `Pin<&mut Self>` receiver.

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

struct AlwaysReady(i32);

impl Future for AlwaysReady {
    type Output = i32;

    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<Self::Output> {
        Poll::Ready(self.0)
    }
}

#[tokio::main]
async fn main() {
    let value = AlwaysReady(42).await;
    assert_eq!(value, 42);
}
```

Notes :

- No waker is registered because the future never returns `Pending`.
- `tokio::main` only requires the `rt` + `macros` features for a single-thread setup; the multi-thread default also needs `rt-multi-thread`.

---

## Example 2 : a future that yields once and then completes

Demonstrates the `Pending` -> wake -> `Ready` cycle. The future schedules its own waker so the runtime polls it again.

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

struct YieldOnce {
    yielded: bool,
}

impl Future for YieldOnce {
    type Output = ();

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        if self.yielded {
            Poll::Ready(())
        } else {
            self.yielded = true;
            cx.waker().wake_by_ref();   // request another poll
            Poll::Pending
        }
    }
}

#[tokio::main(flavor = "current_thread")]
async fn main() {
    YieldOnce { yielded: false }.await;
    println!("woken and resumed");
}
```

Notes :

- ALWAYS call `wake_by_ref()` (or store the waker for later wake) BEFORE returning `Pending`. NEVER return `Pending` without registering a waker; the future would never be polled again.
- `tokio::task::yield_now()` is the production equivalent of this pattern.

---

## Example 3 : tokio multi-thread runtime, basic spawn

Default tokio setup. Shows the multi-thread runtime and the `Send + 'static` bound on spawned tasks.

```rust
#[tokio::main]
async fn main() {
    let handles: Vec<_> = (0..4)
        .map(|i| {
            tokio::spawn(async move {
                tokio::time::sleep(std::time::Duration::from_millis(10)).await;
                i * 2
            })
        })
        .collect();

    let mut total = 0;
    for h in handles {
        total += h.await.expect("task panicked");
    }
    assert_eq!(total, 0 + 2 + 4 + 6);
}
```

Notes :

- Each closure must be `Send + 'static` because the multi-thread runtime can move the task between worker threads.
- `JoinHandle::await` yields `Result<T, JoinError>`; the `Err` arm fires on panic or abort.

---

## Example 4 : current-thread runtime for `!Send` data

When you must hold `Rc` / `RefCell` across `.await`, switch to the current-thread runtime so that the `Send` bound is dropped.

```rust
use std::cell::RefCell;
use std::rc::Rc;

#[tokio::main(flavor = "current_thread")]
async fn main() {
    let counter = Rc::new(RefCell::new(0_u32));

    let local = tokio::task::LocalSet::new();
    local.run_until(async {
        let c1 = counter.clone();
        let c2 = counter.clone();
        let t1 = tokio::task::spawn_local(async move {
            *c1.borrow_mut() += 1;
            tokio::task::yield_now().await;
            *c1.borrow_mut() += 1;
        });
        let t2 = tokio::task::spawn_local(async move {
            *c2.borrow_mut() += 10;
        });
        let _ = tokio::join!(t1, t2);
    }).await;

    assert_eq!(*counter.borrow(), 12);
}
```

Notes :

- `spawn_local` drops the `Send` bound but requires a `LocalSet` context.
- Even on the current-thread runtime, `RefCell` borrows that cross `.await` cause runtime panics if they overlap. Scope the `borrow_mut()` BEFORE the await.

---

## Example 5 : structured concurrency with `JoinSet`

`JoinSet` owns its children; dropping it aborts every still-running task. This is the idiomatic structured-concurrency primitive in tokio.

```rust
use tokio::task::JoinSet;
use std::time::Duration;

#[tokio::main]
async fn main() {
    let mut set: JoinSet<u32> = JoinSet::new();

    for i in 0..5 {
        set.spawn(async move {
            tokio::time::sleep(Duration::from_millis(50 * (i as u64 + 1))).await;
            i
        });
    }

    let mut completed = Vec::new();
    while let Some(result) = set.join_next().await {
        completed.push(result.expect("task panicked or was cancelled"));
    }
    assert_eq!(completed.len(), 5);
}
```

Notes :

- `set.join_next()` yields tasks in completion order, not spawn order.
- If `main` panicked or returned mid-loop, the `JoinSet` would be dropped and all five tasks aborted; no detached zombies.

---

## Example 6 : `Box::pin` for storing futures by trait object

When the future type is not known statically (returning different futures from branches, holding a heterogeneous collection of futures), pin them via `Box::pin`.

```rust
use std::future::Future;
use std::pin::Pin;

fn future_by_flag(flag: bool) -> Pin<Box<dyn Future<Output = u32> + Send>> {
    if flag {
        Box::pin(async { 1 })
    } else {
        Box::pin(async {
            tokio::task::yield_now().await;
            2
        })
    }
}

#[tokio::main]
async fn main() {
    assert_eq!(future_by_flag(true).await, 1);
    assert_eq!(future_by_flag(false).await, 2);
}
```

Notes :

- `Box::pin` is the canonical way to type-erase a future behind `dyn Future`.
- The `+ Send` bound is required if the future will cross threads; drop it for current-thread-only use.

---

## Example 7 : the executor-from-runtime panic

`Runtime::block_on` cannot be called from inside an already-running runtime. This snippet shows the failure (commented out) and the fix.

```rust
#[tokio::main]
async fn main() {
    // BAD: panics with "Cannot start a runtime from within a runtime"
    // let rt = tokio::runtime::Runtime::new().unwrap();
    // let v = rt.block_on(async { 42 });

    // GOOD: just .await inside the already-running runtime
    let v = async { 42 }.await;
    assert_eq!(v, 42);

    // ALSO GOOD: if you must call sync code that calls block_on,
    // use spawn_blocking so the inner block_on runs on a fresh thread
    // with its own runtime handle.
    let v2 = tokio::task::spawn_blocking(|| {
        let rt = tokio::runtime::Runtime::new().unwrap();
        rt.block_on(async { 7 })
    })
    .await
    .unwrap();
    assert_eq!(v2, 7);
}
```

---

## Example 8 : smol minimalist runtime

For library or embedded-style use where tokio is too heavy. `smol::block_on` is the entry-point analog of `tokio::runtime::Runtime::block_on`.

```rust
fn main() {
    smol::block_on(async {
        let task = smol::spawn(async {
            smol::Timer::after(std::time::Duration::from_millis(10)).await;
            "done"
        });
        let result = task.await;
        assert_eq!(result, "done");
    });
}
```

Notes :

- `smol::spawn` returns a `smol::Task<T>`; dropping it cancels the task (unlike tokio's `JoinHandle` which detaches).
- `smol::block_on` runs a single-threaded executor on the calling thread.

---

## Example 9 : `noop` waker for testing futures without a runtime

Useful for unit-testing custom futures without standing up an executor.

```rust
use std::future::Future;
use std::pin::pin;
use std::task::{Context, Poll, Waker};

fn poll_once<F: Future>(fut: &mut F) -> Poll<F::Output>
where
    F: Unpin,
{
    let waker = Waker::noop();
    let mut cx = Context::from_waker(waker);
    Pin::new(fut).poll(&mut cx)
}

#[test]
fn ready_future_resolves_in_one_poll() {
    let mut fut = std::future::ready(7_u32);
    assert!(matches!(poll_once(&mut fut), Poll::Ready(7)));
}
```

Notes :

- `Waker::noop()` returns a `&'static Waker` that does nothing on wake. Stable since Rust 1.85.
- The `pin!` macro or `Pin::new` on an `Unpin` future are the two ways to obtain `Pin<&mut F>` without allocating.
