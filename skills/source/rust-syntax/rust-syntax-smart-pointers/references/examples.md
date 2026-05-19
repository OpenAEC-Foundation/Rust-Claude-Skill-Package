# Smart Pointers: Worked Examples

End-to-end snippets that compile against Rust 1.85+, edition 2024. Each example shows the intended composition and one common variation.

---

## 1. `Box<T>` for a recursive type

```rust
// A small singly-linked list. Box is required because List contains List.
enum List {
    Cons(i32, Box<List>),
    Nil,
}

fn main() {
    let l = List::Cons(1, Box::new(List::Cons(2, Box::new(List::Nil))));
    let mut cur = &l;
    while let List::Cons(v, next) = cur {
        println!("{v}");
        cur = next;
    }
}
```

Variation: use `Option<Box<T>>` instead of a `Cons`/`Nil` enum.

```rust
struct Node {
    value: i32,
    next: Option<Box<Node>>,
}
```

---

## 2. `Box<dyn Trait>` for owned trait objects

```rust
use std::error::Error;

fn boxed_error() -> Box<dyn Error + Send + Sync> {
    Box::new(std::io::Error::other("boom"))
}

fn boxed_closure() -> Box<dyn Fn(i32) -> i32 + Send + Sync> {
    Box::new(|x| x * 2)
}

fn main() {
    println!("{}", boxed_error());
    println!("{}", boxed_closure()(21));
}
```

---

## 3. `Box::leak` for a one-shot `'static` reference

```rust
fn install_config(json: String) -> &'static str {
    Box::leak(json.into_boxed_str())
}

fn main() {
    let cfg: &'static str = install_config(String::from(r#"{"port":8080}"#));
    println!("{cfg}");
}
```

Use sparingly. Each call genuinely leaks memory until process exit. Acceptable for one-time configuration; not for per-request work.

---

## 4. `Rc<T>` for shared read-only data, single thread

```rust
use std::rc::Rc;

fn main() {
    let shared: Rc<String> = Rc::new(String::from("hello"));
    let a = Rc::clone(&shared);
    let b = Rc::clone(&shared);
    println!("{} {} {} count={}", shared, a, b, Rc::strong_count(&shared));
}
```

`Rc::clone(&x)` is preferred over `x.clone()` to communicate "I am bumping a refcount, not deep-copying the value".

---

## 5. `Rc<RefCell<T>>`: shared + mutable, single thread

```rust
use std::rc::Rc;
use std::cell::RefCell;

fn main() {
    let shared = Rc::new(RefCell::new(vec![1, 2, 3]));
    let copy = Rc::clone(&shared);

    shared.borrow_mut().push(4);
    copy.borrow_mut().push(5);

    println!("{:?}", shared.borrow());      // [1, 2, 3, 4, 5]
}
```

Keep the `borrow_mut()` scopes short. Holding one across a function call that re-enters the same cell panics at runtime.

---

## 6. `Weak<T>` to break a parent <-> child cycle

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,
    children: RefCell<Vec<Rc<Node>>>,
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });

    let branch = Rc::new(Node {
        value: 5,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });

    *leaf.parent.borrow_mut() = Rc::downgrade(&branch);

    // Upgrade the weak ref to access the parent.
    let p = leaf.parent.borrow().upgrade().unwrap();
    println!("leaf parent value = {}", p.value);
}
```

The parent edge is `Weak`, the child edge is `Rc`. Drop order resolves cleanly when the root drops.

---

## 7. `Arc<T>` for shared read-only data across threads

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3, 4]);
    let handles: Vec<_> = (0..3).map(|i| {
        let d = Arc::clone(&data);
        thread::spawn(move || {
            println!("thread {i} sees {:?}", d);
        })
    }).collect();
    for h in handles { h.join().unwrap(); }
}
```

`Vec<i32>` is `Send + Sync`, so `Arc<Vec<i32>>: Send + Sync` and the move into each thread works.

---

## 8. `Arc<Mutex<T>>` for shared + mutable across threads

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0_u32));
    let handles: Vec<_> = (0..8).map(|_| {
        let c = Arc::clone(&counter);
        thread::spawn(move || {
            let mut g = c.lock().unwrap();
            *g += 1;
        })
    }).collect();
    for h in handles { h.join().unwrap(); }
    assert_eq!(*counter.lock().unwrap(), 8);
}
```

For a single counter, an `Arc<AtomicU32>` would be faster (next example).

---

## 9. `Arc<AtomicUsize>` when only a primitive is shared

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::thread;

fn main() {
    let counter = Arc::new(AtomicUsize::new(0));
    let handles: Vec<_> = (0..8).map(|_| {
        let c = Arc::clone(&counter);
        thread::spawn(move || {
            c.fetch_add(1, Ordering::Relaxed);
        })
    }).collect();
    for h in handles { h.join().unwrap(); }
    assert_eq!(counter.load(Ordering::Relaxed), 8);
}
```

No mutex, no guard, no risk of holding a lock across `.await`. Use this whenever the shared value is a single integer / bool / pointer.

---

## 10. `Cell<T>` for cheap interior mutability of `Copy` types

```rust
use std::cell::Cell;

struct Counter {
    n: Cell<u32>,                       // mutated through &self
}

impl Counter {
    fn new() -> Self { Self { n: Cell::new(0) } }
    fn bump(&self) { self.n.set(self.n.get() + 1); }
    fn read(&self) -> u32 { self.n.get() }
}

fn main() {
    let c = Counter::new();
    c.bump();
    c.bump();
    assert_eq!(c.read(), 2);
}
```

No runtime check. No lock. `Cell` is the right primitive when the value is `Copy` and you only need get/set.

---

## 11. `OnceLock<T>` for a thread-safe lazy global

```rust
use std::sync::OnceLock;

static CFG: OnceLock<String> = OnceLock::new();

fn config() -> &'static String {
    CFG.get_or_init(|| std::env::var("APP_CFG").unwrap_or_else(|_| "default".into()))
}

fn main() {
    println!("{}", config());
    println!("{}", config());           // closure NOT re-run
}
```

After the first call, subsequent reads are lock-free. Replaces the `lazy_static!` macro for this pattern.

---

## 12. `LazyLock<T>` for a deref-style static

```rust
use std::sync::LazyLock;

static GREETING: LazyLock<String> = LazyLock::new(|| {
    format!("hello, world ({})", std::env::consts::OS)
});

fn main() {
    println!("{}", *GREETING);
    println!("{}", GREETING.len());     // auto-deref through method calls
}
```

`LazyLock` is the cleanest replacement for `lazy_static!`. Use it whenever the static can be initialized from a closure and the call sites want a plain `&T`-style API.

---

## 13. `OnceCell<T>` (single thread) for memoization

```rust
use std::cell::OnceCell;

struct Expensive {
    cached: OnceCell<String>,
}

impl Expensive {
    fn new() -> Self { Self { cached: OnceCell::new() } }
    fn get(&self) -> &String {
        self.cached.get_or_init(|| {
            // simulate expensive work
            format!("computed-{}", 42)
        })
    }
}

fn main() {
    let e = Expensive::new();
    println!("{}", e.get());            // computes
    println!("{}", e.get());            // cached
}
```

---

## 14. `Pin<Box<T>>` for a self-referential future state (overview)

The deep dive lives in [[rust-syntax-async-await]]/references/pinning.md. The shape:

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

async fn fetch() -> u32 { 42 }

fn boxed_future() -> Pin<Box<dyn Future<Output = u32> + Send>> {
    Box::pin(fetch())
}

fn poll_once(mut fut: Pin<Box<dyn Future<Output = u32>>>, cx: &mut Context<'_>) -> Poll<u32> {
    fut.as_mut().poll(cx)
}
```

`Box::pin(expr)` is the shorthand for `Pin<Box<T>>` and works because `Box<T>` plus pin guarantees together let the compiler trust the address.

---

## 15. `Arc<RwLock<T>>` when reads dominate

```rust
use std::sync::{Arc, RwLock};
use std::thread;

fn main() {
    let data = Arc::new(RwLock::new(vec![1_u32, 2, 3]));

    // Many readers
    let readers: Vec<_> = (0..4).map(|_| {
        let d = Arc::clone(&data);
        thread::spawn(move || {
            let g = d.read().unwrap();
            println!("read: {:?}", *g);
        })
    }).collect();

    // One writer
    {
        let d = Arc::clone(&data);
        thread::spawn(move || {
            let mut g = d.write().unwrap();
            g.push(4);
        }).join().unwrap();
    }

    for r in readers { r.join().unwrap(); }
}
```

`RwLock` allows many concurrent readers OR one writer. Beware: writer starvation is possible under heavy read load; benchmark before assuming it beats `Mutex`.

---

## 16. Composing `Arc<OnceLock<T>>` for sharable lazy init

```rust
use std::sync::{Arc, OnceLock};

fn main() {
    let cell: Arc<OnceLock<String>> = Arc::new(OnceLock::new());
    let c2 = Arc::clone(&cell);

    std::thread::spawn(move || {
        let _ = c2.set("from worker".to_string());
    }).join().unwrap();

    println!("{}", cell.get().unwrap());
}
```

Useful when the OnceLock is owned at runtime rather than as a `static`.
