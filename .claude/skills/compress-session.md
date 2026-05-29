---
description: Compresses the current session by summarizing history, logging decisions to MEMORY.md, and listing open items. Invoke before context overflow or before ending a long session.
---

When invoked:

1. Summarize what was accomplished this session in 3-5 bullet points
2. List all open tasks or unresolved questions
3. Identify every decision that belongs in MEMORY.md
4. Append those decisions to `MEMORY.md` using the format: `[YYYY-MM-DD] [DECISION] description`
5. Output the summary to the user

Output exactly this format:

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
