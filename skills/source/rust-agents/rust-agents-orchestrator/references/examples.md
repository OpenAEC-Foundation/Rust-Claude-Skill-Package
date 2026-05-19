# Orchestrator Examples: Routing and Gating

## Example 1: Route an ownership prompt

User: "Why does Rust say my `String` is used after I passed it to a function?"

- Signal: "used after", a move, no error code quoted.
- Route: [[rust-syntax-ownership]] for the move-semantics explanation.
- If the user then quotes `error[E0382]`, switch to [[rust-errors-borrow-checker]].

## Example 2: Route an async runtime question

User: "Should I use `tokio::spawn` or `spawn_blocking` for a CPU-heavy hash?"

- Signal: "tokio", "spawn_blocking", a concrete API choice.
- Route: [[rust-impl-async-tokio]] (tokio-specific).
- Do NOT load [[rust-core-async-runtime]]: the user wants the concrete answer, not the executor model.

## Example 3: Route an error-code prompt (NOT a syntax skill)

User: "I get `error[E0277]: the trait bound \`MyType: Display\` is not satisfied`."

- Signal: E0277, an explicit error code.
- Route: [[rust-errors-trait-bounds]].
- WRONG route: [[rust-syntax-traits]]. The user has an error, not a syntax question.

## Example 4: Ambiguous prompt, pick the narrowest

User: "How do I make an iterator that yields references into a struct I own?"

- Signal: "iterator", "yields references", lifetime-parameterised item.
- Narrowest match: [[rust-syntax-gats]] (LendingIterator pattern).
- Secondary: [[rust-syntax-iterators-closures]] for the `Iterator` trait basics.
- Load both, GAT skill first.

## Example 5: Full quality-checklist run

Task done: a small library crate with one `unsafe` block and a public error enum.

```
$ cargo fmt --all --check
# exits 0, no output. Item (c) PASS.

$ cargo clippy --all-targets --all-features -- -D warnings
warning: this `.unwrap()` on a `Result` ...
# Item (b) FAIL. Fix the unwrap, re-run.

$ cargo clippy --all-targets --all-features -- -D warnings
# exits 0. Item (b) PASS.

$ grep -rn --include='*.rs' -E '\.(unwrap|expect)\(' src/
# no output outside tests. Item (d) PASS.

$ grep -rn -B1 'unsafe {' src/lib.rs
src/lib.rs-41-    // SAFETY: ptr is non-null and points to an initialized T
src/lib.rs-42-    unsafe { &*ptr }
# SAFETY comment present. Item (g) PASS.

$ cargo test --all-targets --all-features && cargo test --doc
# all pass. Item (i) PASS.
```

## Example 6: Error-type contract check (item h)

A library MUST expose a concrete error type, not `anyhow::Error`.

```rust
// CORRECT: library error implements Error + Display
use thiserror::Error;

#[derive(Debug, Error)]
pub enum ConfigError {
    #[error("config file not found: {0}")]
    NotFound(String),
    #[error("invalid TOML: {0}")]
    Parse(#[from] toml::de::Error),
}

pub fn load(path: &str) -> Result<Config, ConfigError> { /* ... */ }
```

```rust
// WRONG: library leaks anyhow::Error in its public signature
pub fn load(path: &str) -> anyhow::Result<Config> { /* ... */ }
//                          ^^^^^^^^^^^^^ callers cannot match on variants
```

`anyhow` belongs in application `main.rs` and binaries. Libraries use `thiserror` or a hand-written enum. Route the user to [[rust-errors-thiserror-anyhow]] when this gate fails.

## Example 7: Async hygiene check (item e)

```rust
// WRONG: blocks the executor thread
async fn handler() {
    std::thread::sleep(std::time::Duration::from_secs(1)); // blocks
}

// WRONG: !Send guard held across .await, breaks tokio::spawn
async fn handler(m: &std::sync::Mutex<i32>) {
    let guard = m.lock().unwrap();
    do_async().await;          // guard is held across .await
    println!("{}", *guard);
}

// CORRECT: async sleep, lock dropped before .await
async fn handler(m: &tokio::sync::Mutex<i32>) {
    {
        let mut guard = m.lock().await;
        *guard += 1;
    }                          // guard dropped here
    tokio::time::sleep(std::time::Duration::from_secs(1)).await;
}
```

When this gate fails, route the user to [[rust-impl-async-tokio]] or [[rust-errors-async]].

## Example 8: Routing a multi-part task

User: "Build a CLI that parses a TOML config and runs async HTTP requests."

- "CLI", "parses args": [[rust-impl-clap-cli]].
- "TOML config": [[rust-impl-serde]].
- "async HTTP": [[rust-impl-async-tokio]].
- Error design across all three: [[rust-impl-error-handling]].
- Load all four. After implementation, run the full quality checklist.
