# Channel Methods Reference

Complete signatures of every channel API surface this skill covers. Each section maps to one channel type. All signatures verified against the official docs listed in `SKILL.md`.

---

## std::sync::mpsc

Defined in `std::sync::mpsc` (re-exports `Sender`, `Receiver`, `SyncSender`, error types).

### Constructors

```rust
pub fn channel<T>() -> (Sender<T>, Receiver<T>);

pub fn sync_channel<T>(bound: usize) -> (SyncSender<T>, Receiver<T>);
```

- `channel()` is unbounded; `send` never blocks.
- `sync_channel(0)` is a rendezvous channel: `send` blocks until a matching `recv` is in progress.
- `sync_channel(n)` reserves capacity for `n` queued values, then blocks `send`.

### Sender<T> (unbounded)

```rust
impl<T> Sender<T> {
    pub fn send(&self, t: T) -> Result<(), SendError<T>>;
}

impl<T> Clone for Sender<T>;     // multi-producer
impl<T: Send> Send for Sender<T>;
```

`send` is non-blocking and returns `Err(SendError(t))` only when the `Receiver` is dropped (channel closed).

### SyncSender<T> (bounded)

```rust
impl<T> SyncSender<T> {
    pub fn send(&self, t: T) -> Result<(), SendError<T>>;
    pub fn try_send(&self, t: T) -> Result<(), TrySendError<T>>;
}
```

- `send` blocks the **thread** until a slot is free.
- `try_send` returns `TrySendError::Full(t)` (no slot) or `TrySendError::Disconnected(t)` (receiver dropped).

### Receiver<T>

```rust
impl<T> Receiver<T> {
    pub fn recv(&self) -> Result<T, RecvError>;
    pub fn try_recv(&self) -> Result<T, TryRecvError>;
    pub fn recv_timeout(&self, timeout: Duration) -> Result<T, RecvTimeoutError>;
    pub fn iter(&self) -> Iter<'_, T>;
    pub fn try_iter(&self) -> TryIter<'_, T>;
    pub fn into_iter(self) -> IntoIter<T>;
}
```

`Receiver` is `Send` but **not** `Clone`: only one consumer.

### Error types

```rust
pub struct SendError<T>(pub T);
pub enum TrySendError<T> { Full(T), Disconnected(T) }
pub struct RecvError;
pub enum TryRecvError { Empty, Disconnected }
pub enum RecvTimeoutError { Timeout, Disconnected }
```

---

## tokio::sync::mpsc

Two flavours: bounded `channel(buffer)` and `unbounded_channel()`.

### Constructors

```rust
pub fn channel<T>(buffer: usize) -> (Sender<T>, Receiver<T>);
pub fn unbounded_channel<T>() -> (UnboundedSender<T>, UnboundedReceiver<T>);
```

### Sender<T> (bounded)

```rust
impl<T> Sender<T> {
    pub async fn send(&self, value: T) -> Result<(), SendError<T>>;
    pub fn try_send(&self, message: T) -> Result<(), TrySendError<T>>;
    pub async fn send_timeout(&self, value: T, timeout: Duration)
        -> Result<(), SendTimeoutError<T>>;
    pub fn blocking_send(&self, value: T) -> Result<(), SendError<T>>;
    pub async fn reserve(&self) -> Result<Permit<'_, T>, SendError<()>>;
    pub async fn reserve_owned(self) -> Result<OwnedPermit<T>, SendError<()>>;
    pub fn try_reserve(&self) -> Result<Permit<'_, T>, TrySendError<()>>;
    pub fn capacity(&self) -> usize;
    pub fn max_capacity(&self) -> usize;
    pub async fn closed(&self);
    pub fn is_closed(&self) -> bool;
    pub fn same_channel(&self, other: &Sender<T>) -> bool;
}

impl<T> Clone for Sender<T>;
```

`blocking_send` is intended for non-async producer threads sending into an async consumer; it MUST NOT be called from inside the runtime.

### Receiver<T> (bounded)

```rust
impl<T> Receiver<T> {
    pub async fn recv(&mut self) -> Option<T>;
    pub fn try_recv(&mut self) -> Result<T, TryRecvError>;
    pub fn blocking_recv(&mut self) -> Option<T>;
    pub fn close(&mut self);
    pub fn is_closed(&self) -> bool;
    pub fn is_empty(&self) -> bool;
    pub fn len(&self) -> usize;
    pub fn poll_recv(&mut self, cx: &mut Context<'_>) -> Poll<Option<T>>;
    pub async fn recv_many(&mut self, buffer: &mut Vec<T>, limit: usize) -> usize;
}
```

`recv` returns `None` only when **every** `Sender` has been dropped.

### UnboundedSender<T> / UnboundedReceiver<T>

```rust
impl<T> UnboundedSender<T> {
    pub fn send(&self, message: T) -> Result<(), SendError<T>>;  // synchronous
    pub async fn closed(&self);
    pub fn is_closed(&self) -> bool;
    pub fn same_channel(&self, other: &Self) -> bool;
}

impl<T> UnboundedReceiver<T> {
    pub async fn recv(&mut self) -> Option<T>;
    pub fn try_recv(&mut self) -> Result<T, TryRecvError>;
    // ... mirrors bounded Receiver
}
```

Unbounded `send` is synchronous (no `.await`): there is no capacity to wait for.

### Error types

```rust
pub struct SendError<T>(pub T);
pub enum TrySendError<T> { Full(T), Closed(T) }
pub enum SendTimeoutError<T> { Timeout(T), Closed(T) }
pub enum TryRecvError { Empty, Disconnected }
```

### Permit<'_, T>

```rust
impl<'a, T> Permit<'a, T> {
    pub fn send(self, value: T);  // consumes; no error path: slot already reserved
}
```

`reserve()` is the cheap way to atomically guarantee a slot before doing the work of building the message.

---

## tokio::sync::oneshot

### Constructor

```rust
pub fn channel<T>() -> (Sender<T>, Receiver<T>);
```

### Sender<T>

```rust
impl<T> Sender<T> {
    pub fn send(self, t: T) -> Result<(), T>;   // consumes self
    pub async fn closed(&mut self);
    pub fn is_closed(&self) -> bool;
    pub fn poll_closed(&mut self, cx: &mut Context<'_>) -> Poll<()>;
}
```

- `send` is synchronous, takes `self` (one-shot), returns the value back on `Err`.
- `Err(t)` means the `Receiver` is already dropped (the requester gave up).

### Receiver<T>

```rust
impl<T> Receiver<T> {
    pub fn try_recv(&mut self) -> Result<T, TryRecvError>;
    pub fn close(&mut self);
}

impl<T> Future for Receiver<T> {
    type Output = Result<T, RecvError>;
}
```

- `Receiver` is itself the `Future`; await it directly: `let v = rx.await?;`.
- `RecvError` means the `Sender` was dropped without sending.

### Error types

```rust
pub struct RecvError;                  // sender dropped, never sent
pub enum TryRecvError { Empty, Closed }
```

---

## tokio::sync::broadcast

### Constructor

```rust
pub fn channel<T: Clone>(capacity: usize) -> (Sender<T>, Receiver<T>);
```

`T: Clone` is required because every receiver gets a clone.

### Sender<T>

```rust
impl<T: Clone> Sender<T> {
    pub fn send(&self, value: T) -> Result<usize, SendError<T>>;   // sync, returns subscriber count
    pub fn subscribe(&self) -> Receiver<T>;
    pub fn receiver_count(&self) -> usize;
    pub fn len(&self) -> usize;
    pub fn is_empty(&self) -> bool;
    pub fn same_channel(&self, other: &Self) -> bool;
}

impl<T> Clone for Sender<T>;
```

`send` is synchronous: when the ring buffer is full the oldest value is dropped (which is what causes `Lagged` on slow receivers). `SendError<T>` only when **all** receivers are dropped.

### Receiver<T>

```rust
impl<T: Clone> Receiver<T> {
    pub async fn recv(&mut self) -> Result<T, RecvError>;
    pub fn try_recv(&mut self) -> Result<T, TryRecvError>;
    pub fn resubscribe(&self) -> Receiver<T>;
    pub fn len(&self) -> usize;
    pub fn is_empty(&self) -> bool;
    pub fn same_channel(&self, other: &Self) -> bool;
    pub fn sender_strong_count(&self) -> usize;
    pub fn sender_weak_count(&self) -> usize;
}
```

### Error types

```rust
pub struct SendError<T>(pub T);

pub mod error {
    pub enum RecvError { Closed, Lagged(u64) }
    pub enum TryRecvError { Empty, Closed, Lagged(u64) }
}
```

`Lagged(n)` reports the number of messages the receiver missed since its last successful `recv`; the next `recv` returns the oldest still-buffered message.

---

## tokio::sync::watch

### Constructor

```rust
pub fn channel<T>(init: T) -> (Sender<T>, Receiver<T>);
```

### Sender<T>

```rust
impl<T> Sender<T> {
    pub fn send(&self, value: T) -> Result<(), SendError<T>>;
    pub fn send_modify<F: FnOnce(&mut T)>(&self, modify: F);
    pub fn send_if_modified<F: FnOnce(&mut T) -> bool>(&self, modify: F) -> bool;
    pub fn send_replace(&self, value: T) -> T;          // returns previous
    pub fn subscribe(&self) -> Receiver<T>;
    pub fn receiver_count(&self) -> usize;
    pub fn borrow(&self) -> Ref<'_, T>;
    pub async fn closed(&self);
    pub fn is_closed(&self) -> bool;
    pub fn same_channel(&self, other: &Self) -> bool;
}
```

### Receiver<T>

```rust
impl<T> Receiver<T> {
    pub async fn changed(&mut self) -> Result<(), RecvError>;
    pub fn borrow(&self) -> Ref<'_, T>;
    pub fn borrow_and_update(&mut self) -> Ref<'_, T>;
    pub async fn wait_for<F: FnMut(&T) -> bool>(
        &mut self, f: F,
    ) -> Result<Ref<'_, T>, RecvError>;
    pub fn has_changed(&self) -> Result<bool, RecvError>;
    pub fn mark_changed(&mut self);
    pub fn mark_unchanged(&mut self);
    pub fn same_channel(&self, other: &Self) -> bool;
    pub fn sender_strong_count(&self) -> usize;
    pub fn sender_weak_count(&self) -> usize;
}

impl<T> Clone for Receiver<T>;
```

### Error types

```rust
pub struct SendError<T>(pub T);
pub struct RecvError(_);
```

---

## crossbeam-channel (sync, lock-free)

```rust
pub fn bounded<T>(cap: usize) -> (Sender<T>, Receiver<T>);
pub fn unbounded<T>() -> (Sender<T>, Receiver<T>);

impl<T> Sender<T> {
    pub fn send(&self, msg: T) -> Result<(), SendError<T>>;          // blocks thread when full
    pub fn try_send(&self, msg: T) -> Result<(), TrySendError<T>>;
    pub fn send_timeout(&self, msg: T, timeout: Duration)
        -> Result<(), SendTimeoutError<T>>;
}

impl<T> Receiver<T> {
    pub fn recv(&self) -> Result<T, RecvError>;
    pub fn try_recv(&self) -> Result<T, TryRecvError>;
    pub fn recv_timeout(&self, timeout: Duration) -> Result<T, RecvTimeoutError>;
}

// Both Sender and Receiver are Clone, enabling mpmc.
```

`crossbeam_channel::select!` macro waits on multiple channel operations:

```rust
select! {
    recv(rx) -> msg => { /* msg: Result<T, RecvError> */ }
    send(tx, value) -> res => { /* res: Result<(), SendError<T>> */ }
    default => { /* no op ready */ }
    default(d: Duration) => { /* none ready within d */ }
}
```

---

## flume

```rust
pub fn bounded<T>(cap: usize) -> (Sender<T>, Receiver<T>);
pub fn unbounded<T>() -> (Sender<T>, Receiver<T>);

impl<T> Sender<T> {
    pub fn send(&self, msg: T) -> Result<(), SendError<T>>;
    pub fn try_send(&self, msg: T) -> Result<(), TrySendError<T>>;
    pub async fn send_async(&self, msg: T) -> Result<(), SendError<T>>;
}

impl<T> Receiver<T> {
    pub fn recv(&self) -> Result<T, RecvError>;
    pub fn try_recv(&self) -> Result<T, TryRecvError>;
    pub async fn recv_async(&self) -> Result<T, RecvError>;
    pub fn iter(&self) -> Iter<'_, T>;
    pub fn stream(&self) -> RecvStream<'_, T>;
}
```

A single `flume::Sender` / `flume::Receiver` pair can be driven from both threads (`send` / `recv`) and async tasks (`send_async` / `recv_async`).

---

## Cross-API send/recv comparison

| Channel | `send` | `recv` | Blocks |
|---------|--------|--------|--------|
| `std::sync::mpsc::channel` | sync, never blocks | sync, blocks thread | thread |
| `std::sync::mpsc::sync_channel(n)` | sync, blocks thread when full | sync, blocks thread | thread |
| `tokio::sync::mpsc::channel(n)` | `async fn send` | `async fn recv` | task |
| `tokio::sync::mpsc::unbounded_channel` | sync `send` | `async fn recv` | task (recv only) |
| `tokio::sync::oneshot::channel` | sync, consumes self | impl `Future` | task |
| `tokio::sync::broadcast::channel(n)` | sync `send` | `async fn recv` | task |
| `tokio::sync::watch::channel(init)` | sync `send` / `send_modify` | `async fn changed` then `borrow` | task |
| `crossbeam_channel::bounded(n)` | sync, blocks thread | sync, blocks thread | thread |
| `flume::bounded(n)` | sync `send` + `async send_async` | sync `recv` + `async recv_async` | thread or task |
