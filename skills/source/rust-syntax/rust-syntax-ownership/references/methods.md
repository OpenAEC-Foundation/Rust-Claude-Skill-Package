# Methods and signatures: ownership traits and helpers

Verbatim signatures from official documentation, with the conditions under which each may or must be used.

---

## `std::marker::Copy`

```rust
pub trait Copy: Clone { }
```

[Source: std::marker::Copy](https://doc.rust-lang.org/std/marker/trait.Copy.html)

Key facts from the docs:

- `Copy` is a **marker trait**: it has no methods of its own.
- `Copy` is a **supertrait of `Clone`**. Implementing `Copy` requires implementing `Clone`.
- Types implementing `Copy` are duplicated by a memcpy on assignment, by-value function argument passing, and by-value return.
- A type that implements `Drop` **cannot** implement `Copy` (compile error E0184).
- A type can implement `Copy` only if **all of its components implement `Copy`**.

Deriving:

```rust
#[derive(Copy, Clone)]
struct Point { x: i32, y: i32 }   // both fields are Copy -> ok
```

Manual impl:

```rust
impl Copy for Point {}
impl Clone for Point {
    fn clone(&self) -> Self { *self }
}
```

For a `Copy` type, the canonical `Clone::clone` body is `*self`, which is what `#[derive(Clone)]` emits when the type also implements `Copy`.

---

## `std::clone::Clone`

```rust
pub trait Clone: Sized {
    fn clone(&self) -> Self;

    fn clone_from(&mut self, source: &Self) {
        *self = source.clone();
    }
}
```

[Source: std::clone::Clone](https://doc.rust-lang.org/std/clone/trait.Clone.html)

Key facts:

- Required method: `clone(&self) -> Self`.
- Provided method: `clone_from(&mut self, source: &Self)`. Override for types that can reuse allocations (the default just assigns the cloned value, dropping the previous contents).
- `Clone` is the supertrait of `Copy`. Every `Copy` type must implement `Clone`, but many `Clone` types are NOT `Copy` (heap-owning types are the typical case).
- `#[derive(Clone)]` requires every field to implement `Clone`.

Note on `Rc::clone` and `Arc::clone`:

```rust
impl<T: ?Sized> Clone for Rc<T> { /* bumps refcount, returns new Rc */ }
impl<T: ?Sized> Clone for Arc<T> { /* atomically bumps refcount, returns new Arc */ }
```

Both bump a reference count and return a new pointer to the **same** allocation. The inner `T` is never duplicated. Use `Rc::clone(&rc)` or `Arc::clone(&arc)` (rather than `rc.clone()`) when you want this intent visible to readers.

---

## `std::ops::Drop`

```rust
pub trait Drop {
    fn drop(&mut self);
}
```

[Source: std::ops::Drop](https://doc.rust-lang.org/std/ops/trait.Drop.html)

Key facts:

- Exactly one required method: `drop(&mut self)`.
- The compiler inserts a call to this method automatically when the owner goes out of scope.
- A type implementing `Drop` **cannot** implement `Copy` (E0184).
- You cannot call `value.drop()` directly (E0040: "explicit use of destructor method"). The method is callable only by the compiler.
- `Drop::drop` runs during panic unwinding. Avoid panicking inside `drop`; a panic during unwind-drop becomes a double-panic and aborts the process.

Drop order:

- **Local variables** are dropped in **reverse declaration order** within a scope.
- **Struct and tuple fields** are dropped in **declaration order**.

---

## `std::mem::drop`

```rust
pub fn drop<T>(_x: T) {}
```

[Source: std::mem::drop](https://doc.rust-lang.org/std/mem/fn.drop.html)

Key facts:

- A free function in the prelude, so callable as `drop(value)` with no import.
- Takes its argument by value, moving ownership in. The value is then dropped at the end of `drop`'s body (which is empty).
- Useful to drop a value early or to make a move explicit:
  ```rust
  let guard = mutex.lock().unwrap();
  // ... do work ...
  drop(guard);    // release the lock before the following code runs
  ```
- For `Copy` types, calling `drop` is a no-op: a Copy is consumed and silently destroyed. Clippy lints this as `clippy::drop_copy`.

---

## `std::mem::take`

```rust
pub fn take<T: Default>(dest: &mut T) -> T
```

[Source: std::mem::take](https://doc.rust-lang.org/std/mem/fn.take.html)

Key facts:

- Replaces `*dest` with `T::default()` and returns the **previous** value.
- Requires `T: Default`.
- Useful for moving a non-`Copy` field out of a struct accessed through `&mut`:
  ```rust
  struct Buf { data: String }
  fn drain(b: &mut Buf) -> String { std::mem::take(&mut b.data) }
  ```
- Pure safe code; does not require `unsafe`.

---

## `std::mem::replace`

```rust
pub fn replace<T>(dest: &mut T, src: T) -> T
```

[Source: std::mem::replace](https://doc.rust-lang.org/std/mem/fn.replace.html)

Key facts:

- Writes `src` to `*dest` and returns the **previous** value.
- Does NOT require `T: Default` (unlike `take`).
- Useful when you want to swap in a specific replacement, not the default:
  ```rust
  let prev = std::mem::replace(&mut state.buffer, Vec::with_capacity(4096));
  ```
- Pure safe code; does not require `unsafe`.

---

## `std::convert::From` and `std::convert::Into`

```rust
pub trait From<T>: Sized {
    fn from(value: T) -> Self;
}

pub trait Into<T>: Sized {
    fn into(self) -> T;
}
```

[Source: std::convert::From](https://doc.rust-lang.org/std/convert/trait.From.html)
[Source: std::convert::Into](https://doc.rust-lang.org/std/convert/trait.Into.html)

Key facts:

- The std blanket impl provides `Into` for free whenever `From` is implemented:
  ```rust
  impl<T, U> Into<U> for T where U: From<T> { ... }
  ```
- ALWAYS implement `From<T> for U`. NEVER implement `Into<U> for T` directly; the blanket gives it to you for free.
- Both `From::from` and `Into::into` **take their argument by value**, so they consume the source.
- For conversions that can fail, use the `TryFrom` / `TryInto` pair, which return `Result`.

Pattern, by-value method receiver returning owned data:

```rust
pub struct Wrapper<T> { inner: T }

impl<T> Wrapper<T> {
    pub fn into_inner(self) -> T { self.inner }   // consumes self
}
```

Note that `From<Wrapper<T>> for T` would be the trait equivalent of `into_inner`.

---

## API guideline naming for ownership

Per [Rust API Guidelines : naming](https://rust-lang.github.io/api-guidelines/naming.html):

| Prefix | Cost | Receiver | Returns |
|--------|------|----------|---------|
| `as_` | Free (no allocation) | `&self` or `&mut self` | a reference type |
| `to_` | Expensive (often allocates) | `&self` | an owned type |
| `into_` | Variable | `self` (by value) | an owned type |

Examples:

- `Vec<u8>::as_slice(&self) -> &[u8]` : free reborrow.
- `String::to_uppercase(&self) -> String` : allocates a new String.
- `String::into_bytes(self) -> Vec<u8>` : consumes the String, reuses its buffer.

ALWAYS pick `into_*` when the method takes `self` by value and returns the inner data. NEVER use `into_` for a method that takes `&self` or `&mut self`.
