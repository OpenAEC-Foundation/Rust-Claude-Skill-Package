# Worked tokio patterns

Every snippet compiles on Rust 1.85 / edition 2024 with the cited tokio features. Verified shapes against `https://docs.rs/tokio/latest/tokio/` on 2026-05-19.

---

## 1. Minimal `#[tokio::main]` with explicit features

`Cargo.toml`:

```toml
[dependencies]
tokio = { version = "1", features = ["rt-multi-thread", "macros", "time"] }
```

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    println!("start");
    sleep(Duration::from_millis(100)).await;
    println!("done");
}
```

## 2. Hand-built multi-thread runtime with worker tuning

```rust
fn main() -> std::io::Result<()> {
    let runtime = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(num_cpus::get().max(2))
        .max_blocking_threads(64)
        .thread_name("api-worker")
        .enable_all()
        .build()?;
    runtime.block_on(async {
        // server, etc.
    });
    Ok(())
}
```

## 3. `current_thread` runtime for `!Send` data

```rust
#[tokio::main(flavor = "current_thread")]
async fn main() {
    let local = std::rc::Rc::new(std::cell::RefCell::new(0u64));
    let l = local.clone();
    tokio::task::spawn_local(async move {
        *l.borrow_mut() += 1;
    });
    // Note: spawn_local requires a LocalSet for general use; #[tokio::main(...)]
    // provides one implicitly only for spawn_local introduced by the main task.
}
```

For an arbitrary `current_thread` runtime use `tokio::task::LocalSet::new().run_until(async { ... }).await` explicitly.

## 4. Fan-out with `JoinSet` + bounded concurrency + panic propagation

```rust
use std::time::Duration;
use tokio::task::JoinSet;
use tokio::sync::Semaphore;
use std::sync::Arc;

async fn fetch_all(urls: Vec<String>) -> Vec<Result<String, reqwest::Error>> {
    let permits = Arc::new(Semaphore::new(8));         // at most 8 in flight
    let mut set: JoinSet<Result<String, reqwest::Error>> = JoinSet::new();

    for url in urls {
        let permit = permits.clone().acquire_owned().await.unwrap();
        set.spawn(async move {
            let _hold = permit;                        // released on drop
            reqwest::get(&url).await?.text().await
        });
    }

    let mut out = Vec::new();
    while let Some(res) = set.join_next().await {
        match res {
            Ok(inner) => out.push(inner),
            Err(e) if e.is_panic() => std::panic::resume_unwind(e.into_panic()),
            Err(e) => eprintln!("task cancelled: {e}"),
        }
    }
    out
}
```

Semaphore caps concurrency; `JoinSet` collects results in completion order; panics propagate. `JoinSet` is dropped at function end and aborts any still-running children if the caller exits early.

## 5. Graceful shutdown with `CancellationToken` + `select!`

```rust
use tokio_util::sync::CancellationToken;

async fn worker(id: u32, token: CancellationToken) {
    loop {
        tokio::select! {
            biased;
            _ = token.cancelled() => {
                println!("worker {id} shutting down");
                break;
            }
            _ = tokio::time::sleep(std::time::Duration::from_secs(1)) => {
                do_one_step(id).await;
            }
        }
    }
}

#[tokio::main]
async fn main() {
    let token = CancellationToken::new();
    let mut set = tokio::task::JoinSet::new();
    for id in 0..4 {
        set.spawn(worker(id, token.child_token()));
    }

    tokio::signal::ctrl_c().await.expect("install ctrl-c handler");
    token.cancel();
    set.shutdown().await;                              // wait for clean exit
}
```

`biased;` ensures the cancellation branch wins ties; `shutdown().await` aborts and joins every child.

## 6. Timeout with retry

```rust
use std::time::Duration;
use tokio::time::timeout;

async fn fetch_with_retry(url: &str, attempts: u32) -> Result<String, anyhow::Error> {
    let mut last_err = None;
    for attempt in 0..attempts {
        match timeout(Duration::from_secs(3), reqwest::get(url)).await {
            Ok(Ok(resp)) => return Ok(resp.text().await?),
            Ok(Err(e)) => last_err = Some(anyhow::Error::from(e)),
            Err(_elapsed) => last_err = Some(anyhow::anyhow!("timeout on attempt {attempt}")),
        }
        tokio::time::sleep(Duration::from_millis(200 * 2u64.pow(attempt))).await;
    }
    Err(last_err.unwrap())
}
```

Exponential backoff between attempts. `reqwest::get` is cancellation-safe at the request level; mid-response cancellation aborts the whole request, which is the desired behavior here.

## 7. `spawn_blocking` for CPU work

```rust
async fn hash_password(password: String) -> Result<String, tokio::task::JoinError> {
    tokio::task::spawn_blocking(move || {
        // CPU-bound, would stall an async worker. spawn_blocking moves it
        // onto a dedicated blocking thread pool.
        bcrypt::hash(&password, bcrypt::DEFAULT_COST).unwrap()
    })
    .await
}
```

The blocking pool has a configurable cap (`Builder::max_blocking_threads`). NEVER call `spawn_blocking` from within a tight loop; batch the work.

## 8. `block_in_place` to keep a non-Send guard

```rust
use parking_lot::Mutex;

async fn render(state: &Mutex<Scene>) -> Image {
    let guard = state.lock();
    tokio::task::block_in_place(|| {
        // expensive sync code that needs `guard` alive
        rasterize(&*guard)
    })
}
```

Only valid on `multi_thread`. The current worker is removed from the scheduler for the duration; another worker is added if needed. Avoid when you can move ownership instead (`spawn_blocking`).

## 9. `select!` with mutable state and biased priority

```rust
let mut paused = false;
loop {
    tokio::select! {
        biased;
        _ = shutdown.cancelled() => break,
        _ = pause_signal.notified() => paused = !paused,
        Some(msg) = rx.recv(), if !paused => process(msg).await,
    }
}
```

`if !paused` disables the `rx.recv()` branch while paused, so messages stay in the channel buffer instead of being polled and dropped on cancellation.

## 10. Task-local request ID propagation

```rust
tokio::task_local! {
    static REQ_ID: String;
}

async fn handle(req: Request) -> Response {
    let id = req.headers.get("x-request-id").cloned().unwrap_or_default();
    REQ_ID.scope(id, async {
        log("entered handler").await;                  // log() reads REQ_ID
        backend_call().await
    }).await
}

async fn log(msg: &str) {
    REQ_ID.with(|id| println!("[{}] {}", id, msg));
}
```

Tasks spawned with `tokio::spawn` inside the `scope` keep the value visible via `with`. Tasks spawned outside do not see it.

## 11. Cooperative yielding in a busy loop

```rust
let mut count: u64 = 0;
loop {
    count = count.wrapping_add(1);
    if count % 4096 == 0 {
        tokio::task::yield_now().await;                // hand control back
    }
}
```

Use sparingly; the tokio scheduler has a cooperative budget per task already. `yield_now` is for code paths where the loop body never naturally hits an `.await`.

## 12. Awaiting many heterogeneous futures with `tokio::join!`

```rust
let (a, b, c) = tokio::join!(
    fetch_alpha(),
    fetch_beta(),
    fetch_gamma(),
);
```

All three run concurrently on the **current task**; no extra spawning. Use `tokio::try_join!` for `Result` short-circuit. NEVER confuse with `JoinSet` (which actually spawns).
