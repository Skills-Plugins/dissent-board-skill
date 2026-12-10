# Dissent Board — Cursor IDE Setup

This document covers how to use Dissent Board inside Cursor IDE.

The skill body for Cursor lives at [`.cursor/rules/dissent-board.mdc`](.cursor/rules/dissent-board.mdc) and is configured for **on-demand invocation** (`alwaysApply: false`) — unlike always-on coding methodologies that apply continuously, Dissent Board is heavyweight and is invoked deliberately for high-stakes decisions.

---

## Installation

### Inside this repo (already configured)

If you opened `dissent-board-skill/` directly in Cursor, the rule is committed at `.cursor/rules/dissent-board.mdc` and Cursor picks it up automatically.

### Add to another project

Copy the rule file into the target project:

**macOS / Linux:**

```bash
mkdir -p .cursor/rules
curl -o .cursor/rules/dissent-board.mdc \
  https://raw.githubusercontent.com/Skills-Plugins/dissent-board-skill/main/.cursor/rules/dissent-board.mdc
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path .cursor/rules | Out-Null
Invoke-WebRequest `
  -Uri https://raw.githubusercontent.com/Skills-Plugins/dissent-board-skill/main/.cursor/rules/dissent-board.mdc `
  -OutFile .cursor/rules/dissent-board.mdc
```

Then restart Cursor so the rule is loaded.

---

## How to Invoke

Dissent Board is **on-demand**. To convene the board in Cursor, ask explicitly:

> "Apply dissent-board to this plan."
>
> "Get an adversarial board review on this migration."
>
> "Tear this proposal apart before I commit to it."

The rule also auto-triggers on phrases the rule's `description` field watches for: *board review*, *dissent board*, *expert deliberation*, *tear this proposal apart*, *get adversarial review*.

For a Fast Pass on lower-stakes decisions:

> "Run a fast pass dissent board on this."

---

## Single-Context Execution Caveat

Cursor runs the assistant in a single context — there is no parallel sub-agent dispatch the way Claude Code provides. The protocol still works, but with reduced isolation between directors.

What this means in practice:

- The five directors run **sequentially** in Cursor, with hard role-switching between each.
- Convergence resistance is **lower** than in Claude Code's parallel-dispatch mode — directors share immediate context across role switches.
- The cross-examination at Phase 2 is the strongest defense against convergence; do not skip it (i.e., default to Full mode, not Fast Pass).

If a session ends 5-0 APPROVE on a non-trivial proposal — re-invoke explicitly with *"sharpen the Skeptic adversarial framing for this proposal"* and run again.

---

## Configuration

The Cursor rule frontmatter is:

```yaml
---
description: Adversarial five-director board for high-stakes decisions...
alwaysApply: false
---
```

If you want the rule to fire on every prompt in the project (not recommended for this skill — it is heavyweight by design), edit `.cursor/rules/dissent-board.mdc` and set `alwaysApply: true`.

---

## Troubleshooting

### The rule does not seem to be applied

1. Open the Cursor command palette and check that the rule is listed under Cursor Rules.
2. Confirm the file exists at `.cursor/rules/dissent-board.mdc` (case-sensitive on macOS/Linux).
3. Restart Cursor — Cursor caches rules on startup.

### The board returns 5-0 APPROVE on every session

That is convergence failure — see SKILL.md "These Guidelines Are Working If" section. In Cursor's single-context mode, sharpen the Skeptic framing in `skills/dissent-board/directors/<role>.md` (whichever director was assigned the Skeptic) and re-invoke.

### Cross-examination phase produces "I agree" with no concrete weakness

This means Cursor's single-context mode collapsed the isolation between directors. The fix is in the prompt, not the protocol — re-invoke with: *"In Phase 2, each director must identify at least one concrete weakness in another director's reasoning. 'They all look fine' is not acceptable. Run again."*

---

## Sync with Other Surfaces

The Cursor rule body is kept in sync with the canonical `skills/dissent-board/SKILL.md`. When the protocol changes, both files are updated together per the drift checklist in [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## Reporting Issues

Open issues at https://github.com/Skills-Plugins/dissent-board-skill/issues. Include:
- Cursor version
- The proposal that triggered the issue (anonymized)
- The resolution output (if any was produced)
- Expected vs actual behavior
