# clap 4.x: methods and attributes reference

Verified against https://docs.rs/clap/latest/clap/ and https://docs.rs/clap/latest/clap/_derive/index.html on 2026-05-19.

This file enumerates every attribute, action, and major method that the `rust-impl-clap-cli` skill references. Use it as the authoritative quick-lookup when an attribute name is forgotten or an `ArgAction` is needed.

---

## `#[command(...)]` attributes (struct level)

| Attribute | Value | Effect |
|-----------|-------|--------|
| `name = <expr>` | string | Sets the command's display name. Independent of the binary file name. |
| `version` (bare) | none | Uses `CARGO_PKG_VERSION` at compile time. |
| `version = <expr>` | string / `&str` | Explicit version string for `--version`. |
| `author` (bare) | none | Uses `CARGO_PKG_AUTHORS`. |
| `author = <expr>` | string | Explicit author for help. |
| `about = <expr>` | string | Short description (one paragraph). |
| `long_about = <expr>` | string or `None` | Detailed `--help` text. `None` opts out. |
| `rename_all = <case>` | `"kebab"`, `"snake"`, `"camel"`, etc. | Naming convention for derived field names. Default `kebab-case`. |
| `rename_all_env = <case>` | same set | Env-var name casing. Default `SCREAMING_SNAKE_CASE`. |
| `flatten` | none | Embeds another `Args` struct's arguments into this command. |
| `subcommand` | none | Marks a field of `Subcommand`-deriving type as the subcommand carrier. |
| `next_help_heading = <expr>` | string | Groups subsequent arguments under a custom help heading. |
| `next_display_order = <int>` | int | Controls argument display order in help output. |
| `disable_help_subcommand` | bool | Suppresses auto-generated `help` subcommand. |
| `disable_version_flag` | bool | Suppresses auto-generated `--version`. |
| `propagate_version` | bool | Propagates `--version` to all subcommands. |
| `infer_subcommands` | bool | Allows abbreviated subcommand names. |
| `arg_required_else_help` | bool | If no arg given, prints help instead of running. |
| `allow_external_subcommands` | bool | Forwards unknown subcommands as raw args. |
| `subcommand_required` | bool | Errors out if no subcommand was given. |

---

## `#[arg(...)]` attributes (field level)

| Attribute | Value | Effect |
|-----------|-------|--------|
| `short` (bare) | none | Uses first character of field name (`-v` for `verbose`). |
| `short = <char>` | char literal | Explicit short flag (`short = 'V'`). |
| `long` (bare) | none | Uses kebab-cased field name (`--verbose`). |
| `long = <expr>` | string | Explicit long flag (`long = "verbose"`). |
| `aliases = [<expr>, ...]` | array of strings | Hidden alternative long names. |
| `visible_aliases = [<expr>, ...]` | array | Visible alternative long names. |
| `env = <expr>` | string | Reads from environment variable. Requires `env` feature. |
| `required = <bool>` | bool | Forces presence. Conflicts with `Option<T>`. |
| `default_value = <expr>` | string | Default as string; parsed by `value_parser`. |
| `default_value_t = <expr>` | typed expression | Typed default using `Display`. Bare form uses `Default::default()`. |
| `default_value_os = <expr>` | `OsStr` | Default for `OsString` / `PathBuf` fields. |
| `value_parser = <expr>` | function or factory | Custom parser. Replaces auto-derived parser. |
| `value_enum` | none | Use the field type's `ValueEnum` impl. |
| `value_name = <expr>` | string | Placeholder in `--help` (default uppercased field name). |
| `value_delimiter = <char>` | char | Splits a single CLI value on the char into multiple values. |
| `value_terminator = <expr>` | string | Stops collecting variadic values when this token appears. |
| `num_args = <range>` | range or int | Number of values consumed. Examples: `0`, `1`, `0..=1`, `1..`. |
| `action = <expr>` | `ArgAction` variant | Explicit action; overrides type-inferred default. |
| `global = <bool>` | bool | Argument visible to subcommands. |
| `hide = <bool>` | bool | Omit from `--help`. |
| `hide_short_help = <bool>` | bool | Omit from short `-h` but keep in `--help`. |
| `hide_long_help = <bool>` | bool | Inverse of `hide_short_help`. |
| `conflicts_with = <expr>` | string | ID of mutually exclusive argument. |
| `conflicts_with_all = [<expr>, ...]` | array | IDs of mutually exclusive args. |
| `requires = <expr>` | string | ID of argument that must also be present. |
| `requires_if = (<expr>, <expr>)` | tuple | Conditional requirement. |
| `index = <int>` | int | Positional argument position (1-based). |
| `last = <bool>` | bool | Final positional (after `--`). |
| `trailing_var_arg = <bool>` | bool | Captures remaining args verbatim. |
| `allow_hyphen_values = <bool>` | bool | Permits values starting with `-`. |
| `id = <expr>` | string | Override the argument id (default is field name). |
| `from_global` | none | Read a global argument defined on the parent. |
| `skip` (bare) | none | Field is not parsed; uses `Default::default()`. |
| `skip = <expr>` | typed expression | Field is not parsed; uses given expression. |
| `help = <expr>` | string | Short help text (overrides doc comment). |
| `long_help = <expr>` | string or `None` | Long help (overrides doc comment). |

---

## `ArgAction` variants

| Variant | Field type expected | Behavior |
|---------|---------------------|----------|
| `ArgAction::Set` | `T` | Stores the last occurrence's parsed value. |
| `ArgAction::Append` | `Vec<T>` | Stores all occurrences as a `Vec`. |
| `ArgAction::SetTrue` | `bool` | Sets to `true` if the flag appeared. Default for `bool`. |
| `ArgAction::SetFalse` | `bool` | Sets to `false` if the flag appeared. |
| `ArgAction::Count` | `u8` / `u16` / `u32` / `u64` | Counts occurrences (e.g. `-vvv` -> 3). |
| `ArgAction::Help` | none | Prints help and exits. Reserved for the `--help` flag. |
| `ArgAction::HelpShort` | none | Prints short help and exits. |
| `ArgAction::HelpLong` | none | Prints long help and exits. |
| `ArgAction::Version` | none | Prints version and exits. |

The field type determines the inferred action: `bool` -> `SetTrue`, `T` -> `Set`, `Vec<T>` -> `Append`, `Option<T>` -> `Set` (optional). Override only when needed (e.g. `Count`).

---

## `value_parser!` macro and parser types

```rust
use clap::value_parser;

// Built-in factories (types implementing ValueParserFactory):
value_parser!(u8)
value_parser!(u16)
value_parser!(u32)
value_parser!(u64)
value_parser!(i8) ... value_parser!(i64)
value_parser!(f32)
value_parser!(f64)
value_parser!(bool)
value_parser!(String)
value_parser!(std::path::PathBuf)
value_parser!(std::ffi::OsString)

// Range validation on numeric parsers:
value_parser!(u32).range(1..=100)
value_parser!(i64).range(-10..10)

// Custom parser via function pointer (signature: fn(&str) -> Result<T, E>):
#[arg(value_parser = my_parser)]
field: MyType,

// Where:
fn my_parser(s: &str) -> Result<MyType, String> { /* ... */ }
```

The custom-parser function must return `Result<T, E>` where `E: Into<Box<dyn Error + Send + Sync>>` (a plain `String` works because `String: Into<Box<dyn Error + Send + Sync>>`).

---

## `Command` builder methods (selection)

| Method | Purpose |
|--------|---------|
| `Command::new(name)` | Construct a new command. |
| `.version(v)` | Set `--version` output. |
| `.about(s)` / `.long_about(s)` | Set help text. |
| `.arg(Arg)` | Add an argument. |
| `.args(iter)` | Add many arguments. |
| `.subcommand(Command)` | Add a subcommand. |
| `.group(ArgGroup)` | Add an argument group (mutual-exclusion etc.). |
| `.disable_help_subcommand(bool)` | Suppress auto-help subcommand. |
| `.arg_required_else_help(bool)` | Show help when no arg given. |
| `.get_matches()` | Parse `std::env::args_os()`; exits on error. |
| `.get_matches_from(iter)` | Parse explicit iterator; exits on error. |
| `.try_get_matches()` | Parse `std::env::args_os()`; returns `Result`. |
| `.try_get_matches_from(iter)` | Parse iterator; returns `Result`. Best for tests. |
| `.debug_assert()` | Compile-time-style sanity check. Call from tests. |
| `.get_name()` | Returns the command's name as `&str`. |

---

## `Arg` builder methods (selection)

| Method | Purpose |
|--------|---------|
| `Arg::new(id)` | Construct an argument with the given id. |
| `.short(c)` / `.long(s)` | Set flag forms. |
| `.help(s)` / `.long_help(s)` | Set help text. |
| `.action(ArgAction)` | Set action. |
| `.value_parser(parser)` | Set parser. |
| `.num_args(range)` | Set arity. |
| `.default_value(s)` | String default. |
| `.default_value_t(v)` | Typed default. |
| `.env(name)` | Env-var fallback. |
| `.required(bool)` | Mark required. |
| `.global(bool)` | Propagate to subcommands. |
| `.conflicts_with(id)` / `.requires(id)` | Inter-argument constraints. |
| `.value_name(s)` | Placeholder in help output. |
| `.hide(bool)` | Hide from help. |

---

## `ArgMatches` accessor methods

| Method | Returns | Use |
|--------|---------|-----|
| `.get_one::<T>(id)` | `Option<&T>` | Single typed value. `None` if absent. |
| `.get_many::<T>(id)` | `Option<ValuesRef<T>>` | Multiple typed values. |
| `.get_flag(id)` | `bool` | Was the flag set? Use for `SetTrue`. |
| `.get_count(id)` | `u8` | Occurrence count. Use for `Count`. |
| `.subcommand()` | `Option<(&str, &ArgMatches)>` | Parsed subcommand. |
| `.subcommand_name()` | `Option<&str>` | Just the subcommand name. |
| `.subcommand_matches(name)` | `Option<&ArgMatches>` | Matches for a specific subcommand. |
| `.contains_id(id)` | `bool` | Argument was provided (vs default). |
| `.value_source(id)` | `Option<ValueSource>` | Where the value came from: CLI, env, default. |
| `.remove_one::<T>(id)` | `Option<T>` | Take ownership of a single value. |
| `.remove_many::<T>(id)` | `Option<Values<T>>` | Take ownership of many values. |

---

## `clap_complete::Shell` and `generate`

```rust
use clap_complete::{generate, Generator, Shell};

pub fn generate<G: Generator>(
    generator: G,
    cmd: &mut Command,
    bin_name: String,
    buf: &mut dyn Write
);
```

`Shell` enum variants: `Bash`, `Zsh`, `Fish`, `PowerShell`, `Elvish`. `Shell` implements `ValueEnum`, so `#[arg(value_enum)] shell: Shell` works directly.

`Generator` is implemented by `Shell` and by custom types. For AOT generation at build time use `clap_complete::generate_to(generator, cmd, bin_name, out_dir)`.

---

## Features flags (from `Cargo.toml`)

| Feature | Required for |
|---------|--------------|
| `derive` | `#[derive(Parser, Args, Subcommand, ValueEnum)]`. |
| `env` | `#[arg(env = "VAR")]`. |
| `string` | `Command` / `Arg` accepting owned `String` instead of `&'static str`. |
| `wrap_help` | Terminal-width help text wrapping (pulls in `terminal_size`). |
| `unicode` | Unicode-aware help formatting. |
| `color` | ANSI color in help and errors (default in `cargo` features). |
| `cargo` | `crate_version!`, `crate_authors!`, `crate_description!` macros. |
| `unstable-v5` | Opt into upcoming clap 5 behavior. |

`default` features include `std`, `color`, `help`, `usage`, `error-context`, `suggestions`. `derive`, `env`, `wrap_help` are opt-in.
