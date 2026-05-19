# Compile-Fix Examples

Worked compile-fix sessions. Every error message follows the real `rustc` (Rust 1.85+, edition 2024) diagnostic shape. The point of each example is the procedure, not just the fix.

## Example 1: A Cascade. Fix the Earliest Error First

`cargo check` reports four errors:

```
error[E0432]: unresolved import `std::collection::HashMap`
 --> src/main.rs:1:5
error[E0433]: failed to resolve: use of undeclared type `HashMap`
 --> src/main.rs:4:15
error[E0599]: no method named `insert` found for ... `_`
 --> src/main.rs:5:9
error[E0282]: type annotations needed
 --> src/main.rs:4:9
```

WRONG response: start at `E0282` (the last one) and add a type annotation.

RIGHT response: start at the FIRST error, `E0432`. The import is misspelled: `std::collection` should be `std::collections`.

```rust
use std::collections::HashMap;   // was std::collection
```

Recompile. All four errors are gone. `E0433`, `E0599`, and `E0282` were cascades: with `HashMap` unresolved, every later line that used it also failed. One fix, four errors cleared. This is why the loop fixes the earliest error and recompiles immediately.

## Example 2: Read the Secondary Span, Not the Primary Span

```
error[E0382]: borrow of moved value: `config`
  --> src/main.rs:9:22
   |
 6 |     let config = load_config();
   |         ------ move occurs because `config` has type `Config`,
   |                which does not implement the `Copy` trait
 7 |     let server = Server::new(config);
   |                              ------ value moved here
 8 |
 9 |     println!("{:?}", config);
   |                      ^^^^^^ value borrowed here after move
```

The primary span (`^^^^^^`) is line 9, the `println!`. A naive fix deletes line 9. That removes a needed use.

Read the secondary spans. The `-` on line 7 says `value moved here`: `Server::new(config)` consumed `config`. That is the root cause. The decision is whether `Server::new` should consume `config` or borrow it.

If `Server` does not need to own the config, change `new` to borrow:

```rust
let server = Server::new(&config);   // borrow, do not consume
```

If `Server` must own it, clone at the move site (inspect the cost first):

```rust
let server = Server::new(config.clone());
```

The fix lives at the secondary span, not the primary span.

## Example 3: Apply a Mechanical Suggestion

```
error[E0596]: cannot borrow `count` as mutable, as it is not declared as mutable
 --> src/main.rs:3:5
  |
3 |     count += 1;
  |     ^^^^^ cannot borrow as mutable
  |
help: consider changing this to be mutable
  |
2 |     let mut count = 0;
  |         +++
```

The `help:` is mechanical (`MachineApplicable`): it adds `mut`. Apply it verbatim.

```rust
let mut count = 0;
```

No inspection needed. The same applies to missing `use` (`E0425`), missing `&`, missing `;`, missing `.await`, and missing `#[derive(Debug)]` when `Debug` is wanted.

## Example 4: Inspect a Lifetime Suggestion Before Applying

```
error[E0106]: missing lifetime specifier
 --> src/lib.rs:1:38
  |
1 | fn first_word(s: &str, fallback: &str) -> &str {
  |                  ----            ----     ^ expected named lifetime parameter
  |
help: this function's return type contains a borrowed value, but the
      signature does not say whether it is borrowed from `s` or `fallback`
help: consider introducing a named lifetime parameter
  |
1 | fn first_word<'a>(s: &'a str, fallback: &'a str) -> &'a str {
  |              ++++     ++              ++              ++
```

The suggestion ties BOTH inputs and the output to one lifetime `'a`. That compiles, but it is a judgement call. It is correct ONLY if the function may return a slice of either argument.

Inspect the body. If `first_word` only ever returns a slice of `s` (and `fallback` is, say, an unused parameter or returned by value), the honest signature ties the output to `s` alone:

```rust
fn first_word<'a>(s: &'a str, fallback: &str) -> &'a str {
```

This is less restrictive: callers may now pass a short-lived `fallback`. The rustc suggestion made the code compile; reading the body made it correct. See [[rust-errors-lifetimes]].

## Example 5: Inspect a Trait-Bound Suggestion

```
error[E0277]: the trait bound `T: Clone` is not satisfied
 --> src/lib.rs:3:15
  |
3 |     let copy = value.clone();
  |               ^^^^^^^^^^^^^^ the trait `Clone` is not implemented for `T`
  |
help: consider restricting type parameter `T`
  |
1 | fn duplicate<T: Clone>(value: T) -> (T, T) {
  |               +++++++
```

The suggestion adds `T: Clone`. Before applying, ask: does `duplicate` genuinely need to clone, or did the body call `.clone()` where it should have moved or borrowed?

If the function returns two owned copies, `T: Clone` is a real requirement. Apply it. If the function only needs to inspect `value` twice, the fix is to borrow instead, and no bound is needed:

```rust
fn duplicate<T>(value: &T) -> (&T, &T) { (value, value) }
```

Adding `T: Clone` pushes a constraint onto every caller. Confirm the constraint is real before accepting it. See [[rust-errors-trait-bounds]].

## Example 6: A One-Line Refactor. Introduce a Binding

```
error[E0716]: temporary value dropped while borrowed
 --> src/main.rs:2:18
  |
2 |     let name = get_user().name();
  |                ^^^^^^^^^^ creates a temporary value which is freed
  |                           while still in use
3 |     println!("{name}");
  |               ------ borrow later used here
```

`get_user()` returns an owned `User`; `.name()` borrows from it; the `User` temporary is dropped at the end of the statement, but `name` still borrows it.

Fix: introduce an intermediate binding so the `User` lives long enough.

```rust
let user = get_user();          // the owner now has a name and a scope
let name = user.name();
println!("{name}");
```

No clone, no lifetime annotation, no design change. The smallest local refactor.

## Example 7: STOP and Ask. A Cross-Module Ownership Ripple

```
error[E0502]: cannot borrow `*self` as mutable because it is also borrowed as immutable
  --> src/engine/scheduler.rs:42:9
```

The obvious local fix is to clone the immutably-borrowed data so the mutable borrow is free. But the borrowed data is a `Vec<Task>` held in another module's struct, passed in by `&`, and used by three other call sites.

Cloning it here would mean either cloning a large `Vec` on a hot path, or changing the `&` to an owned parameter, which forces every one of the three call sites (in two other modules) to change how they pass the value. That is a cross-module ripple.

RIGHT response: STOP. Do not cascade the edit. Report to the user:

> `E0502` at `scheduler.rs:42`: a method needs `&mut self` while a `&self` borrow of `self.tasks` is live. Three options:
> 1. Split the method so the read and the write happen in separate scopes (local, no API change).
> 2. Move `tasks` into its own struct with `&mut`-taking methods (medium, one new type).
> 3. Restructure ownership so the scheduler owns `tasks` outright instead of borrowing (largest, changes `Engine`'s API).
> Which trade-off do you want?

The user owns the design decision. The skill's job was to recognise the ripple and surface it, not to silently pick option 3.

## Example 8: `rustc --explain` for an Unfamiliar Code

```
error[E0521]: borrowed data escapes outside of method
```

`E0521` is uncommon. Before guessing, run:

```
rustc --explain E0521
```

It prints the canonical explanation: a borrowed value with a too-short lifetime is being stored somewhere that outlives it, typically a closure or a spawned task capturing a non-`'static` reference. With the explanation in hand, route to [[rust-errors-lifetimes]] for the fix pattern rather than improvising.
