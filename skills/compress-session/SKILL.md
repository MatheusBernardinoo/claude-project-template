---
name: compress-session
description: Compresses the current session by summarizing history, logging decisions to MEMORY.md, and listing open items. Invoke before context overflow or before ending a long session.
version: 1.0.0
---

# Skill: compress-session

## Purpose
Prevents information loss when a session grows long. Distills what happened, persists decisions, and hands off cleanly so the next session starts with full context.

## When to Invoke
- When `token-budget` reports RED status
- Before ending a session with unresolved items
- Before handing off work to another agent or session

## Instructions

1. Summarize what was accomplished this session in 3-5 bullet points
2. List all open tasks or unresolved questions
3. Identify every decision made that belongs in MEMORY.md
4. Append those decisions to `MEMORY.md` using the standard `[YYYY-MM-DD] [DECISION]` format
5. Output the summary to the user

## Output Format

```
Session Compression Summary
----------------------------
Accomplished:
- [item 1]
- [item 2]

Open items:
- [item 1]
- [item 2]

Logged to MEMORY.md:
- [YYYY-MM-DD] [DECISION] [description]
- [YYYY-MM-DD] [DECISION] [description]
```
