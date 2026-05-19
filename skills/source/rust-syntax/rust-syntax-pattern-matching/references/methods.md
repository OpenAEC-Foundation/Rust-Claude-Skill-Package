# Pattern syntax reference

One-line definitions for every pattern form and pattern-driven construct in stable Rust 1.85+ on edition 2024. Source: [Rust Reference, Patterns chapter](https://doc.rust-lang.org/reference/patterns.html).

---

## Pattern-driven constructs

| Construct | Refutable? | Stable since | Notes |
|---|---|---|---|
| `let PAT = expr;` | irrefutable only | 1.0 | Compile error if `PAT` could fail to match. |
| `let PAT = expr else { DIVERGE };` | refutable | 1.65 | `else` MUST diverge (return/break/continue/panic/`!`). Bindings scoped after the statement. |
| `if let PAT = expr { ... }` | refutable | 1.0 | Optional `else`. Edition 2024 changed temporary drop scope to the arm. |
| `if let PAT = expr { ... } else if let PAT2 = expr2 { ... } else { ... }` | refutable | 1.0 | Chain of pattern checks before a default. |
| `if let PAT1 = e1 && cond && let PAT2 = e2 { ... }` | refutable | 1.88 | Edition 2024 only. Only `&&`, never `\|\|`. |
| `while let PAT = expr { ... }` | refutable | 1.0 | Loop runs while pattern matches. |
| `match expr { ARM, ... }` | exhaustive | 1.0 | Every value of scrutinee must be covered. |
| `match expr { ... ARM if GUARD => BODY ... }` | exhaustive | 1.0 | Guards do NOT contribute to exhaustiveness checking. |
| function / closure params | irrefutable only | 1.0 | `fn f((a, b): (i32, i32))` is a pattern. |
| `for PAT in iter` | irrefutable only | 1.0 | Pattern destructures each yielded item. |

---

## Pattern forms

| Pattern | Example | Refutable? | Notes |
|---|---|---|---|
| Literal | `42`, `'a'`, `"text"`, `true` | yes | Integer, char, `&str`, bool. Floats deprecated in patterns. |
| Wildcard | `_` | irrefutable | Matches anything, binds nothing. |
| Identifier (binding) | `x` | irrefutable | Binds value (move/copy). `mut x` for mutable binding. |
| Identifier with `ref` | `ref x`, `ref mut x` | irrefutable | Binds by reference instead of moving. |
| Identifier with subpattern | `n @ 1..=9` | depends | `name @ pattern` binds AND tests. |
| Or-pattern | `A \| B \| C` | depends | All arms must bind identical variables and types. |
| Range | `1..=10`, `'a'..='z'`, `0..10` (1.80+) | yes | `..=` inclusive, `..` exclusive (patterns: 1.80). |
| Reference | `&x`, `&mut x` | irrefutable | Destructure a reference; binds the pointee. |
| Tuple | `(a, b, c)` | irrefutable if all subpatterns are | Position-based destructure. |
| Tuple struct | `Point(x, y)` | depends on variant | Like tuple, but tied to a named type. |
| Struct | `User { name, age }` | irrefutable if all fields covered | Use `..` to ignore remaining fields. |
| Struct shorthand | `User { name, .. }` | irrefutable | Bind by field name; `..` for the rest. |
| Struct with rebind | `User { name: n, .. }` | irrefutable | Bind field `name` to local `n`. |
| Slice | `[a, b, c]`, `[head, tail @ ..]` | yes | Fixed-length or open-ended with `..`. |
| Rest in slice | `[a, .., z]`, `[a, rest @ ..]` | yes | `..` ignores any number; `@ ..` binds the slice. |
| Rest in struct | `User { name, .. }` | irrefutable | Required when extra fields are not named. |
| Rest in tuple | `(a, .., z)` | irrefutable | Same idea for tuples and tuple structs. |
| Empty type omission | `match r: Result<T, !> { Ok(v) => ... }` | exhaustive | Stable 1.82 for never/Infallible-like types. |
| Macro pattern | `mac!(...)` | depends | Macros can expand to a pattern. |

---

## Match-ergonomics binding modes

Rust automatically inserts `ref` / `ref mut` in nested patterns based on the type of the scrutinee. This is "match ergonomics".

| Scrutinee type | Pattern | Effective binding |
|---|---|---|
| `T` | `x` | `x: T` (move) |
| `&T` | `x` | `x: &T` |
| `&mut T` | `x` | `x: &mut T` |
| `&T` | `&x` | `x: T` (requires `T: Copy` for the value to be useful by-value) |

Rule : Match ergonomics inserts the most-restricting reference automatically. NEVER add explicit `ref` unless you cannot reshape the scrutinee.

WARNING : Edition 2024 restricts certain `&`-pattern + binding-mode combinations to free up syntax for future features. The compiler error explains the migration.

[Source: edition 2024 — match ergonomics][ed-mer]

[ed-mer]: https://doc.rust-lang.org/edition-guide/rust-2024/match-ergonomics.html

---

## Diverging expressions for `let else`

The `else` body of `let else` MUST diverge. Acceptable diverging expressions :

| Expression | Type |
|---|---|
| `return ...;` | `!` |
| `break ...;` | `!` (inside a loop) |
| `continue;` | `!` (inside a loop) |
| `panic!(...)` | `!` |
| `unreachable!(...)` | `!` |
| `todo!(...)` | `!` (panics) |
| `std::process::exit(code)` | `!` |
| `loop { ... }` without `break` | `!` |
| any function returning `!` | `!` |

Rule : the compiler computes the type of the `else` block. If it is not `!`, compilation fails.

---

## Error codes related to patterns

| Code | Cause | Fix |
|---|---|---|
| E0004 | `match` non-exhaustive | Add missing arms or `_`. |
| E0005 | irrefutable pattern in `let` would always fail | Use `match` / `if let` / `let else`. |
| E0027 | struct pattern omits a field without `..` | Add `..` or name the field. |
| E0029 | only `char` and numeric types allowed in range patterns | Use match arms with literals or guards. |
| E0033 | type cannot be dereferenced in pattern | Adjust scrutinee or pattern. |
| E0408 | variable not bound in all or-pattern arms | Bind the same variables in every alternative. |
| E0409 | variable bound with different modes/types in or-pattern | Make modes and types match across alternatives. |
| E0530 | binding shadows the same name from outer scope (with `match` in some cases) | Rename or restructure. |

[Source: Rust error index][err-index]

[err-index]: https://doc.rust-lang.org/error_codes/error-index.html
