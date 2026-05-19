# Rust : Claude Skill Package

<p align="center">
  <img src="docs/social-preview.png" alt="44 Deterministic Skills for Rust" width="100%">
</p>

![Claude Code Ready](https://img.shields.io/badge/Claude_Code-Ready-blue?style=flat-square)
![Rust](https://img.shields.io/badge/Rust-1.85+_edition_2024-0A66C2?style=flat-square)
![Skills](https://img.shields.io/badge/Skills-44-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)
![Agent Skills](https://img.shields.io/badge/agent--skills-compatible-purple?style=flat-square)

**44 deterministic Claude skills for Rust 1.85+, edition 2024 : ownership, borrowing, lifetimes, traits, generics, async, macros, unsafe, cargo, error handling, and more. Companion to the Tauri-2 skill package.**

Built on the [Agent Skills](https://agentskills.org) open standard. Discoverable via npm-agentskills manifest and OpenAI Codex skill discovery.

## Why This Exists

Without skills, Claude reaches for `.clone()` to silence the borrow checker instead of restructuring:

```rust
// Wrong : clone to dodge a move error, paying an allocation on every call
fn process(data: Vec<String>) -> usize {
    let copy = data.clone();
    analyze(data);
    copy.len()
}
```

With this skill package, Claude reads the length before the move and keeps zero-cost ownership:

```rust
// Correct : take what you need before transferring ownership
fn process(data: Vec<String>) -> usize {
    let len = data.len();
    analyze(data);
    len
}
```

## What's Inside

| Category | Count | Purpose |
|----------|:-----:|---------|
| **core/** | 6 | Architecture, runtime model, cross-cutting concerns |
| **syntax/** | 15 | Language mechanics, API syntax, code patterns |
| **impl/** | 13 | Step-by-step development workflows |
| **errors/** | 7 | Error codes, debugging, recovery recipes |
| **agents/** | 3 | Routing, code review, compile-error iteration |
| **Total** | **44** | |

See [INDEX.md](INDEX.md) for the complete skill catalog with descriptions and dependency graph.

## Installation

### Claude Code (recommended)

```bash
# Clone the full package
git clone https://github.com/OpenAEC-Foundation/Rust-Claude-Skill-Package.git
cp -r Rust-Claude-Skill-Package/skills/source/ ~/.claude/skills/rust/
```

### As git submodule

```bash
git submodule add https://github.com/OpenAEC-Foundation/Rust-Claude-Skill-Package.git .claude/skills/rust
```

### Via npm-agentskills standard

```bash
npx skills add @openaec/rust-claude-skill-package
```

### Claude.ai (web)

Upload individual SKILL.md files as project knowledge.

## Skill Structure

Every skill follows 3-level progressive disclosure:

```
rust-{category}-{topic}/
├── SKILL.md              # Main guidance (< 500 lines)
└── references/
    ├── methods.md        # Complete API signatures
    ├── examples.md       # Working code examples
    └── anti-patterns.md  # What NOT to do (with explanations)
```

YAML frontmatter uses folded scalar `>`, "Use when..." opener, and a `Keywords:` line with technical + symptom-based + plain-language terms for maximum discoverability.

## Quality Guarantees

- **Deterministic language** : ALWAYS / NEVER, no "you might consider"
- **Version-explicit code** : every example annotated with applicable versions
- **WebFetch-verified** : all code-snippets validated against official docs
- **CI/CD validated** : frontmatter, line count, structure, language, em-dash checks on every push
- **Compliance audit** : score >= 90% required for releases

## Companion Skills : Cross-Technology Integration

For projects combining Rust with other AEC technologies, see [Cross-Tech-AEC-Claude-Skill-Package](https://github.com/OpenAEC-Foundation/Cross-Tech-AEC-Claude-Skill-Package).

## Related Skill Packages (OpenAEC Foundation)

| Package | Skills | Repo |
|---------|--------|------|
| Blender-Bonsai-ifcOpenshell-Sverchok | 73 | [Link](https://github.com/OpenAEC-Foundation/Blender-Bonsai-ifcOpenshell-Sverchok-Claude-Skill-Package) |
| Frappe | 61 | [Link](https://github.com/OpenAEC-Foundation/Frappe_Claude_Skill_Package) |
| Speckle | 25 | [Link](https://github.com/OpenAEC-Foundation/Speckle-Claude-Skill-Package) |

See full list at [OpenAEC-Foundation](https://github.com/OpenAEC-Foundation).

## License

MIT : OpenAEC Foundation

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Built with the [Skill Package Workflow Template](https://github.com/OpenAEC-Foundation/Skill-Package-Workflow-Template) methodology.
