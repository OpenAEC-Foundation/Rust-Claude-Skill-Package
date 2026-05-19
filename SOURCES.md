# Sources : Rust Skill Package

## Approved Sources

All skill content MUST be verified against these approved sources. No unverified blog posts or AI-generated content.

### Primary Sources

| Source | URL | Type | Last Verified |
|--------|-----|------|---------------|
| The Rust Programming Language (Book) | https://doc.rust-lang.org/book/ | Official Tutorial | Not yet |
| Rust Standard Library | https://doc.rust-lang.org/std/ | Official API Reference | Not yet |
| The Rust Reference | https://doc.rust-lang.org/reference/ | Language Reference | Not yet |
| Rust Edition Guide | https://doc.rust-lang.org/edition-guide/ | Edition Reference | Not yet |
| Cargo Book | https://doc.rust-lang.org/cargo/ | Build System | Not yet |
| Rustonomicon | https://doc.rust-lang.org/nomicon/ | Unsafe Rust | Not yet |
| Rust by Example | https://doc.rust-lang.org/rust-by-example/ | Pattern Examples | Not yet |
| Async Book | https://rust-lang.github.io/async-book/ | Async Reference | Not yet |
| Rust Blog : Release Notes | https://blog.rust-lang.org/ | Version Changelog | Not yet |
| Rust Forge | https://forge.rust-lang.org/ | Release Process | Not yet |
| Tokio Documentation | https://docs.rs/tokio/latest/tokio/ | Async Runtime | Not yet |
| Tokio Tutorial | https://tokio.rs/tokio/tutorial | Async Patterns | Not yet |
| Serde Documentation | https://serde.rs/ | Serialization | Not yet |
| Anyhow Documentation | https://docs.rs/anyhow/latest/anyhow/ | Error Handling | Not yet |
| Thiserror Documentation | https://docs.rs/thiserror/latest/thiserror/ | Error Derive | Not yet |
| Clap Documentation | https://docs.rs/clap/latest/clap/ | CLI Parsing | Not yet |
| Regex Documentation | https://docs.rs/regex/latest/regex/ | Regex Engine | Not yet |
| UUID Documentation | https://docs.rs/uuid/latest/uuid/ | UUID Generation | Not yet |
| The Cargo Book : Workspaces | https://doc.rust-lang.org/cargo/reference/workspaces.html | Workspaces | Not yet |
| The Little Book of Rust Macros | https://veykril.github.io/tlborm/ | Macro Reference | Not yet |
| Rust API Guidelines | https://rust-lang.github.io/api-guidelines/ | Idioms | Not yet |
| Rust Clippy Lints | https://rust-lang.github.io/rust-clippy/master/ | Lint Reference | Not yet |

### Secondary Sources (use only when primary is insufficient)

| Source | URL | Type | Last Verified |
|--------|-----|------|---------------|
| Rust GitHub Issues | https://github.com/rust-lang/rust/issues | Real-world bug patterns | Not yet |
| Rust Internals Forum | https://internals.rust-lang.org/ | Design discussion | Not yet |
| This Week in Rust | https://this-week-in-rust.org/ | Ecosystem updates | Not yet |
| Rust RFCs | https://rust-lang.github.io/rfcs/ | Feature design | Not yet |
| Rust Compiler Error Index | https://doc.rust-lang.org/error_codes/error-index.html | Error codes E0001+ | Not yet |
| Rust Performance Book | https://nnethercote.github.io/perf-book/ | Performance idioms | Not yet |

## Verification Rules

1. **Primary sources ONLY**: Official docs > source code > official tutorials
2. **NEVER use**: Random blog posts, unverified StackOverflow answers, AI-generated content without verification
3. **Version-check**: Ensure source matches target version (Rust 1.85+, edition 2024)
4. **Date-check**: Note last verification date per source
5. **Cross-reference**: If official docs are sparse, verify against rustc source code on github.com/rust-lang/rust
6. **WebFetch**: ALWAYS use WebFetch to verify against latest official documentation (D-006)
7. **Edition 2024 awareness**: Several patterns changed in edition 2024 (capture rules, lifetime defaults, prelude). Verify edition explicitly.

## Source Addition Protocol

When discovering a new source during research:
1. Verify it's official or maintained by core team (rust-lang org or known crate-maintainer)
2. Add to appropriate table above
3. Set "Last Verified" to current date
4. Record in LESSONS.md if the source revealed significant insights
