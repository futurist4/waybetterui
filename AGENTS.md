# WayBetterUI Agent Instructions

`skills/` contains the canonical source for the 8 Web UI skills (`waybetterui`, `enhance-ui`, `build-ui`, `audit-ui`, `fix-layout`, `fix-animation`, `anti-slop`, `check-legal`) grounded in `STANDARD.md` and `docs/`.

- Multi-agent harness copies live under `.agent/skills/`, `.agents/skills/`, `.claude/skills/`, `.codex/skills/`, `.cursor/skills/`, `.devin/skills/`, `.dsh/skills/`, `.gemini/skills/`, `.github/skills/`, `.hermes/skills/`, `.kiro/skills/`, `.omp/skills/`, `.opencode/skills/`, `.pi/skills/`, `.qoder/skills/`, `.rovodev/skills/`, `.trae/skills/`, `.trae-cn/skills/`, `.veto/skills/`, `.vibe/skills/`, and `.windsurf/skills/`.
- Whenever editing rules in `docs/` or `skills/`, keep all harness copies synchronized.
- Consult `skills/waybetterui/references/ui-sources.md` (`llms.txt` first) before scaffolding or modifying UI components.
- Licensed under the Apache License 2.0 (`LICENSE`).
