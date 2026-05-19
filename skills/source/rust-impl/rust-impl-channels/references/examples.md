# Channel Examples

Working code for each pattern in this skill. All examples target Rust 1.85+, edition 2024, and Tokio 1.x.

---

## 1. std::sync::mpsc: thread fan-in

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel::<String>();

    for i in 0..4 {
        let tx = tx.clone();
        thread::spawn(move || {
            for j in 0..3 {
                tx.send(format!("worker {i} msg {j}")).unwrap();
                thread::sleep(Duration::from_millis(10));
            }
            // tx dropped here, the producer's clone closes its end.
        });
    }
    drop(tx); // CRITICAL: drop the original sender, otherwise recv never returns None.

    for msg in rx { // Receiver implements IntoIterator: ends when all senders dropped.
        println!("{msg}");
    }
}
```

## 2. std::sync::mpsc::sync_channel: bounded, blocking backpressure

```rust
use std::sync::mpsc::sync_channel;
use std::thread;

fn main() {
    let (tx, rx) = sync_channel::<u32>(2); // capacity 2, then send blocks

    let producer = thread::spawn(move || {
        for i in 0..10 {
            tx.send(i).unwrap(); // blocks the thread once 2 items are queued
            println!("produced {i}");
        }
    });

    let consumer = thread::spawn(move || {
        while let Ok(v) = rx.recv() {
            println!("  consumed {v}");
            std::thread::sleep(std::time::Duration::from_millis(50));
        }
    });

    producer.join().unwrap();
    consumer.join().unwrap();
}
```

---

## 3. tokio::sync::mpsc: bounded with backpressure

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel::<u32>(8);

    // Producer task
    let prod = tokio::spawn(async move {
        for i in 0..1000 {
            // Backpressure: this .await suspends when the buffer is full.
            if tx.send(i).await.is_err() {
                eprintln!("consumer is gone, stopping");
                break;
            }
        }
    });

    // Consumer task
    let cons = tokio::spawn(async move {
        while let Some(v) = rx.recv().await {
            if v % 100 == 0 {
                println!("consumed {v}");
            }
        }
    });

    prod.await.unwrap();
    cons.await.unwrap();
}
```

---

## 4. Actor with mpsc + oneshot (request / response)

The canonical pattern: a long-running task owns mutable state, all callers send commands plus a `oneshot::Sender` for the reply.

```rust
use tokio::sync::{mpsc, oneshot};

enum Command {
    Get { key: String, resp: oneshot::Sender<Option<String>> },
    Set { key: String, value: String, resp: oneshot::Sender<()> },
}

#[derive(Clone)]
struct StoreHandle {
    tx: mpsc::Sender<Command>,
}

impl StoreHandle {
    fn new() -> Self {
        let (tx, mut rx) = mpsc::channel::<Command>(64);
        tokio::spawn(async move {
            let mut store: std::collections::HashMap<String, String> = Default::default();
            while let Some(cmd) = rx.recv().await {
                match cmd {
                    Command::Get { key, resp } => {
                        let _ = resp.send(store.get(&key).cloned()); // ignore: caller may have given up
                    }
                    Command::Set { key, value, resp } => {
                        store.insert(key, value);
                        let _ = resp.send(());
                    }
                }
            }
        });
        Self { tx }
    }

    async fn get(&self, key: &str) -> Option<String> {
        let (resp_tx, resp_rx) = oneshot::channel();
        self.tx.send(Command::Get { key: key.into(), resp: resp_tx }).await.ok()?;
        resp_rx.await.ok().flatten()
    }

    async fn set(&self, key: &str, value: &str) {
        let (resp_tx, resp_rx) = oneshot::channel();
        if self.tx.send(Command::Set { key: key.into(), value: value.into(), resp: resp_tx })
            .await.is_ok() {
            let _ = resp_rx.await;
        }
    }
}

#[tokio::main]
async fn main() {
    let store = StoreHandle::new();
    store.set("a", "1").await;
    println!("{:?}", store.get("a").await);
}
```

ALWAYS use `let _ = resp.send(...)` for the reply: the requester may have timed out and dropped its `Receiver`; this is normal.

---

## 5. broadcast: pub/sub with Lagged handling

```rust
use tokio::sync::broadcast;

#[tokio::main]
async fn main() {
    let (tx, _rx0) = broadcast::channel::<u32>(8);

    for id in 0..3 {
        let mut rx = tx.subscribe();
        tokio::spawn(async move {
            loop {
                match rx.recv().await {
                    Ok(v) => println!("sub {id} got {v}"),
                    Err(broadcast::error::RecvError::Lagged(n)) => {
                        eprintln!("sub {id} lagged, missed {n}");
                        // Loop continues: next recv() returns the oldest still-buffered value.
                    }
                    Err(broadcast::error::RecvError::Closed) => break,
                }
            }
        });
    }

    for i in 0..100 {
        let _ = tx.send(i);
        if i % 10 == 0 {
            tokio::task::yield_now().await;
        }
    }
}
```

---

## 6. watch: latest config to many watchers

```rust
use tokio::sync::watch;

#[derive(Clone, Debug)]
struct Config {
    threshold: u32,
}

#[tokio::main]
async fn main() {
    let (tx, mut rx) = watch::channel(Config { threshold: 5 });

    // Multiple watchers.
    for id in 0..3 {
        let mut rx = rx.clone();
        tokio::spawn(async move {
            loop {
                if rx.changed().await.is_err() { break; }
                // Clone the value out, then drop the borrow before any further .await.
                let cfg = rx.borrow_and_update().clone();
                println!("watcher {id}: new threshold = {}", cfg.threshold);
            }
        });
    }

    // Initial value is "unread" once: changed() will resolve right away the first time.
    let _ = rx.changed().await;

    tx.send(Config { threshold: 10 }).unwrap();
    tx.send(Config { threshold: 20 }).unwrap();

    tokio::time::sleep(std::time::Duration::from_millis(50)).await;
}
```

NEVER hold `rx.borrow()` across `.await`. The pattern `let cfg = rx.borrow().clone();` is safe; `let g = rx.borrow(); some_future.await; g.field` is **not**.

---

## 7. send vs try_send: drop-on-full policy

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel::<u32>(4);

    // Producer that drops samples when consumer is slow.
    let prod = tokio::spawn(async move {
        for i in 0..1000 {
            match tx.try_send(i) {
                Ok(()) => {}
                Err(mpsc::error::TrySendError::Full(_v)) => {
                    // Drop the sample; record a metric.
                }
                Err(mpsc::error::TrySendError::Closed(_)) => break,
            }
        }
    });

    let cons = tokio::spawn(async move {
        while let Some(v) = rx.recv().await {
            tokio::time::sleep(std::time::Duration::from_millis(1)).await;
            if v % 100 == 0 { println!("got {v}"); }
        }
    });

    prod.await.unwrap();
    cons.await.unwrap();
}
```

---

## 8. Sender::reserve(): pre-reserve a slot

When sending requires expensive preparation, reserve the slot first so the prep is not wasted if the channel is closed.

```rust
use tokio::sync::mpsc;

async fn produce(tx: mpsc::Sender<Vec<u8>>) -> Result<(), mpsc::error::SendError<()>> {
    loop {
        let permit = tx.reserve().await?; // waits for capacity, fails if receiver gone
        let payload = expensive_build().await; // only build after the slot is ours
        permit.send(payload);                  // no error path: slot is guaranteed
    }
}

async fn expensive_build() -> Vec<u8> { vec![0u8; 1024] }
```

---

## 9. crossbeam-channel with select!

```rust
use crossbeam_channel::{bounded, select, RecvError};
use std::thread;
use std::time::Duration;

fn main() {
    let (tx1, rx1) = bounded::<u32>(4);
    let (tx2, rx2) = bounded::<&'static str>(4);

    thread::spawn(move || {
        for i in 0..5 {
            tx1.send(i).unwrap();
            thread::sleep(Duration::from_millis(20));
        }
    });
    thread::spawn(move || {
        for s in ["a", "b", "c"] {
            tx2.send(s).unwrap();
            thread::sleep(Duration::from_millis(30));
        }
    });

    for _ in 0..8 {
        select! {
            recv(rx1) -> msg => println!("rx1: {msg:?}"),
            recv(rx2) -> msg => println!("rx2: {msg:?}"),
            default(Duration::from_millis(100)) => {
                eprintln!("nothing in 100ms");
                break;
            }
        }
    }
    // Suppress unused warning if no error path tickled.
    let _ : Result<u32, RecvError> = rx1.try_recv().map_err(|_| RecvError);
}
```

---

## 10. flume: same channel from a thread and an async task

```rust
use std::thread;

#[tokio::main]
async fn main() {
    let (tx, rx) = flume::bounded::<u32>(16);

    // Sync producer running on its own OS thread.
    let tx_thread = tx.clone();
    thread::spawn(move || {
        for i in 0..50 {
            tx_thread.send(i).unwrap();
        }
    });

    // Async producer.
    let tx_async = tx.clone();
    tokio::spawn(async move {
        for i in 100..150 {
            tx_async.send_async(i).await.unwrap();
        }
    });
    drop(tx);

    // Async consumer.
    while let Ok(v) = rx.recv_async().await {
        println!("{v}");
    }
}
```

---

## 11. mpsc + select! across tokio channels

`tokio::select!` lets a task wait on multiple channel operations.

```rust
use tokio::sync::{mpsc, broadcast};

#[tokio::main]
async fn main() {
    let (cmd_tx, mut cmd_rx) = mpsc::channel::<&'static str>(8);
    let (ev_tx, mut ev_rx)   = broadcast::channel::<u32>(8);

    let cmd_tx2 = cmd_tx.clone();
    tokio::spawn(async move {
        cmd_tx2.send("shutdown").await.ok();
    });
    let ev_tx2 = ev_tx.clone();
    tokio::spawn(async move {
        ev_tx2.send(42).ok();
    });

    loop {
        tokio::select! {
            Some(cmd) = cmd_rx.recv() => {
                println!("cmd: {cmd}");
                if cmd == "shutdown" { break; }
            }
            ev = ev_rx.recv() => {
                match ev {
                    Ok(v)  => println!("event: {v}"),
                    Err(_) => {} // Lagged or Closed; handle as needed
                }
            }
        }
    }
}
```

ALWAYS use `tokio::select!` (not a `loop` of `try_recv`) when a task must wait on multiple sources. NEVER write a busy `loop { try_recv; try_recv; sleep }` in async code: it wastes CPU.
