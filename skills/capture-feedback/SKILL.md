---
name: capture-feedback
description: Captures user corrections or validations and appends them to FEEDBACK.md immediately. Invoke as soon as any behavioral correction or confirmed preference occurs during the session.
version: 1.0.0
---

# Skill: capture-feedback

## Purpose
Prevents the same mistake from repeating across sessions by persisting corrections as soon as they happen. Also captures confirmed good approaches so they are not abandoned later.

## When to Invoke
- The user says "no, don't do that", "stop X", or corrects an output
- The user confirms an approach worked: "yes, exactly", "perfect", "keep doing that"
- Any non-obvious behavioral preference is revealed during the session

## Instructions

1. Classify the feedback: CORRECTION or VALIDATION
2. State the rule clearly, leading with the behavior itself (not the context)
3. Record the reason (Why:)
4. Record when it applies (Apply:)
5. Append to `FEEDBACK.md` using the entry format below
6. Confirm to the user: "Captured in FEEDBACK.md."

## Entry Format

```
[YYYY-MM-DD] [CORRECTION | VALIDATION] Rule statement
Why: Reason provided by user or inferred from the correction
Apply: Context or situation where this rule should be active
```

## Notes
- Record from both failure AND success. Only logging corrections creates a drift toward excessive caution.
- One entry per distinct rule. Do not bundle multiple corrections into one entry.
- If the feedback updates an existing rule, note that the earlier entry is superseded.
