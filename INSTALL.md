# Install : Rust Skill Package

## Claude Code (local)

```bash
git clone https://github.com/OpenAEC-Foundation/Rust-Claude-Skill-Package.git
cp -r Rust-Claude-Skill-Package/skills/source/ ~/.claude/skills/rust/
```

Restart Claude Code if running. Skills auto-discover from `~/.claude/skills/`.

## As git submodule (recommended for project-specific use)

```bash
cd your-project
git submodule add https://github.com/OpenAEC-Foundation/Rust-Claude-Skill-Package.git .claude/skills/rust
git commit -m "feat: add rust skills as submodule"
```

## Via npm-agentskills

```bash
npx skills add @openaec/rust-claude-skill-package
```

## Claude.ai (web)

1. Open a Claude.ai project
2. Upload individual `SKILL.md` files from `skills/source/**/` as project knowledge
3. Skills activate based on description triggers

## Verification

After install, ask Claude :

> {{VERIFICATION_PROMPT}}

If skill activates : install successful. If not : check `~/.claude/skills/rust/` exists and contains category-folders.

## Requirements

- Rust 1.85+,edition-2024
- Claude Code (latest)
- {{ADDITIONAL_REQUIREMENTS}}
