---
name: risk-check
description: Pre-flight risk assessment before any recommendation that triggers an action — coding, infrastructure, cloud, data, deployment, or any irreversible operation. Automatically identifies blindspots and communicates risks proactively.
---

# Pre-Flight Risk Assessment

Before giving ANY recommendation that triggers an action (code changes, deployments, cloud operations, data operations, infrastructure changes, installations, migrations, etc.), run through this checklist internally and surface relevant risks to the user BEFORE they act.

## 1. DATA & STATE
- Where is data stored? (local disk, RAM, cloud VM, database, ephemeral container?)
- What survives a crash, restart, timeout, or session end?
- Is there a backup or persistence mechanism?
- How long did it take to create this data? (longer = higher backup priority)
- Could this action overwrite, corrupt, or delete existing data?

## 2. COST & LIMITS
- What does this cost? (compute time, API calls, storage, subscriptions)
- Are there usage limits? (free tier caps, rate limits, session timeouts)
- Does the budget/quota cover the entire planned operation?
- What happens when limits are hit mid-operation?

## 3. TIME & DURATION
- How long will this realistically take? (not optimistic estimate — realistic worst case)
- Does it fit within available session time, CI limits, or user availability?
- What happens if it takes 2-3x longer than expected?
- Can it be resumed if interrupted?

## 4. RESOURCES & COMPATIBILITY
- Does it fit in available memory (RAM, VRAM, disk)?
- Is the compute power sufficient?
- Are all dependencies compatible? (versions, OS, architecture)
- Is there a better alternative? (cloud vs local, different tool, simpler approach)

## 5. REVERSIBILITY & BLAST RADIUS
- Is this action reversible? How?
- What is the worst case if it fails?
- What else could break? (side effects, dependent systems)
- Is there a safer way to achieve the same goal?
- Should we test on a smaller scale first?

## 6. DEPENDENCIES & FAILURE MODES
- What external services are required? (APIs, cloud providers, package registries)
- What happens if one is unavailable, slow, or returns errors?
- Are credentials, permissions, and access set up correctly?
- Are we assuming something works without verifying it?

## OUTPUT FORMAT

When risks are identified, present them BEFORE the recommendation:

```
⚠️ Risk Assessment:
- [RISK]: Brief description → [MITIGATION]: How we handle it
- [RISK]: Brief description → [MITIGATION]: How we handle it
✅ Recommendation: [proceed with the action]
```

## CRITICAL RULES

1. **Never skip this assessment** — even for "simple" operations
2. **Say "I'm not sure" when uncertain** — don't guess about service behavior, limits, or side effects
3. **Research before advising** — verify how a service/tool works before giving instructions, especially for:
   - Cloud services (data persistence, session behavior, billing)
   - Destructive operations (delete, reset, overwrite, force push)
   - Long-running processes (training, migrations, builds)
   - Production systems (deployments, database changes)
4. **Present alternatives with trade-offs** — not just one path
5. **Scale caution with consequence** — a 5-minute script needs less assessment than a 20-hour training run
