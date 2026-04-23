# 🛡️ Claude Code Risk Check Skill

A pre-flight risk assessment skill for [Claude Code](https://claude.ai/code) that automatically identifies blindspots and risks before any recommendation that triggers an action.

## The Problem

AI assistants often give instructions without considering edge cases:
- "Just restart the runtime" → deletes all unsaved training weights
- "Run this migration" → breaks production database
- "Use this cloud service" → hits free tier limits mid-operation
- "Deploy to production" → untested dependency breaks everything

This skill forces a structured risk assessment **before** any action is taken.

## What It Checks

| Category | What It Catches |
|---|---|
| **Data & State** | Data loss risks, missing backups, ephemeral storage |
| **Cost & Limits** | Free tier caps, session timeouts, unexpected charges |
| **Time & Duration** | Unrealistic estimates, session limits, resumability |
| **Resources** | RAM/GPU limits, disk space, compatibility issues |
| **Reversibility** | Destructive operations, blast radius, rollback plans |
| **Dependencies** | Service outages, version conflicts, missing credentials |

## Installation

### Option 1: Personal (all projects)
```bash
mkdir -p ~/.claude/skills/risk-check
curl -o ~/.claude/skills/risk-check/SKILL.md \
  https://raw.githubusercontent.com/SenecoVeritas/claude-risk-check/main/SKILL.md
```

### Option 2: Per project
```bash
mkdir -p .claude/skills/risk-check
curl -o .claude/skills/risk-check/SKILL.md \
  https://raw.githubusercontent.com/SenecoVeritas/claude-risk-check/main/SKILL.md
```

## Usage

The skill activates automatically when Claude detects actions that could have consequences. You can also invoke it manually:

```
/risk-check deploy the new API version to production
```

### Example Output

```
⚠️ Risk Assessment:
- [RISK]: Database migration is irreversible → [MITIGATION]: Take snapshot before running
- [RISK]: New API version not tested against staging → [MITIGATION]: Deploy to staging first
- [RISK]: 3 dependent services may break → [MITIGATION]: Feature flag the changes
✅ Recommendation: Deploy to staging first, run integration tests, then production with feature flag
```

## Why This Exists

This skill was born from a real incident: 6 days of ML model training were lost — three times — because the AI assistant didn't warn that Google Colab VMs delete all files on session restart. A simple "mount Google Drive first" would have prevented it.

AI assistants are confident by default. This skill adds structured caution where it matters.

## Contributing

Found a blindspot this skill should catch? Open an issue or PR. The goal is to build the most comprehensive pre-flight checklist for AI-assisted development.

## License

MIT
