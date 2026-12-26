# Production Safe Landing Page & Web UI Standard (`waybetterui`)

> Credits and acknowledgments: [waybetterui (waybetterui)](https://github.com/waybetterui)

## What this project is

A multi-command Web UI guardrail and craftsmanship suite for building, upgrading, auditing, and shipping commercial landing pages and frontend interfaces without AI-slop markup, privacy leaks, consent violations, broken layouts, or sloppy motion.

## Available commands

| Command | Purpose |
|---|---|
| `waybetterui` | Complete Production-Safe Landing Page Standard with mandatory pre-flight intake |
| `enhance-ui` | Upgrade an existing site or UI from tokens up using verified `llms.txt` kit sources |
| `build-ui` | Scaffold a new landing page or frontend UI with visual direction and `llms.txt` components |
| `audit-ui` | High-signal audit covering anti-slop, accessibility, overflow, performance, and privacy |
| `fix-layout` | Root-cause padding, spacing rhythm, flex/grid truncation, CLS, and `375px` mobile fixes |
| `fix-animation` | Custom scroll-aware navbars, 60 fps `transform`/`opacity` motion, and reduced-motion safety |
| `anti-slop` | Targeted cleanup of AI tells, telemetry strips, decorative badges, and robotic copy |
| `check-legal` | GDPR/ePrivacy/CCPA checks, local asset/font hosting, consent symmetry, and licenses |

## Installation

Install the full command suite directly from GitHub:

```bash
npx skills add waybetterui/waybetterui
```

Or install a single command:

```bash
npx skills add waybetterui/waybetterui --skill enhance-ui
npx skills add waybetterui/waybetterui --skill audit-ui
```

### Claude Code Plugin / Marketplace

```text
/plugin marketplace add waybetterui/waybetterui
/plugin install waybetterui@waybetterui
```

### Multi-Agent Discovery

This repository includes ready-to-use agent manifests (`.claude-plugin`, `.cursor-plugin`, `.codex-plugin`, `AGENTS.md`, `CLAUDE.md`) and synchronized skill directories for **Antigravity** (`.agent/skills`), **Universal / Codex** (`.agents/skills`, `.codex/skills`), **Claude Code** (`.claude/skills`), **Cursor** (`.cursor/skills`), **Gemini CLI** (`.gemini/skills`), **GitHub Copilot** (`.github/skills`), **Windsurf** (`.windsurf/skills`), **Kiro**, **OpenCode**, **Qoder**, **Rovo Dev**, **Trae**, **Trae China**, **Veto**, **Mistral Vibe**, **Devin**, **Hermes**, **Pi**, **Oh My Pi**, and **DeepSeek Harness**.

For manual installation, copy the folders inside `skills/` into your agent's skills directory (for example `.agents/skills/`).

Read the complete specification in [STANDARD.md](STANDARD.md).

## License

Licensed under the [Apache License 2.0](LICENSE) ([http://www.apache.org/licenses/](http://www.apache.org/licenses/)).

![waybetterui - Production-Safe Landing Page Standard](.github/banner.jpg)
