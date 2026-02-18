# Publishing Guide

## Pre-release checks
- Ensure `skill/SKILL.md` description is clear and accurate
- Ensure references are up-to-date with official HA docs
- Ensure no code execution helpers or suspicious patterns
- Ensure risk tiers + confirmation policy are explicit

## ClawHub
```bash
clawhub publish ./skill --slug home-assistant-master --name "Home Assistant Master" --version <x.y.z> --changelog "..."
```

## Versioning
- Patch: wording/docs/safety clarifications
- Minor: new workflows/reference coverage
- Major: behavior model/policy changes
