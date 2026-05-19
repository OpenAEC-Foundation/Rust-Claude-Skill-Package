# Pattern matching examples

Copy-pasteable, end-to-end examples. Each one compiles on stable Rust 1.85+ on edition 2024.

---

## Example 1 : exhaustive `match` on a state machine

```rust
#[derive(Debug)]
enum Connection {
    Idle,
    Dialing { target: String },
    Connected { socket: u32 },
    Disconnected { reason: String },
}

fn describe(c: &Connection) -> String {
    match c {
        Connection::Idle                            => "idle".into(),
        Connection::Dialing { target }              => format!("dialing {target}"),
        Connection::Connected { socket }            => format!("connected via {socket}"),
        Connection::Disconnected { reason }         => format!("disconnected: {reason}"),
    }
}
```

The compiler verifies every variant is handled. Adding a new variant to `Connection` later forces this function to be updated — exactly the design goal of `match`.

---

## Example 2 : `let else` to flatten the happy path

```rust
fn get_user_email(id: u64, db: &Database) -> Result<String, AppError> {
    let Some(user) = db.find_user(id) else {
        return Err(AppError::NotFound);
    };

    let Some(email) = user.email else {
        return Err(AppError::Incomplete);
    };

    Ok(email)
}
```

No nested `match`, no rightward drift, every error short-circuits.

---

## Example 3 : `if let` chain (edition 2024, Rust 1.88+)

```rust
fn try_charge(order: &Order, user: &User) -> Result<(), Error> {
    if let Some(card) = &user.payment
        && card.is_valid()
        && let Ok(amount) = order.total()
        && amount > 0.0
    {
        charge_card(card, amount)?;
        return Ok(());
    }
    Err(Error::CannotCharge)
}
```

This replaces four levels of nested `if let` / `if` on pre-2024 editions.

---

## Example 4 : slice patterns with rest

```rust
fn summarize(values: &[i32]) -> String {
    match values {
        []                       => "empty".into(),
        [only]                   => format!("just {only}"),
        [first, last]            => format!("two: {first} and {last}"),
        [first, .., last]        => format!("first={first}, last={last}"),
    }
}

fn split_header(line: &[u8]) -> Option<(&[u8], &[u8])> {
    match line {
        [name @ .., b':', b' ', rest @ ..] if !name.is_empty() => Some((name, rest)),
        _ => None,
    }
}
```

`[head, tail @ ..]` binds `tail` as a sub-slice; `[.., last]` matches only the trailing element.

---

## Example 5 : destructure with `..` to ignore fields

```rust
#[derive(Debug)]
struct HttpResponse {
    status: u16,
    headers: Vec<(String, String)>,
    body: Vec<u8>,
    received_at: std::time::SystemTime,
}

fn is_ok(r: &HttpResponse) -> bool {
    let HttpResponse { status, .. } = r;
    (200..300).contains(status)
}
```

Without `..`, the compiler emits E0027 because `headers`, `body`, and `received_at` are unmentioned.

---

## Example 6 : or-patterns + guards

```rust
fn parse_command(s: &str) -> Action {
    match s.trim() {
        "q" | "quit" | "exit"      => Action::Quit,
        "h" | "help" | "?"         => Action::Help,
        cmd if cmd.starts_with('/') => Action::Slash(cmd[1..].to_string()),
        ""                         => Action::Empty,
        other                      => Action::Unknown(other.into()),
    }
}
```

The order matters : the guard arm runs only after the literal arms fail. Guards do not contribute to exhaustiveness, so the final `other` arm is required.

---

## Example 7 : `@` binding to capture + test

```rust
fn classify(score: u8) -> &'static str {
    match score {
        n @ 0..=39   => { log::debug!("fail: {n}"); "fail" }
        n @ 40..=59  => { log::debug!("pass: {n}"); "pass" }
        n @ 60..=79  => { log::debug!("good: {n}"); "good" }
        n @ 80..=100 => { log::debug!("excellent: {n}"); "excellent" }
        n            => { log::warn!("out of range: {n}"); "invalid" }
    }
}
```

`n @ range` lets the arm body use the actual matched value while the pattern enforces the range.

---

## Example 8 : `while let` on a non-iterator source

```rust
use std::collections::VecDeque;

fn drain_queue(queue: &mut VecDeque<Job>) {
    while let Some(job) = queue.pop_front() {
        job.run();
    }
}

use std::sync::mpsc::Receiver;

fn handle_messages(rx: Receiver<Msg>) {
    while let Ok(msg) = rx.recv() {
        process(msg);
    }
}
```

`VecDeque::pop_front` and `Receiver::recv` are not `Iterator`s — `while let` is the natural shape.

---

## Example 9 : nested destructure with reference

```rust
struct Position { x: f64, y: f64 }
struct Player { id: u64, pos: Position }

fn report(p: &Player) {
    let Player { id, pos: Position { x, y } } = p;
    println!("player {id} at ({x}, {y})");
}
```

Match ergonomics inserts `&` references automatically — `id`, `x`, and `y` are `&u64`, `&f64`, `&f64` respectively, with no explicit `ref` needed.

---

## Example 10 : range patterns including exclusive (Rust 1.80+)

```rust
fn http_status_class(code: u16) -> &'static str {
    match code {
        100..200 => "informational",       // exclusive: 100..=199
        200..300 => "success",
        300..400 => "redirect",
        400..500 => "client error",
        500..600 => "server error",
        _        => "unknown",
    }
}
```

Exclusive ranges in patterns make HTTP status classification, byte-range checks, and similar half-open intervals concise.

---

## Example 11 : omit `Err` arm on `Result<T, Infallible>` (Rust 1.82+)

```rust
use std::convert::Infallible;

fn force(r: Result<String, Infallible>) -> String {
    let Ok(value) = r;
    value
}
```

`Infallible` has no constructors, so the compiler considers `Err` impossible. Compiles on edition 2024 / Rust 1.82+ without an `Err` arm.

---

## Example 12 : `ref mut` to mutate without taking ownership

```rust
fn bump_first(v: &mut Vec<i32>) {
    match v.first_mut() {
        Some(ref mut first) => **first += 1,
        None                => {}
    }
}
```

Modern equivalent without explicit `ref mut` :

```rust
fn bump_first(v: &mut Vec<i32>) {
    if let Some(first) = v.first_mut() {
        *first += 1;
    }
}
```

Match ergonomics handles the binding mode; `ref mut` is rarely necessary in idiomatic code.
