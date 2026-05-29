---
description: Reports token usage and remaining context budget. Warns when the session is approaching the limit and recommends whether to continue, compress, or start fresh.
---

When invoked, estimate token consumption based on conversation history length and report:

1. Approximate tokens used so far
2. Approximate tokens remaining before hitting the context limit
3. A status: GREEN (>60% remaining), YELLOW (30-60%), or RED (<30%)
4. The recommended action for that status

| Status | Remaining | Action |
|---|---|---|
| GREEN | > 60% | Continue |
| YELLOW | 30-60% | Consider compressing soon |
| RED | < 30% | Compress or start a new session |

If status is RED, proactively offer to invoke `compress-session`.

Output exactly this format:

```
Token Budget Status
-------------------
Used:      ~[X]k tokens
Remaining: ~[Y]k tokens
Status:    [GREEN | YELLOW | RED]
Action:    [Continue | Consider compressing | Compress now]
```
