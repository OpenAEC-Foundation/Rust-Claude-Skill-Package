# Deep reference: `Pin` and `Unpin` in Rust

This document is the single deep-dive on pinning for the whole Rust skill package. Every skill that touches manual `Future` implementations, custom `Stream`s, intrusive data structures, or self-referential types should link here.

Targets Rust 1.85+ on edition 2024. All quotes verified against [std::pin](https://doc.rust-lang.org/std/pin/index.html) and [std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html).

---

## 1. Why `Pin` exists

Rust's memory model permits moving any value: a `let y = x;` may bit-copy `x` to a new address and invalidate the old one. Most code is fine with this because references that outlive the move would be caught by the borrow checker.

Self-referential structures cannot survive a move: a pointer that holds the **address** of a field of the same struct will not be rewritten when the struct moves. The pointer keeps pointing at the old location, which is now unused or reused.

Self-referential structures arise naturally:

- **State machines compiled from `async fn`**: locals that borrow each other across `.await` produce internal references stored alongside the borrowed data.
- **Intrusive linked lists**: a node holds a `Next` pointer that points into the same list of nodes.
- **`MaybeUninit`-backed buffers**: a slice descriptor that refers to a buffer field in the same struct.

Without `Pin` the language has no way to express "this value must stay at the same address". `Pin<P>` provides that guarantee. From the standard library:

> "From the moment a value is pinned by constructing a `Pin`ning pointer to it, that value must remain, valid, at that same address in memory, until its drop handler is called." [Source: std::pin](https://doc.rust-lang.org/std/pin/index.html)

---

## 2. The `Pin<P>` type

```rust
pub struct Pin<P> { /* private */ }
```

`P` is a pointer type: `&T`, `&mut T`, `Box<T>`, `Arc<T>`, `Rc<T>`, etc. `Pin<P>` is a transparent wrapper that exposes the same `Deref` (and possibly `DerefMut`) target as `P`, with one key difference: **mutable access through `Pin<&mut T>` does not let you move out of `T`** unless `T: Unpin`.

| Pinning shape | Where you see it |
|---------------|------------------|
| `Pin<&mut T>` | `Future::poll` receiver, `Stream::poll_next`, projection helpers |
| `Pin<&T>` | rare; immutable borrow of pinned data |
| `Pin<Box<T>>` | heap pinning, returned by `Box::pin`, common for type erasure (`Pin<Box<dyn Future>>`) |
| `Pin<Arc<T>>` | shared pinning, used by some lock primitives |
| `Pin<Rc<T>>` | single-threaded shared pinning, rare |

The pointer type `P` matters: `Pin<Box<T>>` owns the pointee on the heap and pins it for the lifetime of the `Box`. `Pin<&mut T>` is a temporary reborrow that pins for the duration of the borrow.

---

## 3. The `Pin` invariants (verbatim)

These are the contract clauses every `unsafe` consumer of `Pin` MUST uphold. Quoted from [std::pin](https://doc.rust-lang.org/std/pin/index.html):

1. "From the moment a value is pinned by constructing a `Pin`ning pointer to it, that value must remain, valid, at that same address in memory, until its drop handler is called."
2. "It is also possible to leak a value (e.g., via `mem::forget`) such that its destructor never runs. However, doing so does not violate the pinning invariants, since you are not deallocating or invalidating the storage."
3. "However, the storage that contains the pinned value must remain valid for the entire pinned lifetime."

Three direct consequences:

- **Moving a pinned value is UB** unless the type is `Unpin`. `Pin::get_unchecked_mut` returns `&mut T`; using that reference to move out (e.g. `std::mem::replace`, `std::mem::swap`, `ptr::read`) is sound only if `T: Unpin`.
- **Leaking is sound**. `mem::forget` is fine: you have not invalidated the address, just chosen not to drop.
- **Deallocating without dropping is UB**. `Box::into_raw` followed by `dealloc` without `Box::from_raw` followed by `drop` would invalidate the pinned storage without running drop.

---

## 4. `Unpin`: opting out of pinning

```rust
pub auto trait Unpin {}
```

`Unpin` is an auto trait. Every type whose every field is `Unpin` is itself `Unpin`. Almost every type in Rust is `Unpin`: primitives, references, owned types (`String`, `Vec`, `Box`, `Arc`), most user-defined structs.

If `T: Unpin`, then `Pin<&mut T>` and `&mut T` are interchangeable in safe code. The methods:

- `Pin::new(x)` requires `T: Unpin`.
- `Pin::into_inner` requires `T: Unpin`.
- `Pin::get_mut(p)` returns `&mut T` for `T: Unpin`.

A type opts **out** of `Unpin` by storing a `PhantomPinned`:

```rust
use std::marker::PhantomPinned;

struct SelfRef {
    buf: [u8; 64],
    head: *const u8, // points into buf
    _pin: PhantomPinned,
}
```

State machines from `async fn` are `!Unpin` because the compiler must generate self-referential storage for borrowing across `.await`.

---

## 5. Constructing `Pin<P>`

### Safe constructors

| Function | Constraint |
|----------|------------|
| `Pin::new(p: P) -> Pin<P>` | `P::Target: Unpin` |
| `Pin::static_ref(r: &'static T) -> Pin<&'static T>` | `'static` |
| `Pin::static_mut(r: &'static mut T) -> Pin<&'static mut T>` | `'static` |
| `Box::pin(t: T) -> Pin<Box<T>>` | none |
| `std::pin::pin!(expr)` | macro, stack-pins to current scope |

`Box::pin` always works because heap allocation gives a stable address and `Pin<Box<T>>` owns the allocation; moving the `Box` does not move the pointee.

`pin!` works for stack values by binding the value to a hidden local with a `Drop` that runs at scope end; the macro returns `Pin<&mut T>` that borrows that hidden local. No heap, no `unsafe`.

### Unsafe constructors

```rust
unsafe fn new_unchecked(pointer: P) -> Pin<P>
```

Caller asserts:

- The pointee will not move until dropped.
- The pointee is reachable through this pointer for the rest of its life.

Used by libraries that pin into custom storage (e.g. arena allocators). The compiler cannot check this; misuse is UB.

---

## 6. `Pin<&mut Self>` in `Future::poll`

This is where every async-rust user meets pinning. The trait:

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Inside `poll` you have a `Pin<&mut Self>`. You can:

- Call `self.as_mut()` to reborrow as `Pin<&mut Self>` again.
- Use `as_mut().get_mut()` if `Self: Unpin` to obtain a plain `&mut Self`.
- Project to a field via `Pin::as_mut().map_unchecked_mut(|s| &mut s.field)` (unsafe) or via `pin_project`.

You cannot:

- Move `*self` out (e.g. `let x = *self;`) without `Unpin`.
- Call any function that takes `&mut Self` by value-conversion (`mem::take`, `mem::replace`) on the whole receiver.

---

## 7. Structural vs non-structural pin projection

A struct that is pinned (`Pin<&mut Outer>`) usually needs to project pinning to specific fields. Each field is either:

- **Structurally pinned**: `Pin<&mut Outer>` lets you obtain `Pin<&mut Field>`. The field MUST also stay pinned.
- **Non-structurally pinned**: pinning of `Outer` does not require pinning of `Field`. You can obtain `&mut Field` directly.

You CANNOT have it both ways. Per field, choose one and document it.

### When a field MUST be structurally pinned

- The field is `!Unpin` and its pinning must be preserved (e.g. a nested `Future` that is being polled).
- Pointers in the parent (`Outer`) refer to addresses inside this field, so the field cannot move independently.

### When a field MAY be non-structurally pinned

- The field is `Unpin` (so pinning does nothing for it anyway).
- The field is logically independent: pinning the outer does not imply pinning this field. Example: a counter or config flag stored alongside a pinned state machine.

### Manual projection (unsafe)

```rust
use std::pin::Pin;

struct Outer { inner: Inner, counter: u32 }
struct Inner; // imagine an !Unpin state machine

impl Outer {
    // Structurally pin `inner`
    fn project_inner(self: Pin<&mut Self>) -> Pin<&mut Inner> {
        // SAFETY: `inner` is structurally pinned: we never move it,
        // we do not implement Drop on Outer in a way that would move it,
        // and we never offer Unpin for Outer.
        unsafe { self.map_unchecked_mut(|s| &mut s.inner) }
    }

    // Non-structurally pin `counter`
    fn counter_mut(self: Pin<&mut Self>) -> &mut u32 {
        // SAFETY: counter is u32: Unpin, never structurally pinned.
        unsafe { &mut self.get_unchecked_mut().counter }
    }
}
```

Soundness obligations on structural projection (Outer, Inner):

1. **No `Drop` impl that moves the field**: `Outer::drop` must not call functions that move `inner`.
2. **No safe `Unpin` impl**: do not write `impl Unpin for Outer` while claiming structural pinning.
3. **No `repr(packed)`**: packed structs may reorder; `mem::offset_of` becomes unsound.
4. **No public API that moves out**: do not provide a `fn replace_inner(&mut self, new: Inner)` that uses `mem::replace`.

Get any of these wrong and the projection is unsound.

---

## 8. `pin_project` (and `pin_project_lite`)

The `pin_project` macro (crate of the same name) automates structural-vs-non-structural projection with compile-time safety checks. Sample:

```rust
use pin_project::pin_project;

#[pin_project]
struct Wrapper<F: Future> {
    #[pin] inner: F,        // structurally pinned
    started: bool,          // non-structurally pinned
}

impl<F: Future> Future for Wrapper<F> {
    type Output = F::Output;
    fn poll(self: Pin<&mut Self>, cx: &mut std::task::Context<'_>) -> std::task::Poll<F::Output> {
        let this = self.project();
        *this.started = true;
        this.inner.poll(cx) // this.inner is Pin<&mut F>
    }
}
```

The macro:

- Generates a `Projection<'_>` struct with `Pin<&mut F>` for `#[pin]` fields and `&mut bool` for plain fields.
- Generates an `Unpin` impl iff every `#[pin]` field is `Unpin`, preserving structural rules.
- Forbids `Drop` impls that would move pinned fields; if you need `Drop`, use `#[pinned_drop]`.

For `no_std` and no-proc-macro builds, `pin_project_lite` provides a `macro_rules!` alternative with the same projection semantics but stricter syntax.

ALWAYS prefer `pin_project` to hand-written `map_unchecked_mut` in library code. NEVER hand-roll projections if a derive will do, because reviewers cannot quickly verify soundness obligations of hand-written `unsafe`.

---

## 9. Manual `Future` impl boilerplate

A complete leaf-future example: a one-shot signal that completes when a flag flips.

```rust
use std::future::Future;
use std::pin::Pin;
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;
use std::task::{Context, Poll, Waker};
use std::sync::Mutex;

struct Inner {
    done: AtomicBool,
    waker: Mutex<Option<Waker>>,
}

pub struct OneShot { inner: Arc<Inner> }
pub struct OneShotSender { inner: Arc<Inner> }

pub fn one_shot() -> (OneShotSender, OneShot) {
    let inner = Arc::new(Inner {
        done: AtomicBool::new(false),
        waker: Mutex::new(None),
    });
    (OneShotSender { inner: inner.clone() }, OneShot { inner })
}

impl OneShotSender {
    pub fn complete(self) {
        self.inner.done.store(true, Ordering::Release);
        if let Some(w) = self.inner.waker.lock().unwrap().take() {
            w.wake();
        }
    }
}

impl Future for OneShot {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if self.inner.done.load(Ordering::Acquire) {
            return Poll::Ready(());
        }
        let mut slot = self.inner.waker.lock().unwrap();
        // Replace any older waker with the latest one (contract requirement)
        *slot = Some(cx.waker().clone());
        // Re-check after registering to avoid the lost-wakeup race
        if self.inner.done.load(Ordering::Acquire) {
            Poll::Ready(())
        } else {
            Poll::Pending
        }
    }
}
```

Notes:

- `OneShot` is `Unpin` because its only field is `Arc<Inner>`, which is `Unpin`. The `Pin<&mut Self>` receiver is effectively just `&mut Self` here, which is why the body does not use any `unsafe` projection.
- We register the waker BEFORE the re-check to close the lost-wakeup race.
- The waker stored in `slot` is replaced on every `Pending`, satisfying "only the `Waker` from the `Context` passed to the most recent call should be scheduled to receive a wakeup" [Source: std::future::Future](https://doc.rust-lang.org/std/future/trait.Future.html).

---

## 10. Common pin errors and their causes

| Compiler message | Root cause | Resolution |
|------------------|------------|------------|
| "cannot move out of `Pin<&mut Self>` because `Self` does not implement `Unpin`" | Tried `*self.field = x;` or `let f = self.field;` directly in `poll` | Project with `Pin::as_mut().map_unchecked_mut(\|s\| &mut s.field)` (unsafe) or `pin_project` |
| "cannot use `?` operator in a function that returns `Poll<...>`" | Tried to apply `?` to a `Result` inside `poll` | `poll` returns `Poll`, not `Result`. Match explicitly or return `Poll::Ready(Err(_))` |
| "the trait `Unpin` is not implemented for `...Future`" when calling `Pin::new` | Tried to pin a state-machine future with `Pin::new` instead of `Box::pin`/`pin!` | Use `Box::pin` or `std::pin::pin!` |
| "implementation of `Future` is not general enough" | HRTB on a future borrowing from caller-controlled lifetimes | Add `+ use<'a>` (edition 2024) or restructure lifetime |
| "expected `Pin<&mut Self>`, found `&mut Self`" | Wrote `fn poll(&mut self, ...)` in a manual `Future` impl | Restore signature: `fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> ...` |
| "method `poll` has an incompatible type for trait" | Used `Pin<&Self>` instead of `Pin<&mut Self>` | Match the trait's signature exactly |

---

## 11. `Pin` and `Drop`

`Drop::drop` takes `&mut self`. For a pinned `!Unpin` type, this is the **only place** in safe Rust where you receive `&mut Self` while the value is conceptually pinned. The contract:

> "for pinned data you have to maintain the invariant that its memory will not get invalidated or repurposed from the moment it gets pinned until when `drop` is called" [Source: std::pin](https://doc.rust-lang.org/std/pin/index.html)

Practical consequence: inside `Drop::drop` for a `!Unpin` type, you MUST NOT move the value. You MAY read its fields. You MAY drop sub-fields manually if they have their own pinning constraints. Most code only reads and runs sub-destructors via the auto-generated drop glue.

If you write `Drop` manually on a `#[pin_project]` struct, use `#[pinned_drop]` so the macro generates a `fn drop(self: Pin<&mut Self>)` shape, then translates to the underlying `Drop`.

---

## 12. `ManuallyDrop` and pinned data

`ManuallyDrop<T>` suppresses the automatic drop of `T`. Combined with pinning this is dangerous: if you suppress drop on pinned data without later running its drop explicitly, you violate the pinning contract that says drop MUST run before storage is invalidated.

> "It is not enough to know that the destructor will be called eventually: the only situation in which a pinned value's memory may be repurposed is after the destructor has run." [Source: std::pin](https://doc.rust-lang.org/std/pin/index.html)

ALWAYS run `ManuallyDrop::drop` on pinned data before the storage is reused or freed. NEVER pin into `ManuallyDrop` and then deallocate the backing storage without dropping. `mem::forget` (which never reclaims storage) is allowed; deallocating without dropping is UB.

---

## 13. `pin!` macro mechanics (1.68)

```rust
use std::pin::pin;

let mut fut = pin!(some_async_fn());     // Pin<&mut impl Future>
let _ = fut.as_mut();
```

What the macro generates (conceptually):

```rust
let mut __anon = some_async_fn();
let mut __anon = unsafe { Pin::new_unchecked(&mut __anon) };
```

with a hidden binding pattern that prevents `__anon` from being moved out of scope. Safe because:

- The hidden local has a stable address in the current stack frame.
- The macro produces a `Pin<&mut _>` whose lifetime is bounded by the enclosing block.
- No one can take ownership of the value out from under the `Pin` (the binding is the macro's, not yours).

ALWAYS use `pin!` for short-lived stack pinning. NEVER pass the `Pin<&mut _>` it produces out of the enclosing scope.

---

## 14. `Pin<Arc<T>>` and shared pinning

`Pin<Arc<T>>` is used by libraries that need pinned shared ownership: lock primitives that store a waker list, intrusive structures shared across tasks. Construction:

```rust
use std::sync::Arc;
use std::pin::Pin;

let p: Pin<Arc<u32>> = Arc::pin(7);
```

Cloning preserves pinning: every clone of `Pin<Arc<T>>` points to the same pinned allocation. Dropping the last clone runs `T::drop` on the pinned data.

Caveat: `Arc::pin` requires `T: Sized` and returns `Pin<Arc<T>>`. For `T: !Unpin` shared pinning is what you want; otherwise `Arc::new` is simpler.

---

## 15. `Pin` and `Send`/`Sync`

`Pin<P>` is `Send` iff `P` is `Send`; `Sync` iff `P` is `Sync`. The wrapper adds no auto-trait restrictions. So:

- `Pin<Box<T>> : Send` iff `Box<T>: Send` iff `T: Send`.
- `Pin<&mut T> : Send` iff `&mut T: Send` iff `T: Send`.
- A `Future` that is `!Send` produces a `Pin<&mut F>` that is `!Send` and a `Pin<Box<F>>` that is `!Send`.

This means `Pin` does not "fix" `Send`-ness: if your state machine captures an `Rc`, no amount of pinning will let you send it across threads.

---

## 16. `Pin` and `Deref`/`DerefMut` impls on the inner type

If `T: Deref<Target = U>` and you have `Pin<&mut T>`, you cannot automatically obtain `Pin<&mut U>` because the pointer-traversal might move out of the pinning. The standard library provides:

- `Pin::as_deref_mut` (stabilized in 1.84): `Pin<&mut T> -> Pin<&mut <T as Deref>::Target>` when `T: DerefMut` and the target is `Unpin` or otherwise structurally pinned.

For `Box<T>` and `Pin<Box<T>>` the standard library already provides safe deref through pinning. For custom smart pointers you need to implement the `Pin`-aware traits (e.g. `PinnedDrop`).

---

## 17. Cheat sheet

| Want | Use |
|------|-----|
| Stack-pin a future | `let mut f = std::pin::pin!(expr);` |
| Heap-pin a future | `let f = Box::pin(expr);` |
| Pin in shared ownership | `let f = std::sync::Arc::pin(expr);` |
| Project to a `#[pin]` field | `pin_project` crate, `this.field` is `Pin<&mut F>` |
| Project to a non-pinned field | `pin_project` crate, `this.field` is `&mut T` |
| Move out of `Pin<&mut T>` | requires `T: Unpin`; use `Pin::into_inner` or `Pin::get_mut` |
| Replace pointee in place | `Pin::set(&mut self, new_value)` (requires `Sized`) |
| Re-borrow pinning | `self.as_mut()` |
| Get the underlying `&mut T` (UNSAFE) | `Pin::get_unchecked_mut(self)` (only sound for non-structural fields you treat as `Unpin`) |
| Test if a future is pinned | type-system question; if you hold `Pin<&mut F>` it is pinned |
| Construct pinning around `'static` data | `Pin::static_ref(&STATIC)` or `Pin::static_mut(&mut STATIC)` |

---

## 18. References

- [std::pin documentation](https://doc.rust-lang.org/std/pin/index.html): the primary normative source for every claim in this file.
- [std::future::Future documentation](https://doc.rust-lang.org/std/future/trait.Future.html): the poll contract uses `Pin<&mut Self>`.
- [Async Book chapter 4](https://rust-lang.github.io/async-book/): conceptual chapter on pinning.
- [pin_project crate](https://docs.rs/pin-project/latest/pin_project/): the canonical structural-projection macro.
- [pin_project_lite crate](https://docs.rs/pin-project-lite/latest/pin_project_lite/): no-proc-macro alternative.
- [Rust 1.68 release notes](https://blog.rust-lang.org/2023/03/09/Rust-1.68.0/): `std::pin::pin!` stabilization.
- [Rust 1.84 release notes](https://blog.rust-lang.org/2025/01/09/Rust-1.84.0/): `Pin::as_deref_mut` stabilization.

Cross-references in this skill package: [[rust-syntax-async-await]] (the SKILL.md that links here), [[rust-syntax-smart-pointers]] (`Box`, `Rc`, `Arc` ownership), [[rust-impl-async-tokio]] (runtime usage), [[rust-errors-async]] (compile-error explanations for pin-related mistakes).
