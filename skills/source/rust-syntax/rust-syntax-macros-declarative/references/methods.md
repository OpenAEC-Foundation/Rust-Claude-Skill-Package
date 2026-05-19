# methods.md : rust-syntax-macros-declarative

Complete reference for `macro_rules!` syntax: grammar, fragment specifiers, follow-sets, repetition, metavariable expressions, scoping attributes. Verified against the Rust Reference (edition 2024, Rust 1.85+).

[Source: Rust Reference, macros-by-example](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## 1. Grammar

```text
MacroRulesDefinition := macro_rules! IDENTIFIER MacroRulesDef
MacroRulesDef        := ( MacroRules ) ;
                      | [ MacroRules ] ;
                      | { MacroRules }

MacroRules           := MacroRule ( ; MacroRule )* ;?
MacroRule            := MacroMatcher => MacroTranscriber

MacroMatcher         := ( MacroMatch* )
                      | [ MacroMatch* ]
                      | { MacroMatch* }

MacroMatch           := Token (excluding delimiters and $)
                      | MacroMatcher
                      | $ ( IDENTIFIER_OR_KEYWORD | RAW_IDENTIFIER | _ ) : MacroFragSpec
                      | $ ( MacroMatch+ ) MacroRepSep? MacroRepOp

MacroRepSep          := Token (any non-delim, non-rep-op token)
MacroRepOp           := * | + | ?

MacroTranscriber     := DelimTokenTree
```

Notes :

- The matcher delimiter, the call-site delimiter, and the transcriber delimiter are all independent.
- A `macro_rules!` definition is an item. It may appear at any item position (module root, inside `fn`, inside `impl`, inside a block).
- Names inside the matcher live in their own namespace; `$x` cannot collide with a `let x` outside.

---

## 2. Fragment specifiers

| Specifier | Matches | Follow-set | Edition notes |
|---|---|---|---|
| `block` | a brace-delimited block expression `{ ... }` | any token | unchanged |
| `expr` | an expression | `=>`, `,`, `;` | edition 2024 also accepts top-level `_` and `const { ... }` |
| `expr_2021` | an expression EXCLUDING top-level `_` and `const { ... }` | `=>`, `,`, `;` | added for 2024 backward compatibility |
| `ident` | an identifier or keyword, NOT `_`, NOT a raw identifier, NOT `$crate` | any token | unchanged |
| `item` | a top-level item (fn, struct, enum, impl, mod, trait, use, ...) | any token | unchanged |
| `lifetime` | a `LIFETIME_TOKEN` like `'a` | any token | unchanged |
| `literal` | a literal expression optionally preceded by `-` | any token | unchanged |
| `meta` | the body of an attribute as in `#[meta]` | any token | unchanged |
| `pat` | a pattern, possibly with top-level `\|` | `=>`, `,`, `=`, `\|`, `if`, `in` | since edition 2021 includes top-level `\|`; before 2021 it equaled `pat_param` |
| `pat_param` | a pattern WITHOUT top-level `\|` | `=>`, `,`, `=`, `\|`, `if`, `in` | added when `pat` was widened |
| `path` | a TypePath-style path | `=>`, `,`, `=`, `\|`, `;`, `:`, `>`, `>>`, `[`, `{`, `as`, `where` | unchanged |
| `stmt` | a statement WITHOUT trailing `;` | `=>`, `,`, `;` | unchanged |
| `tt` | one token tree (one token, or one matched delimiter group) | any token | unchanged |
| `ty` | a type | `=>`, `,`, `=`, `\|`, `;`, `:`, `>`, `>>`, `[`, `{`, `as`, `where` | unchanged |
| `vis` | a possibly empty visibility (`pub`, `pub(crate)`, `pub(in path)`, or nothing) | `,`, an identifier, an item-starting keyword, `(`, `[`, `{` | unchanged |

Why follow-sets exist : after consuming a fragment, the parser must be able to tell where the fragment ends. The follow-set is the closed list of tokens that may legally appear after the fragment in the matcher. If you write `$e:expr $x:ident`, no token in the matcher follows `$e:expr`, but `$x:ident` could start with any identifier; the parser cannot disambiguate, so this matcher is rejected at definition time with E0265 or similar.

[Source: Rust Reference, macros-by-example § Forwarding a matched fragment](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## 3. Repetition operators

| Operator | Meaning | Separator allowed |
|---|---|---|
| `$( ... )*` | zero or more | yes |
| `$( ... )+` | one or more | yes |
| `$( ... )?` | zero or one | NO |

Rules :

1. The repetition body and the operator are written together: `$( $x:expr ),*`.
2. The separator (`,` here) goes between `)` and the operator. It is consumed BETWEEN repetitions, never at the start or the end.
3. To accept an OPTIONAL trailing separator, append `$(,)?` or `$(;)?` after the main repetition.
4. The transcriber MUST repeat the same metavariables in a matching `$( ... )REP` shape:

   ```rust
   ( $( $x:expr ),* ) => { $( do_thing($x); )* };
   ```

5. Multiple metavariables inside one repetition group are bound LOCKSTEP: each iteration sees one `$k` and one `$v`.
6. Nested repetitions are allowed; the inner shape must occur INSIDE the outer in the transcriber:

   ```rust
   ( $( $g:ident : $( $v:expr ),* );* $(;)? ) => {
       $(
           let mut $g = Vec::new();
           $( $g.push($v); )*
       )*
   };
   ```

[Source: Rust Reference, macros-by-example § Repetitions](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## 4. Metavariable expressions (stable in Rust 1.86)

These expressions are valid INSIDE the transcriber only.

| Expression | Returns | Notes |
|---|---|---|
| `${count($x)}` | `usize` literal: number of outermost repetitions of `$x` | safe in a const context |
| `${count($x, depth)}` | `usize` literal: count at the given nesting depth | `depth = 0` is the innermost loop |
| `${index()}` | current zero-based repetition index | must appear inside a `$( ... )REP` group |
| `${index(depth)}` | index at the given nesting depth | depth 0 is the innermost |
| `${len()}` | total length of the current repetition | const-evaluatable |
| `${len(depth)}` | total length at the given depth | |
| `${ignore($x)}` | nothing (no tokens) | binds `$x` to the surrounding repetition without emitting it |
| `$$` | a literal `$` token | escape for macro authors generating macro code |

ALWAYS use `${count($x)}` instead of TT-munching counters when targeting Rust 1.86+.

[Source: Little Book of Rust Macros, metavariable expressions](https://lukaswirth.dev/tlborm/decl-macros/macros-methodical.html)

---

## 5. Hygiene rules

Macros by example have **mixed-site hygiene** :

- **Looked up at the definition site** : local variables, loop labels, block labels.
- **Looked up at the invocation site** : functions, types, modules, traits, statics, macros.

Practical consequences :

1. A `let y = 1;` inside a macro is invisible to the caller, even if the caller wrote `let y = 5;` before the call.
2. A `function_name()` inside a macro resolves to whatever the call site sees.
3. To call back into the defining crate, use `$crate::path::item`.
4. To call into the standard library, use `::std::path::item` (or `::core::...`). Plain `std::...` works ONLY if the call site has `std` in scope, which it normally does for the prelude.

[Source: Rust Reference, macros-by-example § Hygiene](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## 6. `$crate` metavariable

- Refers to the crate that DEFINES the macro.
- May appear ONLY at the start of a path: `$crate::module::item`.
- Has no effect on visibility: the referred item MUST still be `pub` (or `pub(crate)` if both definition and use are in the same crate).
- Cannot be matched by `:ident` because it is not an identifier.

[Source: Rust Reference, macros-by-example § `$crate`](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## 7. Scoping and exporting

### 7.1 `macro_rules!` without `#[macro_export]`

- Visible only inside the module that defines it, and inside descendants of that module that have access to a parent re-export.
- Re-export with `pub(crate) use macro_name;` or `pub use macro_name;` (edition 2018+).

### 7.2 `#[macro_export]`

- Exports the macro at the **crate root**, regardless of where it is defined.
- Downstream crates bring it in via `use defining_crate::macro_name;` (the modern path) or via `#[macro_use] extern crate defining_crate;` (legacy 2015).
- Implicitly applies `#[allow(unused_macros)]`.

### 7.3 `#[macro_use]`

| Form | Effect |
|---|---|
| `#[macro_use] extern crate foo;` | imports all `#[macro_export]` macros from `foo` at the textual location of the `extern crate` |
| `#[macro_use] mod m;` | imports all `macro_rules!` definitions from `m` into the parent module |
| `#[macro_use(name1, name2)] extern crate foo;` | imports only the listed macros |

`#[macro_use]` is order-sensitive and survives mostly for 2015-edition crates. ALWAYS prefer path-based `use` imports.

[Source: Rust Reference, macros § Path-based scope](https://doc.rust-lang.org/reference/macros-by-example.html)

---

## 8. Recursion limit

Declarative macros that recurse (TT-munching, `${count(...)}` legacy emulation, deep nested matchers) hit the per-crate `recursion_limit` attribute. The default is **128**.

To raise it, place an inner attribute at the crate root :

```rust
#![recursion_limit = "256"]
```

Each `macro_rules!` recursive call counts as one level. A counter that processes 100 input tokens at depth-128 is fine; a counter that processes 200 is not.

[Source: Rust Reference, recursion_limit attribute](https://doc.rust-lang.org/reference/attributes/limits.html#the-recursion_limit-attribute)

---

## 9. Built-in macros (out of scope, listed for orientation)

The following are declarative-style macros but are implemented by the compiler, not by `macro_rules!`. Listed here so authors recognise them and do NOT try to redefine them :

- Formatting: `format_args!`, `format!`, `print!`, `println!`, `eprint!`, `eprintln!`, `write!`, `writeln!`
- Assertion: `assert!`, `assert_eq!`, `assert_ne!`, `debug_assert!`, `debug_assert_eq!`, `debug_assert_ne!`
- Compile-time: `concat!`, `stringify!`, `file!`, `line!`, `column!`, `module_path!`, `env!`, `option_env!`, `cfg!`, `include!`, `include_str!`, `include_bytes!`
- Macro authoring: `compile_error!` (used inside macros to emit a custom diagnostic)
- Diverging: `panic!`, `unreachable!`, `todo!`, `unimplemented!`

[Source: Rust Standard Library macros index](https://doc.rust-lang.org/std/index.html#macros)
