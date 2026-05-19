# clap 4.x: end-to-end examples

Verified against https://docs.rs/clap/latest/clap/ and https://docs.rs/clap_complete/latest/clap_complete/ on 2026-05-19.

Each example is a complete, compilable program. Place the `Cargo.toml` snippet in your manifest and the Rust code in `src/main.rs` (or `src/bin/<name>.rs`).

---

## Example 1: Single-binary CLI with positional + flag

```toml
[package]
name = "wordcount"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"

[dependencies]
clap = { version = "4.6", features = ["derive"] }
```

```rust
use clap::Parser;
use std::fs;
use std::path::PathBuf;

/// Count words in a file.
#[derive(Parser, Debug)]
#[command(name = "wordcount", version, about)]
struct Cli {
    /// Input file
    file: PathBuf,

    /// Count lines instead of words
    #[arg(short, long)]
    lines: bool,

    /// Count characters instead of words
    #[arg(short, long, conflicts_with = "lines")]
    chars: bool,
}

fn main() -> std::io::Result<()> {
    let cli = Cli::parse();
    let contents = fs::read_to_string(&cli.file)?;
    let count = if cli.lines {
        contents.lines().count()
    } else if cli.chars {
        contents.chars().count()
    } else {
        contents.split_whitespace().count()
    };
    println!("{count}");
    Ok(())
}
```

Usage:
```
wordcount data.txt
wordcount --lines data.txt
wordcount -c data.txt
```

---

## Example 2: Subcommand tree (git-lite)

```toml
[dependencies]
clap = { version = "4.6", features = ["derive"] }
anyhow = "1"
```

```rust
use clap::{Args, Parser, Subcommand};
use std::path::PathBuf;

#[derive(Parser, Debug)]
#[command(name = "git-lite", version, about = "A minimal git clone")]
struct Cli {
    #[command(flatten)]
    globals: GlobalOpts,

    #[command(subcommand)]
    command: Commands,
}

#[derive(Args, Debug)]
struct GlobalOpts {
    /// Path to the repository root
    #[arg(long, env = "GITLITE_REPO", default_value = ".")]
    repo: PathBuf,

    /// Suppress non-essential output
    #[arg(short, long, global = true)]
    quiet: bool,
}

#[derive(Subcommand, Debug)]
enum Commands {
    /// Stage files
    Add {
        paths: Vec<PathBuf>,
    },
    /// Record a commit
    Commit {
        #[arg(short, long)]
        message: String,

        /// Sign the commit
        #[arg(short = 'S', long)]
        sign: bool,
    },
    /// Manage remotes
    Remote {
        #[command(subcommand)]
        action: RemoteAction,
    },
}

#[derive(Subcommand, Debug)]
enum RemoteAction {
    /// Add a remote
    Add { name: String, url: String },
    /// Remove a remote
    Remove { name: String },
    /// List remotes
    List,
}

fn main() -> anyhow::Result<()> {
    let cli = Cli::parse();
    match cli.command {
        Commands::Add { paths } => println!("add {} paths in {:?}", paths.len(), cli.globals.repo),
        Commands::Commit { message, sign } => println!("commit '{message}' sign={sign}"),
        Commands::Remote { action } => match action {
            RemoteAction::Add { name, url } => println!("remote add {name} {url}"),
            RemoteAction::Remove { name } => println!("remote remove {name}"),
            RemoteAction::List => println!("listing remotes"),
        },
    }
    Ok(())
}
```

Usage:
```
git-lite add src/main.rs README.md
git-lite commit -m "init"
git-lite remote add origin git@host:repo.git
GITLITE_REPO=/tmp/r git-lite --quiet commit -m "x"
```

---

## Example 3: ValueEnum for output format

```rust
use clap::{Parser, ValueEnum};

#[derive(Copy, Clone, Debug, ValueEnum)]
enum Format {
    Json,
    Yaml,
    Toml,
}

#[derive(Parser, Debug)]
#[command(version)]
struct Cli {
    /// Output format
    #[arg(short, long, value_enum, default_value_t = Format::Json)]
    format: Format,

    /// Pretty-print
    #[arg(short, long)]
    pretty: bool,
}

fn main() {
    let cli = Cli::parse();
    match cli.format {
        Format::Json => println!("json pretty={}", cli.pretty),
        Format::Yaml => println!("yaml pretty={}", cli.pretty),
        Format::Toml => println!("toml pretty={}", cli.pretty),
    }
}
```

`--help` automatically shows `[possible values: json, yaml, toml]`.

---

## Example 4: Custom value_parser with range and validation

```rust
use clap::{Parser, value_parser};
use std::net::IpAddr;

fn parse_addr(s: &str) -> Result<IpAddr, String> {
    s.parse().map_err(|e| format!("`{s}` is not a valid IP: {e}"))
}

#[derive(Parser, Debug)]
#[command(version)]
struct Cli {
    /// Bind address
    #[arg(long, value_parser = parse_addr, default_value = "0.0.0.0")]
    addr: IpAddr,

    /// Bind port (1024-65535)
    #[arg(long, value_parser = value_parser!(u16).range(1024..=65535), default_value_t = 8080)]
    port: u16,

    /// Worker count (1-64)
    #[arg(long, value_parser = value_parser!(u32).range(1..=64), default_value_t = 4)]
    workers: u32,
}

fn main() {
    let cli = Cli::parse();
    println!("listen {}:{} with {} workers", cli.addr, cli.port, cli.workers);
}
```

---

## Example 5: Env-var fallback for secrets

```rust
use clap::Parser;

#[derive(Parser, Debug)]
#[command(version)]
struct Cli {
    /// API token (also reads $MYAPP_TOKEN). Required.
    #[arg(long, env = "MYAPP_TOKEN", required = true, hide_env_values = true)]
    token: String,

    /// Endpoint URL (also reads $MYAPP_ENDPOINT).
    #[arg(long, env = "MYAPP_ENDPOINT", default_value = "https://api.example.com")]
    endpoint: String,
}

fn main() {
    let cli = Cli::parse();
    println!("endpoint={} token=*** (len {})", cli.endpoint, cli.token.len());
}
```

`hide_env_values = true` keeps the env value out of `--help`. Without it, the help text prints the current value of the env var, which leaks secrets.

Cargo entry requires the `env` feature:
```toml
clap = { version = "4.6", features = ["derive", "env"] }
```

---

## Example 6: Dynamic plugin host (builder API)

```rust
use clap::{Arg, ArgAction, Command, value_parser};

fn discover_plugins() -> Vec<String> {
    // In a real app, scan PATH for myapp-* binaries.
    vec!["build".into(), "deploy".into(), "lint".into()]
}

fn build_cli(plugins: &[String]) -> Command {
    let mut cmd = Command::new("myapp")
        .version("1.0")
        .about("Plugin-driven CLI")
        .arg(
            Arg::new("verbose")
                .short('v')
                .long("verbose")
                .global(true)
                .action(ArgAction::Count)
                .help("Increase verbosity (-v, -vv)"),
        )
        .arg(
            Arg::new("config")
                .long("config")
                .global(true)
                .value_parser(value_parser!(std::path::PathBuf))
                .help("Path to config file"),
        );

    for plugin in plugins {
        cmd = cmd.subcommand(
            Command::new(plugin.clone())
                .about(format!("Run the `{plugin}` plugin"))
                .arg(
                    Arg::new("args")
                        .num_args(0..)
                        .trailing_var_arg(true)
                        .allow_hyphen_values(true),
                ),
        );
    }
    cmd
}

fn main() {
    let plugins = discover_plugins();
    let matches = build_cli(&plugins).get_matches();
    let verbose = matches.get_count("verbose");
    let config: Option<&std::path::PathBuf> = matches.get_one("config");

    if let Some((name, sub_matches)) = matches.subcommand() {
        let args: Vec<&String> = sub_matches
            .get_many::<String>("args")
            .map(|v| v.collect())
            .unwrap_or_default();
        println!("plugin={name} verbose={verbose} config={config:?} args={args:?}");
    } else {
        println!("no subcommand given");
    }
}
```

---

## Example 7: Shell completions subcommand

```toml
[dependencies]
clap = { version = "4.6", features = ["derive"] }
clap_complete = "4.6"
```

```rust
use clap::{CommandFactory, Parser, Subcommand};
use clap_complete::{generate, Shell};
use std::io;

#[derive(Parser, Debug)]
#[command(name = "myapp", version, about)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand, Debug)]
enum Commands {
    /// Run the main action
    Run,
    /// Print shell completions to stdout
    Completions {
        /// Target shell
        #[arg(value_enum)]
        shell: Shell,
    },
}

fn main() {
    let cli = Cli::parse();
    match cli.command {
        Commands::Run => println!("running"),
        Commands::Completions { shell } => {
            let mut cmd = Cli::command();
            let name = cmd.get_name().to_string();
            generate(shell, &mut cmd, name, &mut io::stdout());
        }
    }
}
```

Install paths (write the output where the shell looks):

| Shell | Command | Destination |
|-------|---------|-------------|
| Bash | `myapp completions bash > ~/.bash_completion.d/myapp` | sourced by `.bashrc`. |
| Bash (system) | `sudo myapp completions bash > /etc/bash_completion.d/myapp` | global. |
| Zsh | `myapp completions zsh > "${fpath[1]}/_myapp"` | first fpath dir. |
| Fish | `myapp completions fish > ~/.config/fish/completions/myapp.fish` | per-user. |
| PowerShell | `myapp completions power-shell >> $PROFILE` | append to profile. |
| Elvish | `myapp completions elvish > ~/.elvish/lib/myapp.elv` | per-user. |

---

## Example 8: Testing with `try_parse_from`

```rust
use clap::Parser;

#[derive(Parser, Debug, PartialEq)]
#[command(name = "calc")]
struct Cli {
    #[arg(short, long, default_value_t = 0.0)]
    base: f64,

    #[arg(short, long)]
    add: Option<f64>,

    /// Multiplier
    #[arg(short, long, default_value_t = 1.0)]
    mul: f64,
}

#[cfg(test)]
mod tests {
    use super::*;
    use clap::CommandFactory;

    #[test]
    fn defaults() {
        let cli = Cli::try_parse_from(["calc"]).unwrap();
        assert_eq!(cli.base, 0.0);
        assert_eq!(cli.add, None);
        assert_eq!(cli.mul, 1.0);
    }

    #[test]
    fn long_flags() {
        let cli = Cli::try_parse_from(["calc", "--base", "10", "--add", "5"]).unwrap();
        assert_eq!(cli.base, 10.0);
        assert_eq!(cli.add, Some(5.0));
    }

    #[test]
    fn invalid_number_is_error() {
        let err = Cli::try_parse_from(["calc", "--base", "abc"]).unwrap_err();
        assert_eq!(err.kind(), clap::error::ErrorKind::ValueValidation);
    }

    #[test]
    fn cli_is_well_formed() {
        Cli::command().debug_assert();
    }
}
```

---

## Example 9: Repeated flag for verbosity

```rust
use clap::{ArgAction, Parser};

#[derive(Parser, Debug)]
#[command(version)]
struct Cli {
    /// Increase verbosity (use -v, -vv, -vvv ...).
    #[arg(short, long, action = ArgAction::Count)]
    verbose: u8,

    /// Decrease verbosity.
    #[arg(short, long, action = ArgAction::Count)]
    quiet: u8,
}

fn main() {
    let cli = Cli::parse();
    let level: i32 = i32::from(cli.verbose) - i32::from(cli.quiet);
    println!("log level = {level}");
}
```

Usage: `myapp -vvv` -> `cli.verbose == 3`, `level == 3`. `myapp -qq` -> `cli.quiet == 2`, `level == -2`.

---

## Example 10: Group of mutually exclusive flags

```rust
use clap::{ArgGroup, Parser};

#[derive(Parser, Debug)]
#[command(group(
    ArgGroup::new("output")
        .required(true)
        .args(["json", "yaml", "toml"]),
))]
struct Cli {
    #[arg(long)]
    json: bool,

    #[arg(long)]
    yaml: bool,

    #[arg(long)]
    toml: bool,
}

fn main() {
    let cli = Cli::parse();
    println!("{cli:?}");
}
```

Calling `myapp` with no flag errors out. Calling `myapp --json --yaml` errors out. Calling `myapp --json` succeeds.
