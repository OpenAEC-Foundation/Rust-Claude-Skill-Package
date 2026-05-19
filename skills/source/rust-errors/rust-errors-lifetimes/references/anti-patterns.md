# rust-errors-lifetimes: reference: anti-patterns

Each anti-pattern lists the bad code, **why it fails**, and the correct fix. These are the reflexes to suppress when a lifetime error appears.

---

## 1. Reflexively adding `'static` to silence E0623 / E0495

```rust
// ANTI-PATTERN: output forced to 'static to make the mismatch "go away"
fn first<'a, T>(x: &'a T) -> &'static T { x } // still fails: 'a is not 'static
```

**Why it fails.** `'static` is the *longest* lifetime, not a wildcard. Demanding `&'static T` does not relax the contract, it makes it stricter. Either the code still does not compile (the input is not `'static`), or it compiles only because every caller is now forced to pass program-lifetime data, relocating the error to every call site.

**Correct fix.** Establish the real relationship: unify to one lifetime, or add a `'long: 'short` outlives bound.

```rust
fn first<'a, T>(x: &'a T) -> &'a T { x }
```

`'static` on a return type is correct **only** when the value genuinely lives for the whole program (a literal, a `static` item, an intentionally-leaked allocation).

---

## 2. Annotating a lifetime on every parameter when elision would infer it

```rust
// ANTI-PATTERN: explicit lifetimes that elision rule 3 already supplies
impl<'a> Parser<'a> {
    fn word<'b>(&'b self) -> &'b str { self.input } // 'b is pure noise
}
```

**Why it fails.** It is not a compile error, but it is `clippy::needless_lifetimes` noise. Hand-written lifetimes that elision would infer make signatures harder to read, harder to refactor, and obscure which lifetimes are *load-bearing*. Future readers cannot tell the meaningful annotations from the decorative ones.

**Correct fix.** Let elision do its job. Add an explicit lifetime only when a rule genuinely cannot fire (two inputs, no `&self`) or when you must name a specific lifetime among several.

```rust
impl<'a> Parser<'a> {
    fn word(&self) -> &str { self.input } // elision rule 3 handles it
}
```

---

## 3. `Box::leak` to manufacture a `'static` reference for E0515

```rust
// ANTI-PATTERN: leak the local so a &'static can be returned
fn make() -> &'static str {
    let s = format!("item-{}", 7);
    Box::leak(s.into_boxed_str())
}
```

**Why it fails.** `Box::leak` does compile, but it **permanently leaks memory**: the allocation is never freed for the rest of the process. Called repeatedly (a request handler, a loop), it is an unbounded memory leak. It converts a compile-time lifetime question into a silent runtime resource bug, exactly the kind of symptom-masking fix to avoid.

**Correct fix.** Return the owned value, or have the caller own the buffer.

```rust
fn make() -> String { format!("item-{}", 7) }
```

`Box::leak` is legitimate only for genuinely process-lifetime singletons (a once-initialised global config), never as a routine escape from E0515.

---

## 4. Changing `&T` to `T` (cloning) without asking whether the borrow was the right design

```rust
// ANTI-PATTERN: clone everything to dodge the lifetime entirely
fn longest(a: String, b: String) -> String {
    if a.len() > b.len() { a.clone() } else { b.clone() }
}
```

**Why it fails.** Replacing references with owned values plus `.clone()` removes the lifetime annotation but forces every caller to allocate, often redundantly. For hot paths or large data this is a real performance regression, and it triggers `clippy::redundant_clone`. The lifetime error was telling you about a *borrowing relationship*; deleting borrowing throws away that information instead of expressing it.

**Correct fix.** Add the lifetime annotation the error asked for. Switch to owned values only when the data genuinely needs independent ownership (stored beyond the inputs' lifetime, sent across threads, mutated independently).

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() > b.len() { a } else { b }
}
```

---

## 5. Copying a pre-2024 RPIT signature into edition-2024 code without `use<...>` analysis

```rust
// ANTI-PATTERN: lifted a 2021 signature verbatim into a 2024 crate
fn iter_words<'a>(text: &'a str) -> impl Iterator<Item = &str> {
    text.split_whitespace()
}
```

**Why it fails.** In edition 2021 a bare `impl Trait` captured only the lifetimes named in its bounds. In edition 2024 it captures **all** in-scope generics by default, so the opaque type silently becomes more constrained. A signature that compiled and was usable in 2021 can produce surprising "borrowed value does not live long enough" errors at call sites under 2024, because the return type now ties itself to inputs it previously ignored, or, conversely, captures a lifetime the author did not intend.

**Correct fix.** Decide capture explicitly with `use<...>`. To preserve the old narrow behaviour, write `+ use<>`; to capture specific parameters, list them.

```rust
// edition 2024: explicit about capturing 'a only
fn iter_words<'a>(text: &'a str) -> impl Iterator<Item = &'a str> + use<'a> {
    text.split_whitespace()
}
```

Run `cargo fix --edition`; the `impl_trait_overcaptures` lint inserts `use<>` for the auto-fixable cases. APIT cases (`y: impl Sized`) need a manual rename to a named type parameter first.

---

## 6. Adding a second lifetime parameter when one would do

```rust
// ANTI-PATTERN: two lifetimes plus an outlives bound where one suffices
fn pick<'a: 'b, 'b>(x: &'a str, _y: &'b str) -> &'b str { x }
```

**Why it fails.** It compiles, but `'a: 'b` plus two parameters is strictly harder to read than a single lifetime, and offers callers freedom they do not need here. Over-general signatures are a maintenance cost: every future reader must work out whether the extra lifetime is meaningful.

**Correct fix.** Use one lifetime unless an API contract genuinely requires the two-lifetime shape (e.g. the caller must be able to pass references of different, independent lifetimes).

```rust
fn pick<'a>(x: &'a str, _y: &'a str) -> &'a str { x }
```

---

## 7. Treating `T: 'static` as if it meant `&'static T`

```rust
// ANTI-PATTERN: refusing an owned String because "it is not 'static"
fn store<T>(_v: T) where T: 'static { /* ... */ }
// caller wrongly thinks: "I can only pass &'static things here"
```

**Why it fails.** `T: 'static` is a *bound* meaning "`T` contains no non-`'static` borrows". An owned `String` satisfies it trivially, it borrows from nothing. Confusing the bound with the `&'static` *reference* type leads to needless `Box::leak`, needless `.clone()` into statics, or wrongly concluding a value cannot be used.

**Correct fix.** Recognise that `T: 'static` is satisfied by all owned data (`String`, `Vec<T>`, `i32`). Pass owned values directly; reserve worry for types that actually hold short-lived references.

---

## Summary table

| Anti-pattern | Core problem | Correct move |
|--------------|--------------|--------------|
| Reflexive `'static` on return | Over-constrains every caller | Outlives bound or unify lifetimes |
| Lifetime on every parameter | `needless_lifetimes` noise | Let elision infer |
| `Box::leak` for E0515 | Permanent memory leak | Return owned / caller buffer |
| `&T` -> `T` via clone | Hidden allocations, `redundant_clone` | Add the annotation; clone only when ownership is needed |
| Pre-2024 RPIT pasted into 2024 | Default capture changed | Explicit `+ use<...>`, run `cargo fix --edition` |
| Two lifetimes where one fits | Over-general, hard to read | One lifetime unless callers need two |
| `T: 'static` read as `&'static T` | Confuses bound with reference type | Owned data already satisfies `T: 'static` |
