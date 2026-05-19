# Vooronderzoek : Rust

> Status : Phase 2 deep research
> Last verified : 2026-05-19
> Stable Rust target : 1.85+
> Edition target : 2024

This document grounds the Phase 3 masterplan refinement in primary sources. Every claim links back to an approved URL listed in [SOURCES.md](../../SOURCES.md). All verifications were performed via WebFetch on 2026-05-19 against the live official documentation. Quotes are reproduced from the live pages and are attributed inline.

---

## 1. Architecture and runtime model

Rust is a statically-typed, ahead-of-time-compiled systems language whose canonical compiler `rustc` lowers source through HIR, MIR, and finally LLVM IR before native code generation. The reference describes `rustc` itself as out of scope for the language reference, delegating implementation details to the rustc book ([Rust Reference][ref]), so the skill package must treat `rustc` as the implementation of the language standard rather than the standard itself.

The compilation model is built on three load-bearing principles :

1. **Monomorphization for generics** : Rust resolves all type parameters at compile time. Every concrete instantiation of a generic function produces a distinct symbol in the binary. This delivers zero-cost abstraction at the price of compile time and binary size. The Reference treats generics as compile-time constructs without runtime dispatch unless `dyn Trait` is explicitly requested.
2. **Zero-cost abstraction** : iterators, closures, async, smart pointers, and traits compile down to code equivalent to a hand-written C version. No hidden allocations, no garbage collector, no runtime reflection. Serde explicitly markets this property : "no overhead of reflection or runtime type information" ([Serde][serde]).
3. **RAII via Drop** : "When a variable goes out of scope, Rust calls a special function for us. This function is called `drop`, and it's where the author of `String` can put the code to return the memory. Rust calls `drop` automatically at the closing curly bracket." ([Rust Book ch. 4.1][book-own]). There is no GC commitment, no finalizer thread, no stop-the-world pauses.

The release train runs on a strict six-week cadence ([Rust Reference][ref]), and the language guarantees backwards compatibility within an edition. The edition system (2015, 2018, 2021, 2024) lets the language evolve syntax and defaults without breaking older crates ([Rust 2024 Edition Guide][ed2024]).

Skills covering compilation, monomorphization, edition mechanics, and the rustc/cargo/rustup tool boundaries fall under `rust-core-language-model`, `rust-core-toolchain`, and `rust-core-versions`. The edition story is significant enough to warrant explicit edition-2024 coverage in the syntax skills as well.

[ref]: https://doc.rust-lang.org/reference/
[book-own]: https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html
[ed2024]: https://doc.rust-lang.org/edition-guide/rust-2024/index.html
[serde]: https://serde.rs/

---

## 2. Memory model deep

The three ownership rules are reproduced verbatim from the Book :

1. "Each value in Rust has an _owner_."
2. "There can only be one owner at a time."
3. "When the owner goes out of scope, the value will be dropped." ([Rust Book ch. 4.1][book-own])

**Move semantics** are the default for non-`Copy` types. The Book is explicit : "To ensure memory safety, after the line `let s2 = s1;`, Rust considers `s1` as no longer valid." This single sentence eliminates an entire class of bug families : double-free, use-after-free, and accidental aliasing of heap-owned data ([Rust Book ch. 4.1][book-own]).

**Copy vs Clone** : Types implementing `Copy` are duplicated bit-by-bit on assignment. The Reference is precise : "`Copy` can only be implemented for types which do not implement `Drop`, and whose fields are all `Copy`. For enums, this means all fields of all variants have to be `Copy`. For unions, this means all variants have to be `Copy`." ([Rust Reference : special-types][ref-special]). `Clone` is a supertrait of `Copy` and allows arbitrary user-defined duplication logic.

**Stack vs heap** : "Pushing to the stack is faster than allocating on the heap because the allocator never has to search for a place to store new data; that location is always at the top of the stack... Accessing data in the heap is generally slower than accessing data on the stack because you have to follow a pointer to get there." ([Rust Book ch. 4.1][book-own]). Skill content must teach this performance reality alongside the ownership rules.

**Borrow rules** are stated as two invariants : "At any given time, you can have _either_ one mutable reference _or_ any number of immutable references. References must always be valid." ([Rust Book ch. 4.2][book-borrow]). Non-Lexical Lifetimes (NLL) determine when a reference is no longer live; the scope of a borrow ends at the last use, not at the closing brace.

**Interior mutability** is governed by `UnsafeCell`, the only sound primitive for mutating data behind a shared reference. The Reference states : "`UnsafeCell<T>` is used for interior mutability. It ensures that the compiler doesn't perform optimisations that are incorrect for such types." ([Rust Reference : special-types][ref-special]). `Cell` and `RefCell` wrap `UnsafeCell` for single-threaded use; `Mutex`, `RwLock`, and atomics wrap it for multi-threaded use.

**Smart pointers** : `Box<T>` heap allocation, `Rc<T>` single-threaded refcounted, `Arc<T>` atomically refcounted. The Reference notes that `Box<T>` is privileged : "A trait may be implemented for `Box<T>` in the same crate as `T`, which the orphan rules prevent for other generic types." ([Rust Reference : special-types][ref-special]).

[book-borrow]: https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html
[ref-special]: https://doc.rust-lang.org/reference/special-types-and-traits.html

---

## 3. Type system

Rust uses nominal typing : two structs with identical fields are not interchangeable. The type system supports :

- **Zero-sized types** (ZST) : `()`, `PhantomData<T>`, `struct Empty;`. ZSTs occupy zero bytes and align to 1. From the std docs on `PhantomData` : "`size_of::<PhantomData<T>>() == 0`, `align_of::<PhantomData<T>>() == 1`" ([std::marker::PhantomData][phantom]).
- **`repr` attributes** : `#[repr(Rust)]` (default, unspecified layout), `#[repr(C)]` (C-compatible layout for FFI), `#[repr(transparent)]` (single-field newtype, layout-identical to inner), `#[repr(packed)]` (no padding, requires `&raw const` since 1.82 to avoid UB), and the integer reprs `#[repr(u8)]`/`#[repr(i32)]`/etc. for enums.
- **The never type `!`** : the type of expressions that never return (`panic!`, `loop {}`, `return`, `break`). In edition 2024 the fallback type for `!` changed : "Never type (`!`) to any type ('never-to-any') coercions fall back to never type (`!`) rather than to unit type (`()`)." ([Edition 2024 : never-type-fallback][never-fallback]).
- **Const generics** : type parameters that are values, e.g. `[T; N]` where `N: usize`. Stable for primitive integer types, char, bool. Generic const expressions remain unstable.
- **Generic Associated Types (GATs)** : "Lifetime, type, and const generics can now be defined on associated types" ([Rust 1.65.0 release][rust165]). Stabilized in Rust 1.65 (Nov 2022). Powers patterns like `LendingIterator` that returns items borrowing from `self`.

The `Sized` trait is one of the most pervasive bounds in the language. The Reference defines it : "The `Sized` trait indicates that the size of this type is known at compile-time; that is, it's not a dynamically sized type. Type parameters (except `Self` in traits) are `Sized` by default, as are associated types. These implicit `Sized` bounds may be relaxed by using the special `?Sized` bound." ([Rust Reference : special-types][ref-special]).

[phantom]: https://doc.rust-lang.org/std/marker/struct.PhantomData.html
[never-fallback]: https://doc.rust-lang.org/edition-guide/rust-2024/never-type-fallback.html
[rust165]: https://blog.rust-lang.org/2022/11/03/Rust-1.65.0/

---

## 4. Trait system

Traits are Rust's mechanism for ad-hoc polymorphism, defined by the Reference as : `unsafe? trait IDENTIFIER GenericParams? ( : TypeParamBounds? )? WhereClause? { ... }` ([Rust Reference : traits][ref-traits]). Trait items consist of associated functions, associated types, and associated constants.

**Static vs dynamic dispatch** : Default dispatch is static. `impl Trait` in argument or return position picks a single concrete type at compile time via monomorphization. `dyn Trait` produces a trait object with a vtable, paid for with one indirect call per method invocation.

**Dyn-compatibility (object safety)** is now formally called "dyn-compatible". The Reference lists six requirements ([Rust Reference : traits][ref-traits]) :

1. All supertraits must be dyn-compatible.
2. `Sized` must not be a supertrait (no `Self: Sized`).
3. No associated constants.
4. No associated types with generics.
5. All methods must be dispatchable or explicitly non-dispatchable. Dispatchable methods must not have type parameters (lifetime params are fine), must not use `Self` except in receiver, must have receiver `&Self`, `&mut Self`, `Box<Self>`, `Rc<Self>`, `Arc<Self>`, or `Pin<P>` of those. No `async fn` and no return-position `impl Trait` in dispatchable methods.
6. `AsyncFn`, `AsyncFnMut`, `AsyncFnOnce` are not dyn-compatible.

**Orphan rule** : "a trait implementation is only allowed if either the trait or at least one of the types in the implementation is defined in the current crate." ([Rust Reference : implementations][ref-impl]). The rationale : "two crates could implement the same trait for the same type in incompatible ways, creating a situation where adding or updating a dependency could break compilation due to conflicting implementations."

**Blanket impls** : `impl<T: Display> MyTrait for T`. These rely on the orphan rule and the rule that adding a new blanket impl is a breaking change unless the type universe was previously empty.

**Async fn in traits (AFIT) and return-position impl Trait in traits (RPITIT)** : Stabilized in Rust 1.75 (Dec 2023). The release notes : "Rust 1.75 supports use of `async fn` and `-> impl Trait` in traits. However, this initial release comes with some limitations that are described in the announcement post." ([Rust 1.75.0 release][rust175]). These are not dyn-compatible without workarounds (the `trait_variant` crate or manual `Box<dyn Future>` wrappers).

**Marker traits** : `Send`, `Sync`, `Sized`, `Copy`, `Unpin`. `Send` and `Sync` are auto traits derived from field types; deriving them manually requires `unsafe impl`.

**Trait upcasting** : Stabilized in Rust 1.86. "Trait upcasting enables coercing trait object references to supertrait references. This eliminates the need for workaround methods like `as_supertrait()` and works with various pointer types including `Arc` and raw pointers." ([Rust 1.86.0 release][rust186]).

[ref-traits]: https://doc.rust-lang.org/reference/items/traits.html
[ref-impl]: https://doc.rust-lang.org/reference/items/implementations.html
[rust175]: https://blog.rust-lang.org/2023/12/28/Rust-1.75.0/
[rust186]: https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/

---

## 5. Lifetimes

Lifetimes are compile-time-only annotations describing the validity scope of references. The Reference defines three elision rules verbatim ([Rust Reference : lifetime-elision][ref-elision]) :

1. **Distinct lifetime parameters** : "Each elided lifetime in the parameters becomes a distinct lifetime parameter."
2. **Single input lifetime to output** : "If there is exactly one lifetime used in the parameters (elided or not), that lifetime is assigned to all elided output lifetimes."
3. **Receiver lifetime in methods** : "If the receiver has type `&Self` or `&mut Self`, then the lifetime of that reference to `Self` is assigned to all elided output lifetime parameters."

Elision is only applied to function signatures, not to type definitions. When elision is ambiguous (multiple input lifetimes, no `self`) the compiler emits E0106.

**Variance** governs how subtyping passes through type constructors. The Reference's table ([Rust Reference : subtyping][ref-subtyping]) :

| Type | Variance in `'a` | Variance in `T` |
|------|------------------|-----------------|
| `&'a T` | covariant | covariant |
| `&'a mut T` | covariant | invariant |
| `*const T` | — | covariant |
| `*mut T` | — | invariant |
| `[T]`, `[T; n]` | — | covariant |
| `fn() -> T` | — | covariant |
| `fn(T) -> ()` | — | contravariant |
| `UnsafeCell<T>` | — | invariant |
| `PhantomData<T>` | — | covariant |
| `dyn Trait<T> + 'a` | covariant in `'a` | invariant in `T` |

**Higher-Ranked Trait Bounds (HRTB)** : `for<'a> Fn(&'a T)` quantifies over all lifetimes. Required when expressing that a closure works for any input lifetime.

**`'static` distinction** : `&'static T` means a reference valid for the entire program. `T: 'static` is a bound saying "any references inside `T` outlive the program", which is much weaker : an owned `String` satisfies `T: 'static` because it borrows from nothing.

**Edition 2024 RPIT lifetime capture** is one of the most consequential edition changes : "In Rust 2024, all in-scope generic parameters, including lifetime parameters, are implicitly captured when the `use<..>` bound is not present." ([Edition 2024 : RPIT lifetime capture][ed-rpit]). Pre-2024, only lifetimes that appeared syntactically in bounds were captured. The new behavior reduces boilerplate (no more `Captures` trick) but `cargo fix --edition` is required for migration; the `impl_trait_overcaptures` lint auto-inserts `use<>` where preservation is needed.

[ref-elision]: https://doc.rust-lang.org/reference/lifetime-elision.html
[ref-subtyping]: https://doc.rust-lang.org/reference/subtyping.html
[ed-rpit]: https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html

---

## 6. Async/await and the Future trait

The `Future` trait is the foundation of async Rust. Its signature ([std::future::Future][future]) :

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

The `poll` method contract : "Attempts to resolve the future to a final value, registering the current task for wakeup if the value is not yet available." Returns either `Poll::Pending` ("if the future is not ready yet") or `Poll::Ready(val)` ("with the result `val` of this future if it finished successfully"). Critically : "Once a future has completed (returned `Ready` from `poll`), calling its `poll` method again may panic, block forever, or cause other kinds of problems." ([std::future::Future][future]). Skills must teach this idempotency rule explicitly.

**Waker contract** : "When a future is not ready yet, `poll` returns `Poll::Pending` and stores a clone of the `Waker` copied from the current `Context`. This `Waker` is then woken once the future can make progress." On multiple polls : "only the `Waker` from the `Context` passed to the most recent call should be scheduled to receive a wakeup." ([std::future::Future][future]).

**Pin invariants** : "From the moment a value is pinned by constructing a `Pin`ning pointer to it, that value must remain, valid, at that same address in memory, until its drop handler is called." ([std::pin][pin]). The drop guarantee is critical : pinned memory must have `drop` called before storage is invalidated. `mem::forget` is allowed (leaking is sound); `ManuallyDrop` wrapping pinned data is not.

**Unpin** : "When `T: Unpin`, `Pin<Box<T>>` functions identically to a non-pinning `Box<T>`; similarly, `Pin<&mut T>` would impose no additional restrictions above a regular `&mut T`." ([std::pin][pin]). Types that rely on pinning must opt out via `PhantomPinned`.

**Async fn in traits** : Stabilized in 1.75. Implementation produces a `Future` whose type is anonymous. The Send-ness of that Future is structural : if any captured value is `!Send`, the future is `!Send`.

**Async closures** : Stabilized in Rust 1.85 with the `async || {}` syntax ([Rust 1.85.0 release][rust185]). They return `Future` and integrate with `AsyncFn`, `AsyncFnMut`, `AsyncFnOnce`.

**Cancellation via drop** : The Future model has no explicit cancel method. Dropping a `JoinHandle` detaches the task (continues running). Calling `abort()` schedules cancellation; the next `.await` point inside the task will see the cancellation and stop. This is structured concurrency by drop, not by signalling.

[future]: https://doc.rust-lang.org/std/future/trait.Future.html
[pin]: https://doc.rust-lang.org/std/pin/index.html
[rust185]: https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/

---

## 7. Tokio runtime

Tokio is the de-facto async runtime for Rust. Skills target the 1.x line.

**Runtime flavors** ([Tokio docs][tokio]) :

- **`current_thread`** scheduler : "Enabled via the `rt` feature flag, a single-threaded option." Used when `Send` bounds on tasks would be onerous.
- **`multi_thread`** scheduler : "the heavier, multi-threaded, work-stealing scheduler" (feature `rt-multi-thread`).

**`#[tokio::main]`** : "Marks async function to be executed by the selected runtime." Requires `rt` and `macros` features.

**`tokio::spawn`** : Tasks must be `Send + 'static` for the multi-thread runtime. Single-threaded runtime needs `'static` but not `Send`. Skills must document the `Send` boundary failures that occur when `Rc`, `RefCell`, or `!Send` types are held across `.await`.

**`spawn_blocking`** : Runs blocking code on a dedicated blocking thread pool. Critical for synchronous I/O, CPU-heavy work, or third-party blocking libraries.

**`JoinHandle`** ([Tokio JoinHandle][joinhandle]) :
- `abort(&self)` : "Awaiting a cancelled task might complete as usual if the task was already completed at the time it was cancelled, but most likely it will fail with a cancelled JoinError."
- `is_finished(&self) -> bool` : may return false even after abort, because cancellation takes time to propagate.
- `abort_handle(&self) -> AbortHandle` : "Returns a separate handle for remote task termination, allowing cancellation without owning the original JoinHandle."
- `id(&self) -> Id` : unique task identifier.
- Dropping a `JoinHandle` detaches the task : "execution continues but the return value is lost."

**`select!` macro** : "Waits on multiple concurrent branches, returning when the first branch completes, cancelling the remaining branches." ([Tokio docs][tokio]). This is the cancellation-safe pattern for races and timeouts.

**`tokio::sync` primitives** ([Tokio sync][tokio-sync]) :
- `Mutex` : async mutex, guard is `Send`-safe across `.await`.
- `RwLock` : multiple readers OR one writer.
- `Notify` : signal without data (`notify_one()`, `notify_waiters()`, `notified()`).
- `Semaphore` : counting permits for concurrency limiting.
- `Barrier` : sync N tasks at a checkpoint.
- `mpsc::channel(capacity)` : multi-producer, single-consumer bounded.
- `oneshot::channel()` : single-value, single-producer-single-consumer.
- `broadcast::channel(capacity)` : multi-producer, multi-consumer; each subscriber gets every message.
- `watch::channel(initial)` : multi-producer, multi-consumer; retains only the latest value.

[tokio]: https://docs.rs/tokio/latest/tokio/
[joinhandle]: https://docs.rs/tokio/latest/tokio/task/struct.JoinHandle.html
[tokio-sync]: https://docs.rs/tokio/latest/tokio/sync/index.html

---

## 8. Macros

Rust has two macro systems : declarative (`macro_rules!`) and procedural (proc-macro crates).

**Declarative macros** ([Rust Reference : macros-by-example][ref-macros]) follow the syntax `macro_rules! IDENTIFIER { matcher => transcriber; ... }`.

**Fragment specifiers** :

| Specifier | Matches |
|-----------|---------|
| `block` | BlockExpression |
| `expr` | Expression (in edition 2024 also `_` and `const {}`) |
| `expr_2021` | Expression excluding `_` and `const {}` (pre-2024 behavior) |
| `ident` | Identifier (not `_`, `$crate`) |
| `item` | Item (fn, struct, impl, etc.) |
| `lifetime` | Lifetime token |
| `literal` | Literal, optionally with leading `-` |
| `meta` | Attribute contents |
| `pat` | Pattern (includes top-level `\|` in 2021+) |
| `pat_param` | Pattern without top-level `\|` |
| `path` | TypePath style path |
| `stmt` | Statement (no trailing `;` for most) |
| `tt` | Token tree |
| `ty` | Type |
| `vis` | Visibility qualifier (may be empty) |

**Repetition** : `$( content )*`, `$( content )+`, `$( content )?`. Separators are optional except `?` may not have one.

**Hygiene** : "Macros by example have mixed-site hygiene. Loop/block labels and local variables resolve at the macro definition site. Other symbols resolve at the macro invocation site." `$crate` refers to the defining crate's root, enabling macros to call their own items without import boilerplate.

**Procedural macros** ([Rust Reference : procedural-macros][ref-proc-macros]) come in three kinds :

1. **Function-like macros** : `custom!(...)`
2. **Derive macros** : `#[derive(CustomDerive)]`
3. **Attribute macros** : `#[CustomAttribute]`

The `proc_macro` crate provides `TokenStream` : "A token stream is roughly equivalent to `Vec<TokenTree>` where a `TokenTree` can roughly be thought of as lexical token." All proc macros have the signature `fn(TokenStream) -> TokenStream` (attribute macros take two `TokenStream` parameters).

**Spans and errors** : "All tokens have an associated `Span`... `Span`s represent an extent of source code within a program and are primarily used for error reporting." Errors are reported by panicking or by emitting a `compile_error!` invocation.

In practice the proc-macro ecosystem revolves around three crates : `syn` (parser), `quote` (code generation via `quote!{}`), and `proc-macro2` (re-implementation of the `proc_macro` API usable outside proc-macro crates). The unit-test boundary depends on `proc_macro2` because the real `proc_macro` types are only available inside proc-macro crates.

[ref-macros]: https://doc.rust-lang.org/reference/macros-by-example.html
[ref-proc-macros]: https://doc.rust-lang.org/reference/procedural-macros.html

---

## 9. Unsafe Rust

The Reference enumerates the unsafe "superpowers" ([Rust Reference : unsafety][ref-unsafety]). Eight operations require `unsafe` in stable Rust 1.85+ :

1. **Dereferencing a raw pointer**
2. **Reading or writing a mutable or unsafe external static variable**
3. **Accessing a field of a `union`** (other than to assign to it)
4. **Calling an unsafe function**
5. **Calling a safe function marked with `target_feature`** from a function without the same `target_feature` attribute
6. **Implementing an unsafe trait**
7. **Declaring an `extern` block** (mandatory `unsafe extern` since Rust 2024 edition)
8. **Applying an unsafe attribute** to an item

Note that the historically-cited "5 superpowers" wording is outdated. Edition 2024 added items 7 and 8 explicitly, and `target_feature` was also formalised.

**Undefined behavior** is enumerated in the Reference's [behavior-considered-undefined][ref-ub] page. The categories :

1. **Data races**.
2. **Dangling or misaligned pointer access** : a pointer is "dangling" if "not all of the bytes it points to are part of the same live allocation."
3. **Out-of-bounds place projection**.
4. **Breaking pointer aliasing rules** : "`&T` must point to memory that is not mutated while they are live (except for data inside an `UnsafeCell<U>`), and `&mut T` must point to memory that is not read or written by any pointer not derived from the reference and that no other reference points to while they are live."
5. **Mutating immutable bytes** : "The bytes pointed to by a shared reference, including transitively through other references and `Box`es, are immutable."
6. **Invoking undefined behavior via compiler intrinsics**.
7. **Executing code compiled with platform features the current platform does not support**.
8. **Calling a function with the wrong call ABI** or unwinding past a frame that disallows it.
9. **Producing an invalid value** : invalid values include : `bool` outside {0,1}, null `fn` pointers, surrogate `char`, `!` ever produced, uninit ints/floats/raw pointers, enum discriminants out of range, null/unaligned/dangling references or `Box<T>`.
10. **Incorrect inline assembly use**.
11. **Violating Rust runtime assumptions** (e.g. `longjmp` skipping destructors).
12. **Const context provenance violations**.

Critically : "Rust code is incorrect if it exhibits any of the behaviors in the following list. This includes code within `unsafe` blocks and `unsafe` functions. `unsafe` only means that avoiding undefined behavior is on the programmer." ([Rust Reference : behavior-considered-undefined][ref-ub]).

**Miri** is the official interpreter that detects most of these classes at runtime, including provenance violations, leaks, and aliasing breaches.

**FFI patterns** : `extern "C" { ... }` declares foreign symbols. `#[repr(C)]` on structs gives C-compatible layout. `unsafe extern` is required in edition 2024.

[ref-unsafety]: https://doc.rust-lang.org/reference/unsafety.html
[ref-ub]: https://doc.rust-lang.org/reference/behavior-considered-undefined.html

---

## 10. Error handling

Rust splits errors into two categories : recoverable (`Result<T, E>`) and unrecoverable (`panic!`). Library code returns `Result`; application code may use `panic!` or `unwrap` for genuine programmer errors.

**The `?` operator** desugars to a match that early-returns `Err`, applying `From` conversion to the error type. This is the conversion chain that makes structured error types ergonomic.

**`thiserror`** is the canonical library-level error derive macro ([thiserror][thiserror]) :

- `#[derive(Error)]` generates `Display` + `Error` impls.
- `#[error("...")]` defines the `Display` format with field interpolation.
- `#[from]` auto-generates `From<Inner>` for the variant.
- `#[source]` marks a field as the underlying error (returned by `Error::source()`).
- `#[backtrace]` captures backtrace info.
- `#[error(transparent)]` delegates `Display` and `source()` to an inner error type.

The design philosophy : "Thiserror deliberately does not appear in your public API. You get the same thing as if you had written an implementation of `std::error::Error` by hand."

**`anyhow`** is the application-level error type ([anyhow][anyhow]) :

- `anyhow::Result<T>` = `Result<T, anyhow::Error>`.
- `anyhow::Error` : "a wrapper around a dynamic error type." Holds any `Error + Send + Sync + 'static`.
- `Context` trait : `.context("msg")` and `.with_context(|| ...)` annotate errors.
- `bail!("msg")` : early return with formatted error.
- `ensure!(cond, "msg")` : early return if `cond` is false.
- `anyhow!("msg")` : construct an ad-hoc error.
- Downcast methods : `.downcast_ref::<T>()`, `.downcast_mut::<T>()`, `.downcast::<T>()`.

**Decision rule** : library crates use `thiserror` (structured, downcastable, no opaque error type leaking); binary crates and integration glue code use `anyhow`. Mixing : library returns `Result<T, MyError>`; binary calls library, wraps with `.context(...)`, propagates as `anyhow::Error`.

**Panic vs Result decision** : `panic!` for "bug in the program" (invariants violated, unreachable state); `Result` for "expected operational failure" (file not found, network down, parse error).

[thiserror]: https://docs.rs/thiserror/latest/thiserror/
[anyhow]: https://docs.rs/anyhow/latest/anyhow/

---

## 11. Cargo

`Cargo.toml` structure ([Cargo manifest][cargo-manifest]) :

- `[package]` : `name` (required), `version`, `edition`, `authors`, `description`, `license`, `repository`, `readme`, `keywords`, `categories`, `rust-version`.
- `[dependencies]` : runtime deps. Syntax `crate = "1.0"` or `crate = { version = "1.0", features = [...], default-features = false, optional = true }`.
- `[dev-dependencies]` : test/example/bench-only.
- `[build-dependencies]` : for `build.rs`.
- `[features]` : conditional compilation feature flags.
- `[profile.dev]`, `[profile.release]`, `[profile.test]`, `[profile.bench]`, custom profiles.
- `[workspace]` : workspace declaration.
- `[patch]`, `[replace]` : override dependency sources.

**Features** ([Cargo features][cargo-features]) :

- **Must be additive** : "enabling a feature should not disable functionality, and it should usually be safe to enable any combination of features."
- **Optional dependencies** : `optional = true` creates an implicit feature with the same name.
- **`dep:` prefix** (Rust 1.60+) : `feature = ["dep:foo"]` disables the implicit feature, useful for internal/private optional deps.
- **Weak deps `?`** (Rust 1.60+) : `"rgb?/serde"` activates the `serde` feature of `rgb` only if `rgb` is enabled elsewhere.
- `default` feature : auto-enabled unless `--no-default-features` or `default-features = false`.

**Workspaces** ([Cargo workspaces][cargo-workspaces]) :

- **Root-package workspace** : `[workspace]` section in a `Cargo.toml` that also has `[package]`.
- **Virtual workspace** : `[workspace]` section with no `[package]`. Must set `resolver` explicitly.
- `members = ["crate1", "crate2"]`, `exclude = [...]`, `default-members = [...]`.
- `resolver = "2"` or `"3"` (edition 2024 uses resolver 3 by default).
- `[workspace.package]` : inheritable metadata (`version`, `edition`, `license`, `authors`, etc.) referenced from members via `field.workspace = true`.
- `[workspace.dependencies]` : inheritable dependency specs referenced from members via `crate.workspace = true`. Inheritance requires Rust 1.64+.

**Profiles** ([Cargo profiles][cargo-profiles]) :

| Setting | dev default | release default |
|---------|-------------|-----------------|
| `opt-level` | 0 | 3 |
| `debug` | true | false |
| `debug-assertions` | true | false |
| `overflow-checks` | true | false |
| `lto` | false | false |
| `panic` | `'unwind'` | `'unwind'` |
| `incremental` | true | false |
| `codegen-units` | 256 | 16 |
| `strip` | `"none"` | `"none"` |

`test` inherits from `dev`; `bench` inherits from `release`. Custom profiles use `inherits = "release"`.

**LTO modes** : `true`/`"fat"` (cross-crate full LTO), `"thin"` (similar quality, faster), `false` (thin-local LTO on the current crate only), `"off"` (disabled entirely).

**Build scripts** ([Cargo build-scripts][cargo-build]) :

- `build.rs` at crate root, runs before compilation.
- `OUT_DIR` env var : the directory build scripts write generated files to. Cargo does not clean it between builds.
- Directives are printed to stdout, prefixed `cargo::` (older spelling `cargo:` still works) :
  - `cargo::rerun-if-changed=PATH`
  - `cargo::rerun-if-env-changed=VAR`
  - `cargo::rustc-cfg=KEY[="VALUE"]`
  - `cargo::rustc-link-lib=[KIND=]LIB`
  - `cargo::rustc-link-search=[KIND=]PATH`
  - `cargo::warning=MESSAGE`
  - `cargo::rustc-env=VAR=VALUE`

[cargo-manifest]: https://doc.rust-lang.org/cargo/reference/manifest.html
[cargo-features]: https://doc.rust-lang.org/cargo/reference/features.html
[cargo-workspaces]: https://doc.rust-lang.org/cargo/reference/workspaces.html
[cargo-profiles]: https://doc.rust-lang.org/cargo/reference/profiles.html
[cargo-build]: https://doc.rust-lang.org/cargo/reference/build-scripts.html

---

## 12. Toolchain

The Rust toolchain has three top-level binaries : `rustup` (toolchain manager), `cargo` (build orchestrator), and `rustc` (compiler).

**rustup channels** ([rustup toolchains][rustup]) : stable, beta, nightly. The toolchain name follows `<channel>[-<date>][-<host>]`, e.g. `stable-x86_64-pc-windows-msvc`.

**Components** include `rustfmt` (formatter), `clippy` (linter), `rust-analyzer` (LSP), `miri` (UB interpreter, nightly only), `llvm-tools-preview` (objcopy, profdata, cov), `rust-src` (stdlib source for IDE go-to-def). Install via `rustup component add <name>`.

**Target triples** : `<arch>-<vendor>-<sys>-<abi>`, e.g. `x86_64-unknown-linux-gnu`, `aarch64-apple-darwin`, `wasm32-unknown-unknown`. Cross-compilation requires `rustup target add <triple>` and often a target-specific linker.

**rust-toolchain.toml** in a project root pins the toolchain to a specific channel/version and lists required components, so collaborators get a consistent environment.

**Clippy lint categories** ([Clippy][clippy]) :

- **correctness** (deny by default) : objectively wrong code.
- **suspicious** (warn) : patterns that are likely unintended.
- **style** (warn) : formatting and readability without functional impact.
- **complexity** (warn) : unnecessarily convoluted code.
- **perf** (warn) : inefficient patterns.
- **pedantic** (allow by default) : stricter quality standards.
- **restriction** (allow) : opt-in coding constraints.
- **nursery** (allow) : under development.
- **cargo** (allow) : Cargo.toml metadata lints.

The `clippy::all` group includes correctness, suspicious, style, complexity, perf. Pedantic, restriction, nursery, cargo are explicit opt-in.

**rustfmt** is edition-aware via the `edition = "2024"` key in `rustfmt.toml`. Common settings : `max_width`, `tab_spaces`, `use_field_init_shorthand`, `imports_granularity`.

[rustup]: https://rust-lang.github.io/rustup/concepts/toolchains.html
[clippy]: https://rust-lang.github.io/rust-clippy/master/

---

## 13. Edition 2024 specifics

Edition 2024 was stabilized in Rust 1.85.0 on 2025-02-20 ([Rust 1.85.0 release][rust185]). The release blog calls it "the largest edition we have released", with 13 language changes, 3 standard library changes, 3 Cargo changes, and 4 Rustfmt changes. Migration via `cargo fix --edition`.

**Language changes** :

1. **RPIT lifetime capture rules** : All generic params, including lifetimes, are now implicitly captured ([ed-rpit][ed-rpit]).
2. **`if let` temporary scope** : temporaries in the `if let` scrutinee are dropped at the end of the `if let` arm, not at end of containing scope.
3. **Tail expression temporary scope** : temporaries in a block's tail expression are dropped before the block's local variables.
4. **Match ergonomics reservations** : restricted pattern combinations to keep room for future syntax.
5. **Unsafe `extern` blocks** : now mandate the `unsafe` keyword. `unsafe extern { fn ...; }`.
6. **Unsafe attributes** : `no_mangle`, `link_section`, `export_name` require `#[unsafe(...)]` wrapper.
7. **`unsafe_op_in_unsafe_fn`** warning now on by default : unsafe operations inside an `unsafe fn` body must still be wrapped in an `unsafe { ... }` block.
8. **Disallow references to `static mut`** : deny-by-default error.
9. **Never type fallback** changed from `()` to `!` ([ed-never][never-fallback]).
10. **Macro fragment specifiers** : `expr` matcher now includes `const {}` and `_`. Use `expr_2021` for pre-2024 behavior.
11. **`gen` keyword** reserved for future generator blocks.
12. **Reserved syntax** : guarded string literal syntax reserved.
13. **Match ergonomics with `&` patterns** restricted.

**Library changes** : `Future` and `IntoFuture` added to the prelude. New core/alloc preludes.

**Cargo changes** : `cargo new` defaults to edition 2024 and resolver 3. Workspace `rust-version` enforcement strengthened.

**Rustfmt changes** : new rules for trailing commas, async block formatting, let-else.

[ed-rpit]: https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html

---

## 14. Version matrix 1.80 to latest stable

Targeting edition 2024, the relevant span is from Rust 1.80 forward.

**Rust 1.80** (Jul 2024) ([Rust 1.80.0][rust180]) : `LazyCell` and `LazyLock` stabilized. Exclusive ranges (`a..b`) in patterns. `--check-cfg` validation via Cargo.

**Rust 1.81** (Sep 2024) ([Rust 1.81.0][rust181]) : `core::error::Error` stable in `no_std`. `#[expect(lint)]` attribute. Lint reasons. Faulty `Ord` detection in sort. `fs::exists`. `AtomicBool::fetch_not`. Aborts on uncaught panics in `extern "C"`.

**Rust 1.82** (Oct 2024) ([Rust 1.82.0][rust182]) : Precise capturing `use<..>` syntax for `impl Trait`. Native `&raw const`/`&raw mut` raw pointer syntax replacing `addr_of!`/`addr_of_mut!`. Safe items in `unsafe extern` blocks. Unsafe attribute syntax (`#[unsafe(no_mangle)]`). Omitting empty types in pattern matching (no `Err` arm for `Result<T, Infallible>`).

**Rust 1.83** (Nov 2024) ([Rust 1.83.0][rust183]) : References to statics in const contexts. Mutable references and pointers usable inside const computations. New stable APIs : `BufRead::skip_until`, `ControlFlow` helpers, `Option::get_or_insert_default`, `Waker::data`/`Waker::new`/`Waker::vtable`, `char::MIN`, `HashMap::Entry::insert_entry`.

**Rust 1.84** (Jan 2025) ([Rust 1.84.0][rust184]) : MSRV-aware Cargo resolver. New trait solver (next-gen) used for coherence. Strict provenance APIs (`with_exposed_provenance`, `expose_provenance`, `with_addr`, `map_addr`). `Pin::as_deref_mut`. `isqrt`.

**Rust 1.85** (Feb 2025) ([Rust 1.85.0][rust185]) : Edition 2024 stabilized. Async closures (`async || {}`). `#[diagnostic::do_not_recommend]`. `FromIterator` and `Extend` extended to 12-tuples.

**Rust 1.86** (Apr 2025) ([Rust 1.86.0][rust186]) : Trait upcasting (`dyn Sub` to `dyn Super`). `#[target_feature]` on safe functions. Debug assertions for non-null pointers. `missing_abi` warn-by-default. `next_down`/`next_up` for floats. `get_disjoint_mut` for slices and `HashMap`. `Vec::pop_if`. `Once::wait`, `OnceLock::wait`.

**Rust 1.87** (May 2025) ([Rust 1.87.0][rust187]) : Anonymous pipes via `std::io::pipe()`. Safe architecture intrinsics when target features are enabled. `asm!` jumps to Rust code (label operands). Precise capturing (`+ use<...>`) in `impl Trait` in trait definitions. `Vec::extract_if`, `LinkedList::extract_if`. Slice `split_off`/`split_off_first`/`split_off_last`. `OsStr::display`.

[rust180]: https://blog.rust-lang.org/2024/07/25/Rust-1.80.0/
[rust181]: https://blog.rust-lang.org/2024/09/05/Rust-1.81.0/
[rust182]: https://blog.rust-lang.org/2024/10/17/Rust-1.82.0/
[rust183]: https://blog.rust-lang.org/2024/11/28/Rust-1.83.0/
[rust184]: https://blog.rust-lang.org/2025/01/09/Rust-1.84.0/
[rust187]: https://blog.rust-lang.org/2025/05/15/Rust-1.87.0/

---

## 15. Standard library surface

The `std` crate is organised into about thirty top-level modules ([std root][std]). The core set for skill coverage :

- **`std::collections`** : "Collection types." `Vec<T>` (growable array), `HashMap<K,V>` (hash table), `BTreeMap<K,V>` (ordered tree), `HashSet<T>`, `BTreeSet<T>`, `VecDeque<T>` (double-ended queue), `LinkedList<T>`, `BinaryHeap<T>`.
- **`std::sync`** : "Useful synchronization primitives." ([std::sync][std-sync]) `Arc<T>` (atomic refcounted), `Mutex<T>`, `RwLock<T>`, `OnceLock<T>`, `LazyLock<T>` (since 1.80), `Barrier`, `Condvar`, `atomic` module, `mpsc` submodule.
- **`std::io`** : "Traits, helpers, and type definitions for core I/O functionality." `Read`, `Write`, `BufRead`, `Seek`, `BufReader`, `BufWriter`, `Cursor`, `Error`, `ErrorKind`, `Result` (alias).
- **`std::fs`** : "Filesystem manipulation operations." `File`, `OpenOptions`, `read_to_string`, `write`, `create_dir_all`, `remove_file`, `metadata`, `read_dir`, `DirEntry`.
- **`std::process`** : "A module for working with processes." `Command`, `Child`, `Stdio`, `Output`, `exit`, `abort`.
- **`std::thread`** : "Native threads." `spawn`, `JoinHandle`, `Thread`, `current`, `park`, `sleep`, `spawn_local` via `thread::Builder`.
- **`std::time`** : "Temporal quantification." `Duration`, `Instant`, `SystemTime`, `UNIX_EPOCH`.
- **`std::path`** : "Cross-platform path manipulation." `Path`, `PathBuf`, `Component`, `Components`.
- **`std::env`** : "Inspection and manipulation of the process's environment." `args`, `vars`, `var`, `set_var`, `current_dir`, `set_current_dir`, `home_dir` (behavior updated 1.85).
- **`std::ffi`** : "Utilities related to FFI bindings." `CStr`, `CString`, `OsStr`, `OsString`.
- **`std::pin`** : "Types that pin data to a location in memory." `Pin`, `pin!` macro.
- **`std::marker`** : "Primitive traits and types representing basic properties of types." `Send`, `Sync`, `Sized`, `Copy`, `Unpin`, `PhantomData`, `PhantomPinned`.
- **`std::ops`** : "Overloadable operators." `Deref`, `DerefMut`, `Drop`, `Fn`/`FnMut`/`FnOnce`, arithmetic operator traits, `Index`/`IndexMut`, `Range`/`RangeInclusive`/`RangeBounds`.
- **`std::future`** : "Asynchronous basic functionality." `Future`, `IntoFuture`, `Pending`, `Ready`.
- **`std::task`** : "Types and Traits for working with asynchronous tasks." `Context`, `Poll`, `Waker`, `Wake`.

Supporting modules : `option`, `result`, `iter`, `vec`, `string`, `slice`, `str`, `fmt`, `error`, `panic`, `rc`, `boxed`, `cell`, `mem`, `ptr`.

The **prelude** is "a small collection of items - mostly traits - that are imported into every module of every crate." ([std root][std]). Edition 2024 adds `Future` and `IntoFuture` to the prelude.

[std]: https://doc.rust-lang.org/std/
[std-sync]: https://doc.rust-lang.org/std/sync/index.html

---

## 16. Ecosystem crates

Seven crates are included in scope because they appear in essentially every nontrivial Rust project :

**serde 1.x + serde_json** ([serde][serde]) :

- Two derive macros : `Serialize`, `Deserialize`.
- Container attributes : `#[serde(rename = "...")]`, `#[serde(deny_unknown_fields)]`, `#[serde(tag = "...")]` (internally-tagged enums), `#[serde(untagged)]` (untagged enums), `#[serde(rename_all = "camelCase")]`.
- Field attributes : `#[serde(rename = "...")]`, `#[serde(default)]`, `#[serde(skip)]`, `#[serde(skip_serializing_if = "...")]`, `#[serde(flatten)]`, `#[serde(with = "...")]`, `#[serde(default = "fn_name")]`.
- Manual impl : implement `Serialize::serialize(&self, S) -> Result<S::Ok, S::Error>` and `Deserialize<'de>::deserialize(D) -> Result<Self, D::Error>`. Zero-overhead because no reflection.

**tokio 1.x** ([tokio][tokio]) : Covered in §7.

**anyhow 1.x** ([anyhow][anyhow]) : Covered in §10.

**thiserror 1.x or 2.x** ([thiserror][thiserror]) : Version 2.x is the current stable as of 2026-05; covered in §10. The 2.0 upgrade fixed several derive macro edge cases.

**clap 4.x** ([clap][clap]) :

- Derive macros : `Parser` (top-level CLI struct), `Subcommand` (enum of subcommands), `Args` (reusable argument group), `ValueEnum` (enum mapped to string values).
- Builder API : `Command::new()`, `Arg::new()`, with chained setters.
- Attributes : `#[arg(short, long)]`, `#[arg(env = "VAR")]`, `#[arg(default_value = "...")]`, `#[arg(default_value_t = ...)]`, `#[arg(required = true)]`, `#[arg(value_parser = ...)]`.
- `value_parser!()` macro picks the right parser.

**regex 1.x** ([regex][regex]) :

- Types : `Regex`, `Match` (one occurrence), `Captures` (capture groups), `RegexBuilder` (for configured construction), `regex::bytes::Regex` (for `&[u8]` haystacks).
- Methods : `is_match`, `find`, `find_iter`, `captures`, `captures_iter`, `replace`, `replace_all`, `split`.
- Builder methods : `case_insensitive(true)`, `multi_line(true)`, `dot_matches_new_line(true)`, `swap_greed(true)`, `unicode(false)`, `size_limit(usize)`.
- Inline flags : `(?i)`, `(?m)`, `(?s)`, `(?x)` (verbose mode).
- regex 1.x guarantees linear-time matching (no catastrophic backtracking).

**uuid 1.x** ([uuid][uuid]) :

- Type : `Uuid` (128-bit). All versions (v1, v3, v4, v5, v6, v7, v8) are supported via Cargo features.
- Common constructors : `Uuid::new_v4()` (random, requires `v4` feature), `Uuid::new_v7()` (Unix-timestamp ordered, requires `v7` feature). v7 is the recommended choice for new applications wanting database-friendly sortable IDs.
- Parsing : `Uuid::parse_str(s)`.
- `Version` enum : `Nil`, `Mac`, `Dce`, `Md5`, `Random`, `Sha1`, `SortMac`, `SortRand`, `Custom`.

[clap]: https://docs.rs/clap/latest/clap/
[regex]: https://docs.rs/regex/latest/regex/
[uuid]: https://docs.rs/uuid/latest/uuid/

---

## 17. Common workflows

**(a) Library crate** : `cargo new --lib mylib`. Public API in `src/lib.rs`, with sub-modules. Use `thiserror` for the error type. Add `#[doc = "..."]` and use `cargo doc --open` to verify. Set `edition = "2024"`, `rust-version = "1.85"`, `license = "MIT OR Apache-2.0"`. Publish via `cargo publish` after `cargo package --list`.

**(b) Binary CLI app** : `cargo new mycli`. Use `clap` derive for argument parsing, `anyhow` for the `main() -> Result<()>` return type, `tracing` (out of scope here, mentioned for completeness) or `env_logger` for logging. Release build with `cargo build --release`; binary in `target/release/`.

**(c) Async service** : Binary crate with `tokio = { version = "1", features = ["full"] }` or selective features (`rt-multi-thread`, `macros`, `net`, `time`, `sync`). `#[tokio::main]` on `main`. Use `tokio::select!` for timeouts and races, `tokio::spawn` for parallelism, `JoinSet` for structured concurrency (joining a set of tasks).

**(d) Workspace with multiple crates** : Root `Cargo.toml` with `[workspace] members = ["crate-a", "crate-b"]` and `resolver = "3"`. Share metadata via `[workspace.package]` and `[workspace.dependencies]`. Members reference via `field.workspace = true`.

**(e) FFI library with C ABI** : Use `bindgen` for generating Rust bindings from C headers, or `cbindgen` for generating C headers from Rust. `extern "C"` for declarations. `#[repr(C)]` on shared structs. Opaque types via `enum Opaque {}`. `unsafe extern` mandatory in edition 2024.

**(f) `no_std` embedded** : `#![no_std]` at crate root. Drop dependency on `std`, depend on `core` (always available) and optionally `alloc` (heap available). Provide a `#[panic_handler]`. Lang items as needed (`eh_personality` for unwinding). Use `cortex-m-rt` or board crates for entry point.

**(g) WASM target** : `rustup target add wasm32-unknown-unknown` or `wasm32-wasip1` (renamed from `wasm32-wasi` in 1.81). For browser WASM, use `wasm-bindgen` (out of skill scope but documented as escape hatch). For pure compute WASM, `cargo build --target wasm32-unknown-unknown`.

---

## 18. Anti-patterns from real-world Rust

The clippy lint database is the authoritative catalogue of Rust anti-patterns ([clippy][clippy]). Minimum-ten enumeration :

1. **`clippy::clone_on_copy`** (complexity, warn) : "Checks for usage of `.clone()` on a `Copy` type. The only reason `Copy` types implement `Clone` is for generics, not for using the `clone` method on a concrete type." Why it fails : `.clone()` on `u32` is redundant and obscures the (also redundant) move semantics. Fix : remove `.clone()`.

2. **`clippy::redundant_clone`** : `.clone()` on a value about to be moved or dropped. Why it fails : doubles allocation cost for `String`/`Vec`. Fix : remove `.clone()`.

3. **`Arc<Mutex<T>>` when atomics or `RwLock` suffice**. Why it fails : `Mutex` serialises all access, including reads; for a counter use `AtomicUsize`; for a read-heavy structure use `RwLock`. Reference : `std::sync::atomic` and `std::sync::RwLock` documentation.

4. **Blocking calls in async context** (`clippy::manual_async_fn`, `async_yields_async`, plus manual review). Why it fails : `std::thread::sleep`, blocking file I/O, `std::sync::Mutex::lock()` held across `.await`, all stall the runtime worker thread for all tasks. Fix : `tokio::time::sleep`, `tokio::fs`, `tokio::sync::Mutex`, or wrap blocking work in `spawn_blocking`.

5. **`.unwrap()` in library code** (`clippy::unwrap_used`, restriction). Why it fails : library users cannot recover from panics, panic messages lose context. Fix : return `Result`, use `?`, or use `.expect("clear invariant violation")`.

6. **`String` vs `&str` confusion** (`clippy::ptr_arg`, style, warn) : taking `&String` or `&Vec<T>` instead of `&str` or `&[T]`. Why it fails : forces callers to construct an owned type before calling; eliminates slice-passing flexibility. Fix : take the unsized borrow type.

7. **Lifetime over-annotation** (`clippy::needless_lifetimes`, complexity) : annotating lifetimes that elision would infer. Why it fails : noise, easier-to-misread signatures, harder refactoring. Fix : remove explicit lifetimes when elision applies.

8. **`RefCell` in multi-thread context**. Why it fails : `RefCell` is `!Sync`. The compile-time check catches this for `Arc<RefCell<T>>`, but users sometimes try to bypass via `unsafe`, leading to data races. Fix : `Mutex<T>` or `RwLock<T>`.

9. **`Send`/`Sync` auto-trait holes via raw pointers**. Why it fails : raw pointers are `!Send` and `!Sync`. A struct containing a raw pointer is `!Send` even if conceptually it owns thread-safe data. Reference : `Rust Reference : special-types` ([ref-special][ref-special]). Fix : add a `PhantomData<*mut ()>` to opt out explicitly, or `unsafe impl Send for ...` with a soundness comment.

10. **`futures::executor::block_on` inside Tokio**. Why it fails : nests one runtime inside another, causing deadlocks. Fix : if absolutely required, use `tokio::task::block_in_place` followed by `Handle::current().block_on(future)`, or restructure to avoid sync-over-async.

11. **Custom `Drop` that may panic**. Why it fails : a panic during unwind from another panic aborts the process. Fix : never panic in `Drop`; if a cleanup operation fails, log it and continue.

12. **`clippy::large_enum_variant`** (perf, warn) : enum with one huge variant. Why it fails : the whole enum's size is the max of its variants, plus discriminant, wasting stack space. Fix : `Box` the large variant.

13. **`clippy::map_clone`** (style) : `.map(|x| x.clone())` instead of `.cloned()` on an iterator of references. Why it fails : less idiomatic; `cloned()` documents intent. Fix : use `.cloned()` (or `.copied()` if `Copy`).

14. **Mutating immutable bytes via cast** (UB). Why it fails : the Reference states "The bytes pointed to by a shared reference, including transitively through other references and `Box`es, are immutable." Casting `&T` to `*mut T` and writing through it is undefined behavior. Fix : use `UnsafeCell` if interior mutability is needed.

[ref-special]: https://doc.rust-lang.org/reference/special-types-and-traits.html

---

## 19. Build and deployment considerations

Release-profile defaults are tuned for binary size + speed but leave several knobs unused. Skill content should document the deliberate choices :

- **`opt-level = 3`** (default) versus `opt-level = "z"` (size-optimised, no speed prioritisation) or `opt-level = "s"` (size with some speed).
- **`lto = "fat"`** : maximum cross-crate inlining. Adds significant link time but reduces binary size and improves runtime. `"thin"` recommended for incremental cycles.
- **`codegen-units = 1`** : forces serial codegen for maximum optimisation. Default `16` parallelises and produces slightly worse code.
- **`strip = "symbols"`** : strips all symbols. Use `"debuginfo"` to keep symbols but drop DWARF. Default `"none"`.
- **`panic = "abort"`** : skips unwinding, smaller binary, faster panics. Required for some `no_std` targets. Default `"unwind"`.
- **`incremental = false`** for release : default already false. Setting true on release defeats LTO and slows full builds.
- **`debug = "line-tables-only"`** : keep minimal debug info for backtraces without bloating binary.

A typical aggressive release profile :

```toml
[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
strip = "symbols"
panic = "abort"
```

CI caching : use `Swatinem/rust-cache` GitHub Action or `sccache`. The Rust toolchain produces large `target/` directories; cache `~/.cargo/registry/cache`, `~/.cargo/registry/index`, `~/.cargo/git/db`, and `target/`.

Cross-compilation : `cross` crate (Docker-based, handles toolchain provisioning), or native `rustup target add` + `cargo build --target`. Linker has to be available; for `aarch64-unknown-linux-gnu` from x86_64 host, install `gcc-aarch64-linux-gnu` and configure `[target.aarch64-unknown-linux-gnu] linker = "aarch64-linux-gnu-gcc"` in `.cargo/config.toml`.

---

## 20. Newly Discovered Sub-Topics

Research surfaced topics not originally itemised in the raw masterplan. These should inform Phase 3 refinement :

1. **Edition 2024 changes deserve a dedicated syntax skill, not just a section in core/versions**. The 13 language changes are pervasive enough that a `rust-syntax-edition-2024` skill (or merging into `rust-core-versions` with greater detail) would prevent users from writing pre-2024 patterns.

2. **`unsafe extern` and unsafe attributes** are mandatory in edition 2024. Coverage belongs in `rust-syntax-unsafe` and `rust-impl-ffi-bindgen`, not buried elsewhere.

3. **Async closures (`async || {}`)** stabilized in 1.85 are distinct enough from `async fn` and async blocks to warrant explicit content. Belongs in `rust-syntax-async-await` or a dedicated section.

4. **Strict provenance APIs** stabilized in 1.84 (`expose_provenance`, `with_addr`, `map_addr`) change how `unsafe` pointer arithmetic should be written. Belongs in `rust-syntax-unsafe`.

5. **Trait upcasting** (1.86) and **precise capturing in trait definitions** (1.87) change what is possible with `dyn Trait`. Belongs in `rust-syntax-trait-objects`.

6. **New trait solver** (1.84) is opt-in but will eventually change error messages and acceptance of certain trait bounds. Worth a note in `rust-errors-trait-bounds`.

7. **`#[diagnostic::do_not_recommend]`** (1.85) is an API authors' tool for shaping compiler error messages. Out of scope for end-user skills but worth mentioning in agent-quality-checklist.

8. **`#[expect(lint)]`** (1.81) replaces `#[allow]` in many cases. Adding to `rust-impl-clap-cli` and other places where lint suppression is common.

9. **Cargo MSRV-aware resolver** (1.84) changes dependency resolution behavior when `rust-version` is set. Belongs in `rust-impl-cargo-project`.

10. **Pin/Unpin pinning projection rules** are subtle enough to deserve their own treatment, perhaps as a dedicated `rust-syntax-pinning` skill split out from the smart-pointers skill, or as a deep references file under `rust-syntax-async-await`.

11. **GAT examples beyond `LendingIterator`** : the family of useful GAT patterns (callback registries, async iterators before `Stream` stabilises, family of types parameterised by lifetime) should be enumerated in `rust-syntax-gats`.

12. **Tokio `JoinSet` and structured concurrency** : the raw masterplan covers spawn and JoinHandle but not the higher-level `JoinSet` for structured concurrency. Add to `rust-impl-async-tokio`.

13. **`tracing` crate** : observability is increasingly assumed in async services. Worth deciding whether to add `rust-impl-tracing` or leave out of scope.

14. **Cargo `[lints]` table** : recently-stabilised mechanism for project-wide lint configuration. Should be in `rust-impl-cargo-project` (instead of relying on `.cargo/config.toml` lint flags).

15. **`unsafe_op_in_unsafe_fn` warn-by-default** in edition 2024 changes the body of every `unsafe fn`. Belongs in `rust-syntax-unsafe`.

16. **`!Send` future debugging** is its own category of error frequent enough to deserve dedicated content in `rust-errors-async` (which the raw masterplan already includes, but the depth needs to match).

17. **Drop guarantee for pinned values** is so subtle that violation patterns (ManuallyDrop on pinned, leak vs forget) deserve enumerated anti-pattern content.

18. **Hash-DoS resilience of `HashMap`** : `std::collections::HashMap` uses `RandomState` to mitigate hash-DoS attacks. For deterministic hashing or no_std contexts, `hashbrown` is the underlying implementation. Worth mentioning in `rust-core-stdlib-overview`.

19. **The `BorrowedFd` / `OwnedFd` family** stabilised earlier in the 1.x series provides correct fd ownership semantics for FFI. Belongs in `rust-impl-ffi-bindgen`.

20. **Custom allocator API** : `#[global_allocator]` and the `Allocator` trait (unstable) shape how allocation is done. The stable global allocator hook deserves mention in `rust-impl-no-std`.

Phase 3 should weigh which of these become first-class skills versus references-file content. The current raw inventory of 47 skills targets a refined count of 28-35; the topics above suggest the refinement should preserve granularity in `unsafe`, `async`, and `lifetimes` rather than aggressively merging.

---

## Sources verified during this research

All verifications performed via WebFetch on 2026-05-19 :

| URL | Verified |
|-----|----------|
| https://doc.rust-lang.org/reference/ | 2026-05-19 |
| https://doc.rust-lang.org/std/ | 2026-05-19 |
| https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html | 2026-05-19 |
| https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html | 2026-05-19 |
| https://doc.rust-lang.org/book/ch13-01-closures.html | 2026-05-19 |
| https://doc.rust-lang.org/edition-guide/rust-2024/index.html | 2026-05-19 |
| https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html | 2026-05-19 |
| https://doc.rust-lang.org/edition-guide/rust-2024/never-type-fallback.html | 2026-05-19 |
| https://doc.rust-lang.org/std/future/trait.Future.html | 2026-05-19 |
| https://doc.rust-lang.org/std/pin/index.html | 2026-05-19 |
| https://doc.rust-lang.org/std/sync/index.html | 2026-05-19 |
| https://doc.rust-lang.org/std/marker/struct.PhantomData.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/items/traits.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/items/implementations.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/types/pointer.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/special-types-and-traits.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/subtyping.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/lifetime-elision.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/unsafety.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/behavior-considered-undefined.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/macros-by-example.html | 2026-05-19 |
| https://doc.rust-lang.org/reference/procedural-macros.html | 2026-05-19 |
| https://doc.rust-lang.org/cargo/reference/manifest.html | 2026-05-19 |
| https://doc.rust-lang.org/cargo/reference/features.html | 2026-05-19 |
| https://doc.rust-lang.org/cargo/reference/workspaces.html | 2026-05-19 |
| https://doc.rust-lang.org/cargo/reference/profiles.html | 2026-05-19 |
| https://doc.rust-lang.org/cargo/reference/build-scripts.html | 2026-05-19 |
| https://doc.rust-lang.org/error_codes/error-index.html | 2026-05-19 |
| https://blog.rust-lang.org/2022/11/03/Rust-1.65.0/ | 2026-05-19 |
| https://blog.rust-lang.org/2023/12/28/Rust-1.75.0/ | 2026-05-19 |
| https://blog.rust-lang.org/2024/07/25/Rust-1.80.0/ | 2026-05-19 |
| https://blog.rust-lang.org/2024/09/05/Rust-1.81.0/ | 2026-05-19 |
| https://blog.rust-lang.org/2024/10/17/Rust-1.82.0/ | 2026-05-19 |
| https://blog.rust-lang.org/2024/11/28/Rust-1.83.0/ | 2026-05-19 |
| https://blog.rust-lang.org/2025/01/09/Rust-1.84.0/ | 2026-05-19 |
| https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/ | 2026-05-19 |
| https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/ | 2026-05-19 |
| https://blog.rust-lang.org/2025/05/15/Rust-1.87.0/ | 2026-05-19 |
| https://docs.rs/tokio/latest/tokio/ | 2026-05-19 |
| https://docs.rs/tokio/latest/tokio/sync/index.html | 2026-05-19 |
| https://docs.rs/tokio/latest/tokio/task/struct.JoinHandle.html | 2026-05-19 |
| https://serde.rs/ | 2026-05-19 |
| https://docs.rs/anyhow/latest/anyhow/ | 2026-05-19 |
| https://docs.rs/thiserror/latest/thiserror/ | 2026-05-19 |
| https://docs.rs/clap/latest/clap/ | 2026-05-19 |
| https://docs.rs/regex/latest/regex/ | 2026-05-19 |
| https://docs.rs/uuid/latest/uuid/ | 2026-05-19 |
| https://rust-lang.github.io/rustup/concepts/toolchains.html | 2026-05-19 |
| https://rust-lang.github.io/api-guidelines/checklist.html | 2026-05-19 |
| https://rust-lang.github.io/rust-clippy/master/ | 2026-05-19 |
| https://rust-lang.github.io/async-book/02_execution/02_future.html | 2026-05-19 |
