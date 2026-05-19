# Changelog

All notable changes to the Rust Skill Package.

Format follows [Keep a Changelog](https://keepachangelog.com/).

## [1.0.0] - 2026-05-20

### Added

- 44 deterministic Claude skills for Rust 1.85+, edition 2024, across 5 categories:
  - **core** (6) : language-versions, memory-model, type-system, async-runtime, toolchain, stdlib-overview
  - **syntax** (15) : ownership, borrowing, lifetimes, traits, generics, trait-objects, gats, pattern-matching, iterators-closures, smart-pointers, async-await, macros-declarative, macros-procedural, unsafe, edition-2024
  - **impl** (13) : cargo-project, workspaces, error-handling, async-tokio, channels, concurrency, serde, clap-cli, build-scripts, cross-compile, testing, ffi-bindgen, no-std
  - **errors** (7) : borrow-checker, lifetimes, trait-bounds, async, build-link, runtime, thiserror-anyhow
  - **agents** (3) : orchestrator, code-reviewer, compile-fix
- Each skill ships a `SKILL.md` under 500 lines plus `references/methods.md`, `references/examples.md`, `references/anti-patterns.md`. The `rust-syntax-async-await` skill adds a fourth reference file, `references/pinning.md`.
- Deep research document `docs/research/vooronderzoek-rust.md` (7587 words, 20 sections), verified against 50+ official sources.
- Discovery manifests : `package.json` `agents.skills[]` (npm-agentskills) and `agents/openai.yaml` (OpenAI Codex).
- `INDEX.md` catalog with 5 category tables and a dependency graph.
- Validation artifacts : `docs/validation/audit-report.md` (compliance score 100%) and `docs/validation/functional-test.md` (5 skills sample-tested, zero hallucinations).
- Social preview banner with OpenAEC Foundation branding.

### Methodology

- Built with the 7-phase research-first methodology from the Skill Package Workflow Template.
- All code verified against official Rust documentation via WebFetch (doc.rust-lang.org, docs.rs, blog.rust-lang.org).
- Deterministic language throughout (ALWAYS / NEVER), English-only, edition 2024 idioms.
