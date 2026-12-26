# Production Safe Landing Page Standard

> Credits and acknowledgments: [waybetterui (waybetterui)](https://github.com/waybetterui)

## What this project is

This repository is a production guardrail system for building commercial landing pages that can be sold, handed off, and deployed without common frontend, privacy, legal, accessibility, and quality errors.

It is not a UI kit, a template pack, or a decorative component library. It is a set of rules, constraints, and review gates that must be applied before any code is generated.

The purpose is simple:

- Avoid typical AI-generated frontend mistakes.
- Avoid privacy and consent violations.
- Avoid unlicensed or remotely leaked assets.
- Avoid inaccessible markup.
- Avoid fake marketing patterns.
- Avoid decorative UI noise that reduces trust.
- Produce landing pages that are actually ready for real business use.

## Installation

Install as a skill directly from GitHub:

```bash
npx skills add waybetterui/waybetterui
```

To target the skill explicitly:

```bash
npx skills add waybetterui/waybetterui --skill waybetterui
```

### Claude Code Plugin / Marketplace

```text
/plugin marketplace add waybetterui/waybetterui
/plugin install waybetterui@waybetterui
```

### Multi-Agent Discovery

This repository includes ready-to-use agent manifests (`.claude-plugin`, `.cursor-plugin`, `.codex-plugin`, `AGENTS.md`, `CLAUDE.md`) and synchronized skill directories for **Antigravity** (`.agent/skills`), **Universal / Codex** (`.agents/skills`, `.codex/skills`), **Claude Code** (`.claude/skills`), **Cursor** (`.cursor/skills`), **Gemini CLI** (`.gemini/skills`), **GitHub Copilot** (`.github/skills`), **Windsurf** (`.windsurf/skills`), **Kiro**, **OpenCode**, **Qoder**, **Rovo Dev**, **Trae**, **Trae China**, **Veto**, **Mistral Vibe**, **Devin**, **Hermes**, **Pi**, **Oh My Pi**, and **DeepSeek Harness**.

For manual installation, copy `skills/waybetterui/` into your agent's skills directory (for example `.agents/skills/waybetterui/`).

Read the complete specification in [STANDARD.md](STANDARD.md).

## License

Licensed under the [Apache License 2.0](LICENSE) ([http://www.apache.org/licenses/](http://www.apache.org/licenses/)).

![waybetterui - Production-Safe Landing Page Standard](.github/banner.jpg)
