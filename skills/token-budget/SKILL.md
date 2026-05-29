---
name: token-budget
description: Reports current token usage and remaining context budget. Warns when the session is approaching the context limit and recommends whether to continue, compress, or start fresh.
version: 1.0.0
---

# Skill: token-budget

## Purpose
Monitors token consumption so work can be planned before context degrades silently. Pairs with `compress-session` when the budget is critical.

## When to Invoke
- At the start of a long or complex session
- When the conversation has grown substantially
- Before starting a large code generation or analysis task
- When `skill-suggester` recommends it

## Instructions

When invoked:
1. Estimate tokens used based on conversation history length
2. Estimate tokens remaining before hitting the context limit
3. Assign a status: GREEN, YELLOW, or RED
4. Recommend the appropriate action

| Status | Remaining | Action |
|---|---|---|
| GREEN | > 60% | Continue |
| YELLOW | 30-60% | Consider compressing soon |
| RED | < 30% | Compress or start a new session |

If status is RED, proactively offer to invoke `compress-session`.

## Output Format

```
Token Budget Status
-------------------
Used:      ~[X]k tokens
Remaining: ~[Y]k tokens
Status:    [GREEN | YELLOW | RED]
Action:    [Continue | Consider compressing | Compress now]
```
