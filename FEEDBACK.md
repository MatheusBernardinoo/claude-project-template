# FEEDBACK.md

Append-only log of corrections and validated preferences.
Read the last 5-10 entries at the start of each session.

**Rules:**
- Never delete or edit existing entries.
- Add new entries at the top (newest first).
- Record both corrections (what to stop) and validations (what to keep doing).
- Validations matter: if you only log corrections, confirmed good approaches will drift away.

---

## Entry Format

```
[YYYY-MM-DD] [CORRECTION | VALIDATION] Rule statement — lead with the behavior itself.
Why: The reason the user gave or the incident that prompted this.
Apply: The context where this rule kicks in.
```

---

<!-- Add new entries above this line. Newest entries at the top. -->

[2026-05-29] [VALIDATION] Use CLAUDE Technical Project Protocol V1.9 as the base structure for every new project.
Why: Ensures all projects start aligned with organizational standards and agent behavior rules.
Apply: Every time a new Claude Code project is initialized in the Nexforce context.
