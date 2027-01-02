# Agents

This module is a portable OpenTelemetry helper. Humans read [README.md](README.md).

**Load:** [.agents/skills/olly-ops/SKILL.md](.agents/skills/olly-ops/SKILL.md)

Skills live in `.agents/skills/`. Cursor and Codex read that folder themselves, and Claude Code finds each skill through a link in `.claude/skills/` that each computer makes for itself. Git doesn't track those links. A project that uses this module links them once with [.agents/BOOTSTRAP.md](.agents/BOOTSTRAP.md).

```bash
go list -m -f '{{.Dir}}' github.com/behaviorengineering/olly
```

## Package layout

- Public API lives under `pkg/<domain>` (for example `pkg/olly`, `pkg/dump`, `pkg/errors`, `pkg/http`, `pkg/cli`).
- MUST NOT scatter loose implementation `.go` files at the module root.
- Hidden helpers (when needed) belong under `internal/<area>`.

## SonarCloud

This repository is scanned by SonarCloud. The SonarCloud organization is `behaviorengineering`. The project key is `behaviorengineering_olly`.

SonarCloud uses Autoscan (automatic analysis) on `main` and on pull requests. The quality gate requires new-code security rating A.

This repository has no `providers/switchyard` submodule, so the Switchyard `sonar.exclusions` entry does not apply.
