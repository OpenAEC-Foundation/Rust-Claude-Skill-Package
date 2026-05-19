# Trait Bound Errors: Anti-Patterns

Each anti-pattern lists the wrong move, WHY it fails, and the correct move. Targets Rust 1.85+, edition 2024.

## Anti-Pattern 1: Bound Spam (Adding T: Clone Everywhere)

### Wrong move

When a generic function fails to compile, adding every trait that comes to mind to the signature: `fn run<T: Clone + Debug + Default + Send + Sync>(x: T)`.

### Why it fails

Each bound is a contract every caller must satisfy. Unused bounds shrink the set of types that can call the function with zero benefit. A caller with a type that is `Debug` but not `Clone` is locked out for no reason. Bound spam also hides which capability the body actually needs, so the next reader cannot reason about the function. It does not even fix the error reliably: if the missing bound is `Iterator` and you add `Clone`, the error stays.

### Correct move

Read the E0277 message. It names the EXACT missing bound and the call site that introduced it. Add only that one bound. Add a second only when a second error proves the body needs it. Let the compiler tell you, one bound at a time.

## Anti-Pattern 2: Ignoring the "following trait bounds were not satisfied" Detail

### Wrong move

Reading only the first line of an E0277 or E0599 block, then guessing the fix.

### Why it fails

Rustc prints a structured `help:` section under the headline. For E0277 it lists `the trait \`X\` is implemented for \`U\`` (a near-miss type) or names a Cargo feature. For E0599 it prints the exact `use` path under `items from traits can only be used if the trait is in scope`. Guessing without that detail leads to wrong impls, wrong imports, or chasing a phantom problem. The detail IS the answer; skipping it wastes the diagnostic the compiler already computed.

### Correct move

Always read the full error block top to bottom. Apply the `help:` suggestion verbatim. If rustc prints `1 + use std::io::Write;`, add exactly that line.

## Anti-Pattern 3: Importing the Wrong Same-Named Trait

### Wrong move

E0599 says `flush` is missing, so you `use` the first `Write` your editor autocompletes, which is `std::fmt::Write`, when the receiver is an `std::io` type.

### Why it fails

`std::fmt::Write` and `std::io::Write` both exist and both have methods, but they are different traits with different method sets and different receivers. Importing `std::fmt::Write` for a byte sink leaves `write_all` and `flush` still missing, and may shadow the io trait. The error does not clear, or shifts to a confusing new one. The same trap exists for `std::fmt::Result` vs `std::io::Result` and for any crate that re-exports a `Result` or `Error` alias.

### Correct move

Match the trait module to the value's module. A byte stream (`File`, `TcpStream`, `Vec<u8>`, `Stdout`) needs `std::io::Write`. A text formatter (`String`, `Formatter`) needs `std::fmt::Write`. Use the fully-qualified path rustc suggests, and check the module segment before accepting an autocomplete.

## Anti-Pattern 4: Turbofish to Mask a Deeper Inference Problem

### Wrong move

E0282 fires somewhere in a chain, so you sprinkle `::<SomeType>()` until the error disappears, picking a type that merely silences the compiler.

### Why it fails

E0282 means inference had no anchor. A turbofish can FORCE a type, but if the real problem is that an earlier expression is generic in a way the design did not intend, the turbofish picks an arbitrary type and pushes the mismatch downstream. The error reappears as an E0308 later, or the program compiles with a type you never wanted (for example `collect::<Vec<_>>()` where a `HashSet` was intended). The turbofish becomes a load-bearing hack nobody can safely change.

### Correct move

Decide the type the design requires, then place the annotation at the SOURCE of the value, not at the first place the error happens to surface. Prefer a `let x: TargetType` binding at the declaration. Use a turbofish only when the type genuinely belongs on that exact call (a `collect` or `parse` that has no binding to annotate). If you cannot name the intended type, the design is unclear; resolve that first.

## Anti-Pattern 5: Box<dyn Trait> to Silence E0277 When a Generic Was Correct

### Wrong move

A generic function reports E0277, so you change the parameter to `Box<dyn Trait>` because that "just works" and avoids thinking about bounds.

### Why it fails

`Box<dyn Trait>` is dynamic dispatch: it heap-allocates, adds a vtable indirection per call, and erases the concrete type so the compiler can no longer inline or monomorphize. When the real fix was a single missing bound on a generic, you have traded zero-cost static dispatch for a permanent runtime tax and an allocation. It also fails outright if the trait is not dyn-compatible (has generic methods, `Self`-returning methods, or associated constants), producing a fresh, more confusing error. Reaching for `dyn` to dodge a bound is solving a typing question with an architecture change.

### Correct move

If the function works with one concrete type per call site, keep it generic and add the bound the E0277 message names. Use `Box<dyn Trait>` only when you genuinely need heterogeneous values together at runtime (a `Vec` of mixed implementors, a return type that differs per branch). Static dispatch is the default; dynamic dispatch is a deliberate choice for runtime polymorphism, never a shortcut around a bound error.

## Anti-Pattern 6: Confusing E0282 (Inference) with E0277 (Bound)

### Wrong move

Treating `type annotations needed` as if it were a missing trait impl, and writing a new `impl` block to "provide the trait".

### Why it fails

E0282 and E0277 are different failures. E0282 means NO type was chosen yet; inference stalled. E0277 means a type WAS chosen and fails a requirement. Writing an `impl` for E0282 does nothing, because there is no type yet for the impl to apply to. The annotation, not an impl, is the fix. Conversely, adding a type annotation for a real E0277 just makes the bound failure explicit without resolving it.

### Correct move

Read the error CODE. E0282 means add an annotation or turbofish to pick the type. E0277 means the chosen type lacks a trait, so derive it, impl it, add the bound, or convert the value. Identify which of the two you have before choosing a fix.

## Anti-Pattern 7: Assuming a 1.84 Coherence Error Is a Compiler Bug

### Wrong move

After upgrading to Rust 1.84+, a new `conflicting implementations of trait ...` error appears, and you assume the next-gen trait solver is broken, so you pin to an older toolchain or file it as a regression.

### Why it fails

The 1.84 next-gen solver runs coherence checking by default and fixes correctness gaps the old solver had. The new errors it reports are REAL overlaps that the old solver missed. Pinning to an old toolchain keeps a genuine soundness hole in your code. Filing it as a bug delays the actual fix, which is in your impls.

### Correct move

Treat the new coherence error as accurate. Find the two impls that overlap and make them non-overlapping: narrow a generic bound, replace a blanket impl with concrete impls, or remove the redundant one. The error CODES and trait-error fixes in this skill apply unchanged under the new solver.
