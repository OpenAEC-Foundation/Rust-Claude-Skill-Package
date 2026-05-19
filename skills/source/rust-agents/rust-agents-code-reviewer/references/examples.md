# Code Reviewer Examples: Before and After

Each example is a finding a reviewer should raise, paired with the fix. File and line markers are illustrative.

## Naming Pass

### Wrong casing on a type and a constant

```rust
// BEFORE  (review finding: style)
struct http_client { ... }          // type must be UpperCamelCase
const maxRetries: u32 = 3;           // const must be SCREAMING_SNAKE_CASE
fn ParseLine(s: &str) -> Line { ... } // fn must be snake_case
```

```rust
// AFTER
struct HttpClient { ... }
const MAX_RETRIES: u32 = 3;
fn parse_line(s: &str) -> Line { ... }
```

### Acronym written in all caps

```rust
// BEFORE  (review finding: style; clippy::upper_case_acronyms)
struct UUIDPool { ... }
struct HTTPRequest { ... }
```

```rust
// AFTER  (acronyms count as one word in UpperCamelCase)
struct UuidPool { ... }
struct HttpRequest { ... }
```

### Getter with a `get_` prefix

```rust
// BEFORE  (review finding: style, not idiomatic)
impl Config {
    fn get_timeout(&self) -> Duration { self.timeout }
}
```

```rust
// AFTER  (no get_ prefix; the field name is the method name)
impl Config {
    fn timeout(&self) -> Duration { self.timeout }
}
```

### Wrong conversion prefix

```rust
// BEFORE  (review finding: style; to_ implies a cheap-or-expensive copy,
//          but this consumes self, so it must be into_)
impl Buffer {
    fn to_vec(self) -> Vec<u8> { self.inner }   // consumes self
}
```

```rust
// AFTER
impl Buffer {
    fn into_vec(self) -> Vec<u8> { self.inner } // owned -> owned, consuming
}
```

## Error-Handling Pass

### Unjustified unwrap on fallible input

```rust
// BEFORE  (review finding: BLOCK; parse can fail on any user input)
fn read_port(raw: &str) -> u16 {
    raw.parse().unwrap()
}
```

```rust
// AFTER  (return Result, propagate with ?)
fn read_port(raw: &str) -> Result<u16, std::num::ParseIntError> {
    let port = raw.parse()?;
    Ok(port)
}
```

### Provably-infallible unwrap, but no comment

```rust
// BEFORE  (review finding: REQUEST a justifying comment + .expect)
let first = nonempty_vec.first().unwrap();
```

```rust
// AFTER  (the invariant is stated; .expect carries it into the panic message)
// nonempty_vec is built from a slice asserted nonempty by the caller
let first = nonempty_vec
    .first()
    .expect("nonempty_vec invariant: caller guarantees at least one element");
```

### Manual match where `?` is idiomatic

```rust
// BEFORE  (review finding: complexity; clippy::question_mark)
let data = match read_file(path) {
    Ok(d) => d,
    Err(e) => return Err(e),
};
```

```rust
// AFTER
let data = read_file(path)?;
```

## Async Pass

### Blocking sleep in an async fn

```rust
// BEFORE  (review finding: BLOCK; stalls the runtime worker for all tasks)
async fn poll_once() {
    std::thread::sleep(Duration::from_millis(500));
    fetch().await;
}
```

```rust
// AFTER  (a runtime-aware sleep yields the worker to other tasks)
async fn poll_once() {
    tokio::time::sleep(Duration::from_millis(500)).await;
    fetch().await;
}
```

### Lock guard held across an `.await`

```rust
// BEFORE  (review finding: BLOCK; the std MutexGuard is !Send, risks deadlock,
//          and a spawned task with this pattern will not compile)
let guard = state.lock().unwrap();
let value = remote_lookup(guard.key).await;   // guard still alive across await
guard.record(value);
```

```rust
// AFTER  (extract what is needed, drop the guard before awaiting)
let key = {
    let guard = state.lock().unwrap();
    guard.key.clone()
};                                            // guard dropped here
let value = remote_lookup(key).await;
state.lock().unwrap().record(value);
```

### CPU-bound work on the async executor

```rust
// BEFORE  (review finding: BLOCK; hashing a large buffer blocks the worker)
async fn checksum(buf: Vec<u8>) -> u64 {
    expensive_hash(&buf)            // pure CPU, seconds long
}
```

```rust
// AFTER  (offload to the blocking pool)
async fn checksum(buf: Vec<u8>) -> u64 {
    tokio::task::spawn_blocking(move || expensive_hash(&buf))
        .await
        .expect("hash task is panic-free")
}
```

## Memory Pass

### Arc<Mutex> around a single counter

```rust
// BEFORE  (review finding: perf/idiom; Mutex serialises every read)
let count = Arc::new(Mutex::new(0_usize));
*count.lock().unwrap() += 1;
```

```rust
// AFTER  (an atomic is lock-free and fits a single integer)
use std::sync::atomic::{AtomicUsize, Ordering};
let count = Arc::new(AtomicUsize::new(0));
count.fetch_add(1, Ordering::Relaxed);
```

### Mutex where the load is read-heavy

```rust
// BEFORE  (review finding: perf; readers block each other under Mutex)
let table = Arc::new(Mutex::new(HashMap::new()));
let v = table.lock().unwrap().get(&k).copied();   // read path
```

```rust
// AFTER  (RwLock lets concurrent readers proceed)
let table = Arc::new(RwLock::new(HashMap::new()));
let v = table.read().unwrap().get(&k).copied();
```

### `.clone()` on a Copy type

```rust
// BEFORE  (review finding: complexity; clippy::clone_on_copy)
let n: u32 = source.clone();
```

```rust
// AFTER  (u32 is Copy; the clone is pure noise)
let n: u32 = source;
```

## Suppression Pass

### `#[allow]` with no reason

```rust
// BEFORE  (review finding: REQUEST a reason; a future reader cannot judge it)
#[allow(clippy::too_many_arguments)]
fn build(a: A, b: B, c: C, d: D, e: E, f: F, g: G, h: H) { ... }
```

```rust
// AFTER  (use #[expect] with a reason; it warns if the lint stops firing)
#[expect(
    clippy::too_many_arguments,
    reason = "constructor split into a builder is tracked in issue #214"
)]
fn build(a: A, b: B, c: C, d: D, e: E, f: F, g: G, h: H) { ... }
```

### Crate-wide blanket allow

```rust
// BEFORE  (review finding: BLOCK; this silences correctness bugs too)
#![allow(clippy::all)]
```

```rust
// AFTER  (suppress only the specific lint, at the narrowest scope, with a reason)
// removed the crate-wide allow; the one real exception is annotated inline:
#[expect(clippy::needless_range_loop, reason = "index is reused for the parallel slice")]
for i in 0..len { ... }
```
