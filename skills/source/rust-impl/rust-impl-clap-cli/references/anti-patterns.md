# clap 4.x: anti-patterns

Verified against https://docs.rs/clap/latest/clap/ and https://docs.rs/clap/latest/clap/_derive/index.html on 2026-05-19.

Each anti-pattern lists the failure mode, the diagnostic the user typically sees, and the deterministic fix. ALWAYS apply the fix; NEVER reach for `unwrap`, `#[allow]`, or attribute-flag spam to silence the symptom.

---

## AP-1. Forgetting the `derive` feature

**Symptom**:
```
error: cannot find derive macro `Parser` in this scope
  --> src/main.rs:3:10
   |
 3 | #[derive(Parser, Debug)]
   |          ^^^^^^
```

**Cause**: `Cargo.toml` has `clap = "4.6"` but the `derive` feature is not enabled. The macros live behind the optional `derive` feature.

**Fix**: Enable the feature.
```toml
[dependencies]
clap = { version = "4.6", features = ["derive"] }
```

NEVER add `clap_derive` as a separate dependency. It is re-exported via the `derive` feature only.

---

## AP-2. Builder API when derive would do

**Symptom**: A 150-line `Command::new(...).arg(Arg::new(...).short(...).long(...)...)` block for a CLI whose shape is statically known.

**Cause**: Followed an old tutorial, or copy-pasted a `clap` 2.x / 3.x example, where the derive API was less mature.

**Fix**: Rewrite as a `#[derive(Parser)]` struct. Compile-time field types replace runtime `value_parser` plumbing; doc comments become `--help` text; subcommand enums replace `Command::subcommand(...).about(...)` chains.

ALWAYS reach for the derive API first. Drop to builder only when the argument list is genuinely runtime-decided (plugin discovery, config-file-driven CLI).

---

## AP-3. Missing `value_parser` for non-`String` types

**Symptom**:
```
error[E0277]: the trait bound `MyType: ValueParserFactory` is not satisfied
```
Or at runtime, `get_one::<MyType>("...")` returns `None` because the parser stored a `String`.

**Cause**: clap auto-derives a parser only for types that implement `ValueParserFactory`. Custom types do not.

**Fix**: Either implement `FromStr` for `MyType` and pass a function pointer:
```rust
#[arg(value_parser = MyType::from_str)]
field: MyType,
```
or write an explicit parser:
```rust
fn parse_my(s: &str) -> Result<MyType, String> { /* ... */ }

#[arg(value_parser = parse_my)]
field: MyType,
```

NEVER `clap::value_parser!(MyType)` on a type that does not implement `ValueParserFactory`: the macro will not compile.

---

## AP-4. `#[command(name = ...)]` mismatches `[[bin]]` name

**Symptom**: `--help` shows one name, `which mybinary` shows another, shell completions install but autocomplete the wrong name.

**Cause**: `#[command(name = "myapp")]` overrides only the display name. The binary file name comes from `Cargo.toml` `[[bin]] name` or the crate name.

**Fix**: Either match the names explicitly:
```toml
[package]
name = "myapp"

[[bin]]
name = "myapp"
path = "src/main.rs"
```
or omit `name` from `#[command(...)]` and let clap pick up `CARGO_PKG_NAME` automatically.

ALWAYS verify that the name in `--help` matches the binary file name on disk before shipping shell completions.

---

## AP-5. Hand-rolled completion scripts

**Symptom**: User commits a 200-line `_myapp` Zsh function file, or a `complete -F _myapp myapp` Bash snippet, with manual flag listings. Updates to the CLI break completions silently.

**Cause**: Unawareness of `clap_complete` and the `clap_complete::generate` function.

**Fix**: Add `clap_complete = "4.6"` and expose a subcommand that prints to stdout:
```rust
use clap_complete::{generate, Shell};
use clap::CommandFactory;

Commands::Completions { shell } => {
    let mut cmd = Cli::command();
    let name = cmd.get_name().to_string();
    generate(shell, &mut cmd, name, &mut std::io::stdout());
}
```

ALWAYS regenerate completions from the same `Command` tree the program uses; NEVER vendor a hand-edited completion file.

---

## AP-6. Deeply nested `Subcommand` without `about`

**Symptom**: `myapp --help` lists subcommands, each subcommand's `--help` lists nested subcommands, but every nested entry shows an empty description column. Users have no clue what `myapp remote add` does until they run it.

**Cause**: Subcommand variants lack doc comments **and** `#[command(about = "...")]`. Without either, the help column is blank.

**Fix**: Add a one-line doc comment above every `Subcommand` variant:
```rust
#[derive(Subcommand)]
enum RemoteAction {
    /// Add a new remote
    Add { name: String, url: String },
    /// Remove an existing remote
    Remove { name: String },
    /// List all remotes
    List,
}
```

ALWAYS write a doc comment on every `Subcommand` variant and every public `Parser` / `Args` field. The doc comment becomes `--help` text for free.

---

## AP-7. Calling `Cli::parse()` from a test

**Symptom**: Running `cargo test` hangs, or one test process exits with `Usage: ...` written to stdout.

**Cause**: `Cli::parse()` reads from `std::env::args_os()` (which includes `cargo test`'s own arguments) and calls `std::process::exit()` on parse failure or `--help`.

**Fix**: Use `try_parse_from` in tests:
```rust
#[test]
fn parses() {
    let cli = Cli::try_parse_from(["myapp", "--flag", "value"]).unwrap();
    assert_eq!(cli.flag, "value");
}
```

`try_parse_from` accepts any `IntoIterator<Item: Into<OsString>>` and returns `Result<Self, clap::Error>`. NEVER call `Cli::parse()` from `#[test]`, `#[bench]`, or any code that should not terminate the process.

---

## AP-8. Using `Subcommand` for shared arguments

**Symptom**: Several subcommands duplicate the same `--config`, `--verbose`, `--output` arguments. The user tries to extract them into a "common" `Subcommand` variant and the design collapses.

**Cause**: Misunderstanding of `Subcommand` vs `Args`. `Subcommand` models *which* command runs; `Args` models *what arguments* a command accepts.

**Fix**: Extract shared arguments into an `Args` struct and `flatten` it:
```rust
#[derive(Args, Debug)]
struct Common {
    #[arg(long)]
    config: Option<PathBuf>,

    #[arg(short, long, global = true)]
    verbose: bool,
}

#[derive(Parser)]
struct Cli {
    #[command(flatten)]
    common: Common,

    #[command(subcommand)]
    command: Commands,
}
```

ALWAYS use `Args` plus `#[command(flatten)]` for shared argument lists. NEVER repeat fields across subcommand variants.

---

## AP-9. Secrets in `default_value`

**Symptom**: `myapp --help` prints:
```
--token <TOKEN>  API token [default: sk-abc123secrettoken]
```
Now the secret is in shell history, screen recordings, and bug reports.

**Cause**: A literal secret was put in `#[arg(long, default_value = "sk-...")]`.

**Fix**: Use env-var fallback with `hide_env_values`:
```rust
#[arg(long, env = "MYAPP_TOKEN", hide_env_values = true, required = true)]
token: String,
```

ALWAYS load secrets from the environment, a keyring, or a file referenced by path. NEVER bake secrets into compile-time defaults.

---

## AP-10. `required = true` on `Option<T>`

**Symptom**:
```
warning: argument is marked `required` but field is `Option<T>`; consider `T`
```
or at runtime, the field is always `Some(_)`.

**Cause**: The author wanted "must be provided" and wrote both `required = true` and `Option<T>`. The two contradict: `Option<T>` already means "optional".

**Fix**: Pick one:
- "Optional" -> `field: Option<T>` (no `required`).
- "Required" -> `field: T` and either `#[arg(required = true)]` (positionals are required by default) or rely on the type already meaning required.

ALWAYS let the field type express cardinality. NEVER stack `required` on top of `Option<T>`.

---

## AP-11. Missing `env` feature with `#[arg(env = ...)]`

**Symptom**:
```
error: unknown attribute `env` in #[arg(...)]
```

**Cause**: The `env` feature is gated and not in clap's default feature set.

**Fix**:
```toml
clap = { version = "4.6", features = ["derive", "env"] }
```

ALWAYS list every clap feature you reference in attributes. NEVER assume `derive` pulls in `env`: they are independent.

---

## AP-12. `#[arg(default_value = "...")]` with non-`FromStr` field

**Symptom**: Compile error from a custom parser, or a runtime parse error every time the user omits the argument.

**Cause**: `default_value = "..."` is a **string literal** that flows through the configured `value_parser`. If the string is not a valid input for that parser, every parse attempt fails.

**Fix**: Use `default_value_t = T::default()` (or a typed expression) instead:
```rust
#[arg(short, long, default_value_t = MyEnum::Foo)]
choice: MyEnum,
```
This calls `Display::fmt` on the typed default; no string round-trip.

ALWAYS prefer `default_value_t` for non-`String` field types. Reserve `default_value` for `String` / `PathBuf` / `OsString` fields where the string IS the value.

---

## AP-13. `global = true` on positional argument

**Symptom**:
```
clap::parse_error: argument `path` cannot be `global`; only flag-style arguments can.
```

**Cause**: Only optional flag arguments (`--foo`) can be `global`. Positional arguments do not propagate to subcommands.

**Fix**: Either lift the positional into a `--path` flag and mark it global:
```rust
#[arg(long, global = true)]
path: Option<PathBuf>,
```
or duplicate the positional across the subcommands that need it. The flag-with-`global` form is almost always what users actually want.

---

## AP-14. Ambiguous short flags

**Symptom**:
```
thread 'main' panicked at 'Short option names must be unique for each argument, but '-c' is in use by both '...' and '...''
```
Note: this is a clap-side `debug_assert` in development, but the panic happens at first invocation in release builds.

**Cause**: Two arguments both write `#[arg(short)]` and resolve to the same character (e.g. `config` and `count` both becoming `-c`).

**Fix**: Make at least one short explicit:
```rust
#[arg(short = 'C', long)]
config: PathBuf,

#[arg(short, long)]
count: u32,
```
ALWAYS run `Cli::command().debug_assert()` in a test so the conflict surfaces at `cargo test` time, not at user runtime.

---

## AP-15. Forgetting `CommandFactory` import for completions

**Symptom**:
```
error: no associated item `command` found for struct `Cli`
```

**Cause**: `Cli::command()` is the `CommandFactory::command` method. The trait must be in scope.

**Fix**:
```rust
use clap::CommandFactory;

let mut cmd = Cli::command();
```

The `Parser` derive auto-implements `CommandFactory`, but the trait method is callable only with the trait imported. ALWAYS `use clap::CommandFactory;` in modules that generate completions or call `debug_assert`.
