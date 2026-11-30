---
description: Review the current session for mistakes, friction, or user corrections, and propose minimal updates to AGENTS.md or SKILL.md files.
---

Review our current conversation from start to finish and extract durable learnings to improve my `AGENTS.md` or `SKILL.md` files.

## 1. Detect Signals
Scan the session for:
- **HIGH confidence:** Explicit rules ("remember:", "always/never"), direct corrections ("no, use X instead of Y"), or rejected tool calls with guidance.
- **MEDIUM confidence:** Recurring friction (misunderstood request, wrong approach, excessive changes, repeated back-and-forth) or implicit workflow preferences.
- **LOW confidence:** Positive reinforcement ("perfect", "exactly right") on a non-obvious approach worth standardizing.

**Filter out noise:** Ignore questions, one-off task instructions, context-specific requests, and vague feedback with no actionable rule.

## 2. Route & Deduplicate
Read the relevant target files **before** proposing any edits:
- **Global `AGENTS.md`** (`~/.pi/agent/AGENTS.md`) — universal preferences, coding discipline, tool/model choices.
- **Project `AGENTS.md`** (`./AGENTS.md`) — repo-specific conventions, commands, or architecture.
- **Specific `SKILL.md` / prompt** — corrections that happened *while executing* a specific skill or prompt (improve the skill directly instead of bloating `AGENTS.md`).
- **New skill candidate (optional)** — only flag if a repeatable multi-step workflow emerged that does not exist yet.

**Anti-bloat rule:** If an existing rule already covers a learning, do **not** add a duplicate. Diagnose why it was missed (too vague, buried, or contradictory) and propose tightening, relocating, or consolidating it instead.

## 3. Present Review
Output a compact summary table followed by minimal unified diffs:

| # | Learning | Confidence | Target File | Action |
|---|---|---|---|---|
| 1 | ... | HIGH / MED / LOW | path/to/file | Add / Tighten / Dedupe |

For each item:
- Keep rules crisp and actionable (prefer concrete `Don't: X / Do: Y` phrasing where applicable).
- Show a minimal unified diff with a one-line rationale.

## 4. Wait for Approval
Do **not** modify any files yet. Just draft the me message in the chat.
