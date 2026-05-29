---
name: skill-suggester
description: Analyzes the current task context and recommends which available skills are relevant. Invoke at the start of complex sessions or when the user asks how to approach a task.
version: 1.0.0
---

# Skill: skill-suggester

## Purpose
Reduces friction by surfacing the right skills before work starts, rather than discovering them mid-session. Especially useful for complex or multi-step tasks.

## When to Invoke
- At the start of a session with unclear or multi-phase scope
- When the user asks "what tools do we have?" or "how should we approach this?"
- When the current task clearly matches a known skill pattern but the user has not invoked it

## Instructions

1. Read the task description or current conversation context
2. List all skills available in `skills/`
3. For each relevant skill, write one sentence explaining why it fits this task
4. If multiple skills apply, recommend an invocation order
5. If no skills are relevant, say so directly

## Output Format

```
Suggested Skills
----------------
[skill-name] — [one sentence explaining why it fits this task]
[skill-name] — [one sentence explaining why it fits this task]

Recommended order: [skill-a] → [skill-b]
```

## Skills Reference

| Skill | Primary trigger |
|---|---|
| `token-budget` | Session is long or a large task is about to start |
| `compress-session` | Context is near limit or session is ending with open items |
| `capture-feedback` | A correction or validated preference just occurred |
| `skill-suggester` | Task scope is unclear or multi-phase |
