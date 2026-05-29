# MEMORY.md

Append-only log of decisions, context, and significant observations.
Read the last 3-5 entries at the start of each session.

**Rules:**
- Never delete or edit existing entries.
- Add new entries at the top (newest first).
- Use the standard format below.

---

## Entry Format

```
[YYYY-MM-DD] [CATEGORY] Title
Details. Add as much context as needed for a future session to understand this without rereading the full conversation.
```

## Categories

| Category | Use when |
|---|---|
| DECISION | An architectural or implementation choice was made |
| CONTEXT | Background information relevant to ongoing work |
| BLOCKER | A known issue or constraint that affects progress |
| RESOLVED | A previously logged BLOCKER that is now closed |

---

<!-- Add new entries above this line. Newest entries at the top. -->

[2026-05-29] [CONTEXT] Project initialized using CLAUDE Technical Project Protocol V1.9.
Base template structure created at C:\Users\matheus.bernardino\Desktop\Estrutura-base-Claude.
This directory serves as the reusable starter template for all future Claude Code projects at Nexforce.
