# rust-core-stdlib-overview : examples

Minimal working examples for every major `std` area. Each example compiles standalone on Rust 1.85 (edition 2024).

---

## Vec, HashMap, BTreeMap basics

```rust
use std::collections::{HashMap, BTreeMap};

fn main() {
    let mut v: Vec<i32> = Vec::new();
    v.push(1);
    v.extend([2, 3, 4]);
    assert_eq!(v.len(), 4);

    let mut hm: HashMap<&str, i32> = HashMap::new();
    hm.insert("alpha", 1);
    hm.insert("beta", 2);
    // Iteration order is intentionally randomised.

    let mut bm: BTreeMap<&str, i32> = BTreeMap::new();
    bm.insert("alpha", 1);
    bm.insert("beta", 2);
    // Iteration order is sorted by key.
    for (k, v) in &bm {
        println!("{k} = {v}");
    }
}
```

---

## VecDeque as a FIFO queue

```rust
use std::collections::VecDeque;

fn main() {
    let mut q: VecDeque<u32> = VecDeque::new();
    q.push_back(1);
    q.push_back(2);
    q.push_back(3);
    assert_eq!(q.pop_front(), Some(1));
    assert_eq!(q.pop_front(), Some(2));
}
```

---

## BinaryHeap (max-heap; use Reverse for min-heap)

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

fn main() {
    let mut max_heap: BinaryHeap<i32> = BinaryHeap::new();
    max_heap.extend([3, 1, 4, 1, 5, 9, 2, 6]);
    assert_eq!(max_heap.pop(), Some(9));

    let mut min_heap: BinaryHeap<Reverse<i32>> = BinaryHeap::new();
    for n in [3, 1, 4, 1, 5, 9, 2, 6] {
        min_heap.push(Reverse(n));
    }
    assert_eq!(min_heap.pop(), Some(Reverse(1)));
}
```

---

## Arc + Mutex shared counter across threads

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0u32));
    let mut handles = Vec::new();

    for _ in 0..10 {
        let c = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            let mut guard = c.lock().expect("poisoned");
            *guard += 1;
        }));
    }
    for h in handles {
        h.join().unwrap();
    }
    assert_eq!(*counter.lock().unwrap(), 10);
}
```

---

## Atomic counter (lock-free)

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::thread;

fn main() {
    let counter = Arc::new(AtomicUsize::new(0));
    let mut handles = Vec::new();
    for _ in 0..10 {
        let c = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            c.fetch_add(1, Ordering::Relaxed);
        }));
    }
    for h in handles {
        h.join().unwrap();
    }
    assert_eq!(counter.load(Ordering::Relaxed), 10);
}
```

---

## OnceLock and LazyLock for global initialization

```rust
use std::sync::{OnceLock, LazyLock};

// OnceLock: explicit init by some code path.
static CONFIG: OnceLock<String> = OnceLock::new();

fn config() -> &'static str {
    CONFIG.get_or_init(|| {
        std::env::var("APP_CONFIG").unwrap_or_else(|_| "default".into())
    })
}

// LazyLock: closure runs on first access.
static GREETING: LazyLock<String> = LazyLock::new(|| {
    format!("Hello, {}", std::env::var("USER").unwrap_or_else(|_| "world".into()))
});

fn main() {
    println!("{}", config());
    println!("{}", *GREETING);
}
```

---

## File I/O with BufReader

```rust
use std::fs::File;
use std::io::{self, BufRead, BufReader, Write, BufWriter};

fn main() -> io::Result<()> {
    let f = File::open("/etc/hostname")?;
    let reader = BufReader::new(f);
    for line in reader.lines() {
        let line = line?;
        println!("{line}");
    }

    let out = File::create("/tmp/out.txt")?;
    let mut writer = BufWriter::new(out);
    writeln!(writer, "wrote line")?;
    writer.flush()?; // flush explicitly to surface errors

    Ok(())
}
```

---

## fs convenience helpers

```rust
use std::fs;
use std::io;

fn main() -> io::Result<()> {
    let contents = fs::read_to_string("/tmp/out.txt")?;
    println!("{contents}");

    fs::write("/tmp/copy.txt", contents.as_bytes())?;
    fs::copy("/tmp/copy.txt", "/tmp/copy2.txt")?;
    fs::remove_file("/tmp/copy2.txt")?;

    fs::create_dir_all("/tmp/nested/dir")?;
    for entry in fs::read_dir("/tmp")? {
        let entry = entry?;
        println!("{}", entry.path().display());
    }
    Ok(())
}
```

---

## Path manipulation (always borrow as &Path)

```rust
use std::path::{Path, PathBuf};

fn extension_of(p: &Path) -> Option<&str> {
    p.extension().and_then(|os| os.to_str())
}

fn main() {
    let p = PathBuf::from("/var/log/syslog.1.gz");
    assert_eq!(extension_of(&p), Some("gz"));
    assert_eq!(p.file_stem().and_then(|s| s.to_str()), Some("syslog.1"));

    let joined = Path::new("/etc").join("hosts");
    assert_eq!(joined, PathBuf::from("/etc/hosts"));
}
```

---

## Subprocess with Command

```rust
use std::process::{Command, Stdio};

fn main() -> std::io::Result<()> {
    let output = Command::new("echo")
        .arg("hello world")
        .stdout(Stdio::piped())
        .output()?;

    assert!(output.status.success());
    let s = String::from_utf8_lossy(&output.stdout);
    assert_eq!(s.trim(), "hello world");
    Ok(())
}
```

---

## Scoped threads (since 1.63) borrowing stack data

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3, 4];

    let sum = thread::scope(|s| {
        let h1 = s.spawn(|| data[..2].iter().sum::<i32>());
        let h2 = s.spawn(|| data[2..].iter().sum::<i32>());
        h1.join().unwrap() + h2.join().unwrap()
    });

    assert_eq!(sum, 10);
}
```

The closures borrow `data` directly. No `Arc` needed because all scoped threads complete before `scope` returns.

---

## Timing with Instant (NEVER use SystemTime for elapsed)

```rust
use std::time::{Duration, Instant};
use std::thread;

fn main() {
    let start = Instant::now();
    thread::sleep(Duration::from_millis(50));
    let elapsed = start.elapsed();
    println!("elapsed: {} ms", elapsed.as_millis());
    assert!(elapsed >= Duration::from_millis(50));
}
```

---

## env::args and env::var

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    println!("argv: {:?}", args);

    match env::var("PATH") {
        Ok(p) => println!("PATH = {p}"),
        Err(e) => eprintln!("no PATH: {e}"),
    }

    println!("cwd = {}", env::current_dir().unwrap().display());
}
```

---

## CString for FFI

```rust
use std::ffi::CString;
use std::os::raw::c_char;

extern "C" {
    fn strlen(s: *const c_char) -> usize;
}

fn main() {
    let cs = CString::new("hello").expect("no interior NUL");
    let n = unsafe { strlen(cs.as_ptr()) };
    assert_eq!(n, 5);
}
```

---

## mpsc channel between threads

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    for i in 0..4 {
        let tx = tx.clone();
        thread::spawn(move || {
            tx.send(i * i).unwrap();
        });
    }
    drop(tx); // close the original so the receiver sees end-of-stream

    let mut received: Vec<i32> = rx.iter().collect();
    received.sort();
    assert_eq!(received, vec![0, 1, 4, 9]);
}
```

---

## RwLock (read-heavy)

```rust
use std::sync::{Arc, RwLock};
use std::thread;

fn main() {
    let cache = Arc::new(RwLock::new(vec![1, 2, 3]));

    let readers: Vec<_> = (0..4).map(|_| {
        let c = Arc::clone(&cache);
        thread::spawn(move || {
            let guard = c.read().unwrap();
            guard.iter().sum::<i32>()
        })
    }).collect();

    {
        let mut w = cache.write().unwrap();
        w.push(4);
    }

    for r in readers {
        let _ = r.join();
    }
}
```

---

## no_std + alloc smoke test (library crate)

```rust
// src/lib.rs of a no_std crate
#![no_std]
extern crate alloc;

use alloc::vec::Vec;
use alloc::string::String;

pub fn build_greeting(name: &str) -> String {
    let mut buf = String::new();
    buf.push_str("Hello, ");
    buf.push_str(name);
    buf
}

pub fn squares(n: usize) -> Vec<u64> {
    (0..n as u64).map(|i| i * i).collect()
}
```

This crate compiles without `std`. It cannot use `HashMap` (use `hashbrown` directly for that), `std::fs`, threads, or stdout.
