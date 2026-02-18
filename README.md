# Home Assistant Master (OpenClaw Skill)

Safety-first Home Assistant OS operations skill for OpenClaw agents.

## What it does
- Read-only audits and diagnostics
- Automation design/review with risk controls
- Dashboard UX planning
- Voice intent mapping
- Integration risk assessment
- Backup/restore readiness checks

## Safety model
- Read-only by default
- Explicit approval before any write
- Two-step confirmation for sensitive/platform actions
- Post-action verification required

## Install
```bash
clawhub install home-assistant-master
```

## Repo contents
- `skill/` → publishable skill folder (`SKILL.md` + references)
- `docs/SECURITY.md` → security policy for contributors
- `docs/PUBLISHING.md` → release process and quality gate

## Intended audience
- Home Assistant users and operators
- OpenClaw agent builders

## License
MIT
