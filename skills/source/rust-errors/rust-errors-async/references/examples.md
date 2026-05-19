# rust-errors-async: examples reference

Complete failing-then-fixed programs for every async error class. Every example is minimal and compiles (the fixed version) on Rust 1.85+, edition 2024, with Tokio 1.x.

---

## Class 1: future is not Send

### MutexGuard held across .await

```rust
use std::sync::{Arc, Mutex};

async fn do_async_work() { tokio::time::sleep(std::time::Duration::from_millis(1)).await; }

// FAILS
async fn count_bad(data: Arc<Mutex<i32>>) {
    let guard = data.lock().unwrap();
    do_async_work().await;        // guard alive across await
    println!("{}", *guard);
}
// fn main() { tokio::spawn(count_bad(...)); } -> error: future cannot be sent
```

Compiler note shape:

```
note: future is not `Send` as this value is used across an await
  --> src/main.rs
   |  let guard = data.lock().unwrap();
   |      ----- has type `std::sync::MutexGuard<'_, i32>` which is not `Send`
   |  do_async_work().await;
   |                 ^^^^^^ await occurs here, with `guard` maybe used later
```

Fixed by scoping the guard:

```rust
use std::sync::{Arc, Mutex};
async fn do_async_work() { tokio::time::sleep(std::time::Duration::from_millis(1)).await; }

async fn count_good(data: Arc<Mutex<i32>>) {
    let value = {
        let guard = data.lock().unwrap();
        *guard
    };                            // guard dropped here
    do_async_work().await;        // nothing !Send crosses
    println!("{value}");
}
```

### Lock must span the await: tokio::sync::Mutex

```rust
use std::sync::Arc;
use tokio::sync::Mutex;

async fn do_async_work() { tokio::time::sleep(std::time::Duration::from_millis(1)).await; }

async fn count_async_mutex(data: Arc<Mutex<i32>>) {
    let mut guard = data.lock().await; // tokio guard is Send
    do_async_work().await;             // legal across await
    *guard += 1;
}
```

### Rc across await -> use Arc

```rust
use std::sync::Arc;
async fn do_async_work() { tokio::time::sleep(std::time::Duration::from_millis(1)).await; }

// FAILS: Rc is !Send
// async fn bad(v: std::rc::Rc<Vec<i32>>) { do_async_work().await; println!("{}", v.len()); }

// CORRECT
async fn good(v: Arc<Vec<i32>>) {
    do_async_work().await;
    println!("{}", v.len());
}
```

---

## Class 2: cannot move out of pinned / not Unpin

### Stack pin with std::pin::pin!

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

fn poll_once<F: Future>(mut f: Pin<&mut F>, cx: &mut Context<'_>) -> Poll<F::Output> {
    f.as_mut().poll(cx)
}

async fn run() {
    let fut = async { 42 };
    let mut fut = std::pin::pin!(fut); // pinned on the stack, no allocation
    let _ = fut.as_mut();              // Pin<&mut _> now available
    let result = fut.await;
    assert_eq!(result, 42);
}
```

### select! loop with tokio::pin!

```rust
use std::time::Duration;

async fn work() { tokio::time::sleep(Duration::from_millis(50)).await; }

async fn race_with_timeout() {
    let timeout = tokio::time::sleep(Duration::from_secs(1));
    tokio::pin!(timeout); // pin so &mut timeout can be reused each loop turn

    loop {
        tokio::select! {
            _ = &mut timeout => { println!("timed out"); break; }
            _ = work()       => { println!("work done");          }
        }
    }
}
```

### Box::pin when the future is stored or returned

```rust
use std::future::Future;
use std::pin::Pin;

// Returning a heterogeneous future as a trait object requires Box::pin.
fn make_future(flag: bool) -> Pin<Box<dyn Future<Output = i32> + Send>> {
    if flag {
        Box::pin(async { 1 })
    } else {
        Box::pin(async { tokio::time::sleep(std::time::Duration::from_millis(1)).await; 2 })
    }
}
```

---

## Class 3: lifetime errors inside async fn

```rust
async fn do_async_work() { tokio::time::sleep(std::time::Duration::from_millis(1)).await; }

// FAILS when the future outlives the borrow:
// async fn process(text: &str) -> usize { do_async_work().await; text.len() }
// let h = tokio::spawn(process(&local)); // `local` does not live long enough

// Fix A: owned argument -> future is 'static -> spawnable
async fn process_owned(text: String) -> usize {
    do_async_work().await;
    text.len()
}

// Fix C: finish the borrow before the first .await
async fn process_early(text: &str) -> usize {
    let len = text.len();      // borrow done here
    do_async_work().await;
    len
}

#[tokio::main]
async fn main() {
    let owned = String::from("hello");
    let h = tokio::spawn(process_owned(owned)); // OK: 'static future
    println!("{}", h.await.unwrap());

    let borrowed = String::from("world");
    println!("{}", process_early(&borrowed).await); // OK: awaited in scope
}
```

---

## Class 4: async fn in trait, static vs dyn

### Static dispatch: native AFIT, no crate

```rust
trait Fetch {
    async fn get(&self, url: &str) -> String;
}

struct Client;
impl Fetch for Client {
    async fn get(&self, url: &str) -> String {
        format!("body of {url}")
    }
}

// generic bound -> monomorphized, no boxing
async fn use_generic<F: Fetch>(f: &F) -> String {
    f.get("https://example.com").await
}
```

### dyn dispatch fails with native AFIT

```rust
// trait Fetch { async fn get(&self, url: &str) -> String; }
// let f: Box<dyn Fetch> = Box::new(Client); // ERROR: not object-safe
```

### dyn dispatch: #[async_trait]

```rust
#[async_trait::async_trait]
trait Fetch {
    async fn get(&self, url: &str) -> String;
}

struct Client;

#[async_trait::async_trait]
impl Fetch for Client {
    async fn get(&self, url: &str) -> String {
        format!("body of {url}")
    }
}

async fn use_dyn(f: &dyn Fetch) -> String { // object-safe now
    f.get("https://example.com").await
}
```

### dyn dispatch by hand, no crate

```rust
use std::future::Future;
use std::pin::Pin;

trait FetchManual {
    fn get<'a>(&'a self, url: &'a str)
        -> Pin<Box<dyn Future<Output = String> + Send + 'a>>;
}

struct Client;
impl FetchManual for Client {
    fn get<'a>(&'a self, url: &'a str)
        -> Pin<Box<dyn Future<Output = String> + Send + 'a>> {
        Box::pin(async move { format!("body of {url}") })
    }
}
```

---

## Class 5: blocking and nested runtimes

### Nested runtime panic and its fix

```rust
async fn work() -> i32 { 42 }

// PANICS at runtime: "Cannot start a runtime from within a runtime"
// #[tokio::main]
// async fn main() {
//     let rt = tokio::runtime::Runtime::new().unwrap();
//     rt.block_on(work());
// }

// CORRECT: already async, just await
#[tokio::main]
async fn main() {
    let value = work().await;
    println!("{value}");
}
```

### Bridge from sync code into the running runtime

```rust
async fn work() -> i32 { 42 }

// Called from synchronous code that is itself running inside a Tokio worker.
fn sync_bridge() -> i32 {
    let handle = tokio::runtime::Handle::current();
    tokio::task::block_in_place(|| handle.block_on(work()))
}
```

### Blocking call starves the executor

```rust
fn expensive_cpu_loop() -> u64 {
    (0..50_000_000u64).sum()
}

// BAD: blocks the worker, freezes every other task on it
// async fn bad() {
//     std::thread::sleep(std::time::Duration::from_secs(3));
//     let _ = expensive_cpu_loop();
// }

// CORRECT
async fn good() -> u64 {
    tokio::time::sleep(std::time::Duration::from_secs(3)).await; // yields
    tokio::task::spawn_blocking(expensive_cpu_loop).await.unwrap()
}
```
