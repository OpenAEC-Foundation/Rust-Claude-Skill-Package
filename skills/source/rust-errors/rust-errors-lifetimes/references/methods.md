# rust-errors-lifetimes: reference: rules and APIs

Authoritative reference material for lifetime error diagnosis. All content verified against the official Rust documentation.

---

## The three lifetime elision rules (verbatim from the Rust Reference)

When an output lifetime is elided, the compiler applies these rules in order. If after all three any output lifetime is still unassigned, the compiler emits `E0106`.

1. **Distinct lifetime parameters**
   > Each elided lifetime in the parameters becomes a distinct lifetime parameter.

2. **Single input lifetime to output**
   > If there is exactly one lifetime used in the parameters (elided or not), that lifetime is assigned to all elided output lifetimes.

3. **Receiver lifetime in methods**
   > If the receiver has type `&Self` or `&mut Self`, then the lifetime of that reference to `Self` is assigned to all elided output lifetime parameters.

Key facts:

- Elision applies **only to function signatures**, never to type definitions. A struct field `x: &str` always needs an explicit `<'a>` plus `&'a str`.
- Rule 2 fires when there is exactly one input lifetime. Two or more input references without a `&self` receiver leaves the output unassigned -> `E0106`.
- Rule 3 makes methods convenient: `fn name(&self) -> &str` works because the output borrows `self`.

Source: https://doc.rust-lang.org/reference/lifetime-elision.html

---

## `&'static T` versus `T: 'static`: never confuse them

These look similar and mean very different things.

| Form | Meaning | Example that satisfies it |
|------|---------|---------------------------|
| `&'static T` | A **reference** valid for the entire program. | A `&str` literal; a `&'static` to a leaked or static value. |
| `T: 'static` | A **bound**: any references *inside* `T` outlive the program. Owned data trivially satisfies it. | `String`, `Vec<u8>`, `i32`, they borrow from nothing, so the bound holds. |

Consequence for error fixing:

- `T: 'static` does NOT mean "lives forever as a reference"; an owned `String` is `'static` because it has no internal borrows. So a `'static` *bound* on a generic is often correct and harmless.
- `&'static T` *is* the over-constraining form. Adding `&'static` to a parameter or return type forces all callers to supply program-lifetime references. This is the trap behind the reflexive-`'static` anti-pattern.

When the compiler suggests `'static`, check which of the two it means before accepting.

---

## Higher-Ranked Trait Bounds (HRTB): `for<'a>`

`for<'a> Fn(&'a T)` quantifies over **all** lifetimes: the bound says "this closure works for any input lifetime, chosen by the caller at each call site."

Required when:

- A function takes a closure/function pointer that itself receives a reference, and the closure must accept references of *any* lifetime, not one fixed lifetime.
- The closure's input lifetime is shorter than, and unrelated to, the surrounding function's lifetimes.

```rust
// The closure must accept a &str of ANY lifetime, decided per call.
fn apply<F>(f: F) where F: for<'a> Fn(&'a str) -> usize {
    let local = String::from("temp");
    let _ = f(&local);          // a short-lived borrow
    let _ = f("static literal"); // a 'static borrow
}
```

If you write `fn apply<'a, F>(f: F) where F: Fn(&'a str) -> usize` instead, `'a` is fixed by the caller once, and passing both a short local borrow and a literal fails. HRTB (`for<'a>`) is the fix. In closure-argument position the `Fn` traits desugar to HRTB automatically; you must write `for<'a>` explicitly only when the bound is named in a `where` clause or type alias.

Relevant to `E0495`: when "cannot infer an appropriate lifetime" occurs in a function-pointer or closure context, the missing piece is usually a `for<'a>` quantifier rather than another named parameter.

---

## Variance: why some lifetime substitutions are allowed

Variance governs whether a longer lifetime can be used where a shorter one is expected. It explains why some fixes (unify lifetimes, add outlives bound) work and others do not.

| Type | Variance in `'a` | Variance in `T` |
|------|------------------|-----------------|
| `&'a T` | covariant | covariant |
| `&'a mut T` | covariant | invariant |
| `*const T` | n/a | covariant |
| `*mut T` | n/a | invariant |
| `[T]`, `[T; n]` | n/a | covariant |
| `fn() -> T` | n/a | covariant |
| `fn(T) -> ()` | n/a | contravariant |
| `UnsafeCell<T>` | n/a | invariant |
| `PhantomData<T>` | n/a | covariant |
| `dyn Trait<T> + 'a` | covariant in `'a` | invariant in `T` |

Practical reading:

- **Covariant in `'a`**: a `&'long T` can be used where `&'short T` is expected (shortening is safe). This is why returning `&'a T` from `fn f<'a: 'b, 'b>(x: &'a T) -> &'b T` works.
- **Invariant in `T`** (e.g. `&mut T`): the type must match exactly; you cannot substitute a longer or shorter lifetime inside. This is why `&mut`-heavy code resists the "just shorten the lifetime" fix.

Source: https://doc.rust-lang.org/reference/subtyping.html

---

## Precise capturing: `+ use<...>` semantics

`use<...>` controls exactly which generic parameters an `impl Trait` return type captures. Introduced in Rust 1.82, central to the edition 2024 RPIT change.

```rust
fn capture<'a, T>(x: &'a (), y: T) -> impl Sized + use<'a, T> {
    (x, y) // hidden type: (&'a (), T)
}
```

Rules:

- List every generic parameter (lifetimes and types) the opaque type is allowed to mention.
- `use<>` (empty) captures **nothing**, the return type is independent of all inputs.
- A parameter not listed in `use<...>` may not appear in the hidden type. If it does, you get `E0700`.

Edition default (no `use<...>` written):

| Edition | Implicit behavior |
|---------|-------------------|
| 2021 and earlier | as if `use<>` for lifetimes, captures only lifetimes named in bounds |
| 2024 and later | as if `use<'_, ...>`, captures **all** in-scope generic parameters |

"All in-scope generic parameters" in 2024 includes: direct generic parameters, outer `impl` block generics, lifetimes from `for<..>` binders, and anonymous parameters introduced by argument-position `impl Trait` (APIT).

Source: https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html

---

## Error code catalogue

| Code | Canonical message | Still emitted verbatim? | Notes |
|------|-------------------|-------------------------|-------|
| E0106 | "missing lifetime specifier" | Yes | Elision could not assign an output lifetime. |
| E0623 | "lifetime mismatch" | Newer rustc rephrases | Two unrelated lifetimes used as related. |
| E0495 | "cannot infer an appropriate lifetime" | No longer emitted verbatim | Output lifetime unconstrained by inputs. |
| E0700 | "hidden type captures lifetime that does not appear in bounds" | Yes | RPIT return references an uncaptured lifetime. |
| E0759 | RPIT/`dyn Trait` return implicitly needs `'static` | No longer emitted verbatim | Add `+ '_` / `+ 'a` to the return type. |
| E0515 | "cannot return reference to local variable" | Yes | Returned reference points at a dropped local. |

E0495 and E0759 being "no longer emitted verbatim" means current rustc produces a different, usually clearer message for the same situation. The diagnosis and fixes in this skill still apply, match on the *situation*, not the exact string.

Per-code official pages:

- https://doc.rust-lang.org/error_codes/E0106.html
- https://doc.rust-lang.org/error_codes/E0623.html
- https://doc.rust-lang.org/error_codes/E0495.html
- https://doc.rust-lang.org/error_codes/E0700.html
- https://doc.rust-lang.org/error_codes/E0759.html
- https://doc.rust-lang.org/error_codes/E0515.html

---

## Fix-pattern quick map

| Situation | Correct fix | Avoid |
|-----------|-------------|-------|
| Struct/enum field is a reference | Declare `<'a>`, use `&'a T` | Omitting the parameter |
| Two input refs feed one output ref | One named `'a` on both inputs and output | `'static` on the output |
| Caller genuinely needs two lifetimes | `'long: 'short` outlives bound | Merging when callers need both |
| Closure must accept any-lifetime ref | HRTB `for<'a>` | A single named `'a` |
| `impl Trait` return borrows a value | `+ '_` or `+ 'a` on the return | `'static` on inputs |
| RPIT captures an extra lifetime (E0700) | `+ 'x` or `+ use<'x, ...>` | Removing the value from the return |
| Return a reference to a local | Return owned, or caller passes `&mut` buffer | `Box::leak` |
| 2021 RPIT signature broke on edition bump | `+ use<>` (narrow) or explicit `use<...>` | Blindly deleting the lifetime |
