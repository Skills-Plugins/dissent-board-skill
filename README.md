# Dissent Board

> *A five-director adversarial board that tears your proposal apart before you ship it.
> Forces real dissent, evidence-backed opinions, and a mandatory skeptic role —
> built so the board surfaces flaws, not so it manufactures consensus.*

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.2.1-green.svg)](skills/dissent-board/SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Plugin-blueviolet.svg)](https://docs.anthropic.com/en/docs/claude-code)

**🇮🇱 [קרא ב-עברית — README.he.md](README.he.md)**

---

## Who This Is For

You are about to ship a decision that you will live with. An architecture choice, a schema migration, a production deploy, an ADR you're about to commit. You want a real critique — not LLM cheerleading that approves whatever you wrote.

The typical user is a **senior engineer, tech lead, or staff engineer** working with Claude Code (or any agent that supports the Agent Skills standard) who has a non-trivial plan and wants it stress-tested before code is written, before a migration runs, before a deploy ships.

If your decision is reversible in five minutes — this skill is not for you. If undoing your decision in six months will cost a week of work — this is exactly for you.

---

## What You'll Get From a Session

A single Markdown resolution that tells you:

1. **Action** — what to do next (one sentence at the top).
2. **Verdict** — APPROVED, APPROVED WITH CONDITIONS, APPROVED WITH REVIEW, REJECTED, or ESCALATED.
3. **Blocking concerns** — what must change before you proceed, each with a file/line citation.
4. **Conditions** — operative checks that close each concern.
5. **Dissent** — full reasoning from any director voting against majority.
6. **Auditor findings** — calibration, evidence, veto-validity, and hard-rule checks.
7. **Skeptic report** — three concrete risks the assigned skeptic found in your proposal.

A real session ends with one of three feelings: *"I'm shipping with confidence"* (APPROVED), *"I almost shipped something broken — glad I checked"* (REJECTED), or *"This needs human attention, not auto-resolution"* (ESCALATED).

---

## The Problem This Solves

When you ask an LLM to "act as a board of experts and review this proposal," you get a predictable failure pattern:

- **Convergence** — all five "directors" approve, because parallel sub-agents share training and bias
- **Sycophancy** — the board tells you what you want to hear, because the proposal frames the question
- **Theater** — votes look serious, but scores are arbitrary and not tied to cited findings
- **Domain crossover** — every director comments on everything; no one goes deep on anything
- **Tie collapse** — when the board disagrees, an automatic tiebreaker (usually "the architect wins") quietly defeats the disagreement

Dissent Board exists to eliminate all of them.

---

## What It Enforces

| Pressure | Counterweight |
|---|---|
| Convergence | Phase 2 cross-examination — each director must find a concrete weakness in another director's reasoning, or the round is void |
| Sycophancy | Every finding requires `file:line` or quoted-passage evidence; unsupported claims are dropped by the Auditor |
| Theater | A separate Auditor pass validates that scores are calibrated against cited concerns |
| Domain crossover | Each director has an explicit Out-of-Bounds section; out-of-domain veto is flagged invalid |
| Tie collapse | No automatic tiebreaker — ties escalate to the human with a polarization report |
| Skeptic absence | One director is assigned the Skeptic role and must surface ≥ 3 concrete risks, or the session is invalid |
| Hard-rule bypass | Director profiles declare hard rules (e.g., CPO cannot APPROVE without a named user role); Auditor enforces them |

---

## Before & After

| Without Dissent Board | With Dissent Board |
|---|---|
| "All five experts agree — looks great." | One director finds a buried flaw the proposal hid; vote becomes 4-1 with veto |
| Generic concerns ("scaling risk", "needs more testing") | Concerns cite `src/api/items.ts:42` and quote the line that fails |
| Score 8/10 with three serious concerns | Auditor flags calibration failure; score must be re-defended |
| "Should we ship it?" → "Yes" | "Should we ship it?" → "Not until these three blocking concerns are closed" |
| Tie quietly resolved by the loudest voice | Tie escalated to a human with full polarization report |
| Security flagged as "watch out for vulnerabilities" | Security vetoes with named CWE, input path, and remediation file |
| LLM hallucinates a commit hash that doesn't exist | Auditor runs `git log`, drops the unsupported claim, documents the drop |

---

## The Protocol

Four phases. No phase is optional in Full mode.

```
PHASE 1 — Independent Assessment        (parallel × 5)
   ↓
PHASE 2 — Cross-Examination             (parallel × 5)
   ↓
PHASE 3 — Final Vote                    (parallel × 5)
   ↓
PHASE 4 — Audit & Resolution            (1 Auditor pass)
```

Each director assesses independently, then re-runs with the other four assessments as input and is required to find at least one concrete weakness in another's reasoning. A separate Auditor then validates calibration, evidence, veto validity, and director-specific hard rules — and produces the resolution.

A **Fast Pass** variant collapses parallel phases into a single multi-lens pass for lower-stakes reviews. Fast Pass is requested explicitly; the default is Full.

See [`SKILL.md`](skills/dissent-board/SKILL.md) for the complete protocol.

---

## The Five Directors

| Director | Domain | Veto Authority |
|---|---|---|
| **CA** — Chief Architect | System design, scalability, technical debt | Breaking changes, unbounded resources, schema-breaking migrations |
| **CPO** — Chief Product Officer | User value, scope, prioritization | Scope ≥ 2× spec, feature with no clear user problem |
| **CSO** — Chief Security Officer | AuthN, data, input, compliance | Data leak, auth bypass, secrets in code, untrusted input to sensitive sink |
| **COO** — Chief Operations Officer | Feasibility, cost, deployment, rollback | No rollback on destructive op, unbounded cost, single point of failure |
| **CXO** — Chief Experience Officer | Usability, accessibility, journey | WCAG AA failures on critical path, no keyboard access |

A veto inside a director's own domain blocks approval even on a 4-1 majority — unless the human explicitly overrides. Veto outside the director's domain is flagged invalid by the Auditor.

Each director's full lens, evidence requirements, red flags, hard rules, and skeptic framing are in [`skills/dissent-board/directors/`](skills/dissent-board/directors/).

**Board topology in v0.x:** fixed at five directors. Pluggable topology (custom roles, custom domain weights) is planned for v1.0.

---

## The Skeptic Role

One director is assigned the Skeptic each session, selected by proposal domain affinity:

| Proposal type | Skeptic |
|---|---|
| Security-sensitive (auth, data, PII) | CSO |
| Architecture / system design / migrations | CA |
| User-facing feature / UX-driven | CXO |
| Operational / infra / deploy / cost | COO |
| Product / scope / prioritization | CPO |
| Mixed / unclear | Escalated for domain selection |

The Skeptic must surface ≥ 3 concrete risks with evidence. "Looks fine to me" voids the Skeptic pass and forces a re-run with stronger adversarial framing.

---

## The Auditor

A sixth pass that does not vote — it validates the board.

| Check | What it does |
|---|---|
| **Calibration** | Score must match severity of cited concerns. Score 8 with two BLOCKING concerns is flagged. |
| **Evidence** | Every claim must trace to `file:line` or a quoted passage. Unsupported claims are dropped. High-impact claims (e.g., commit hashes) are spot-checked against `git log`. |
| **Veto validity** | Vetoes outside the director's domain are flagged invalid. |
| **Hard-rule check** | Director-specific hard rules are enforced (e.g., CPO cannot APPROVE without a named user role; CXO cannot APPROVE with BLOCKING WCAG issues on the critical path). |

The Auditor then aggregates the (corrected) vote and produces the final resolution.

---

## Cost

A board session is bounded. The protocol declares upper limits so you can plan token budget, time, and cost.

| Mode | Max LLM invocations | Typical proposal cost |
|---|---|---|
| **Full** | 16 (5 + 5 + 5 + 1) | Substantial — large proposals can be several dollars per session |
| **Fast Pass** | 3 (1 multi-lens + 1 multi-vote + 1 Auditor) | Roughly 1/5 of Full |

**Hard ceiling:** 20 LLM invocations per session. Beyond that, the assistant escalates to the human.

When in doubt — start with Fast Pass to validate that the proposal merits the full board.

---

## When to Invoke

| Invoke | Don't invoke |
|---|---|
| Production deploy decisions | "Should I rename this variable?" |
| Schema migrations | Style preferences |
| ADRs / architecture decisions | Throwaway scripts |
| New feature proposals (non-trivial) | Quick prototypes |
| Breaking API changes | Decisions with no real downside if wrong |
| Security-sensitive flows | Tasks with a clear single correct answer |
| Plan reviews before execution | Anything where you want validation, not critique |

If you invoke on a "Don't invoke" item, the skill declines and offers a single-director review instead.

---

## Installation — Quick Decision

| Your setup | Use |
|---|---|
| **Claude Code (CLI)** | Option A — plugin install (recommended) |
| **Claude.ai (web/desktop)** | Option B — paste into Skills |
| **Cursor IDE** | Option G — `.cursor/rules` rule |
| **Codex CLI** | Option H — bundled skill |
| **Project-scoped (share with team)** | Option D — `.claude/skills/` in repo |
| **No installer / minimal** | Option F — paste `CLAUDE.md` content |
| **Other / advanced** | See full Options A–H below |

---

## Installation Options

### Option A — Claude Code Plugin (recommended)

In a Claude Code session, run:

```
/plugin marketplace add Skills-Plugins/dissent-board-skill
/plugin install dissent-board@dissent-board
```

The skill is installed globally across all your Claude Code sessions immediately.

### Option B — Claude.ai (Web & Desktop)

1. Go to **claude.ai → Customize → Skills**
2. Click **+** → **Create skill**
3. Paste the contents of [`skills/dissent-board/SKILL.md`](skills/dissent-board/SKILL.md) into the skill editor
4. Name it `dissent-board` and save
5. Toggle it on

For full board operation on Claude.ai, also paste each of the five director profiles from [`skills/dissent-board/directors/`](skills/dissent-board/directors/) as additional skill files, or include them inline.

### Option C — Personal install (all your projects)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/Skills-Plugins/dissent-board-skill.git \
  ~/.claude/skills/dissent-board
```

**Multi-tenant/shared hosts:** session records under `.claude/board-sessions/` inherit your umask. On a host shared with other users, harden permissions explicitly:

```bash
chmod 700 ~/.claude/
chmod 600 ~/.claude/board-sessions/*.md
```

See [`SECURITY.md`](SECURITY.md) for the full retention/persistence threat model.

### Option D — Project install (shared with team)

```bash
mkdir -p .claude/skills
git clone https://github.com/Skills-Plugins/dissent-board-skill.git \
  .claude/skills/dissent-board
git add .claude/skills/
git commit -m "chore: add Dissent Board skill"
```

### Option E — One-liner (no git required)

Download just the core skill file:

```bash
mkdir -p ~/.claude/skills/dissent-board && \
  curl -o ~/.claude/skills/dissent-board/SKILL.md \
  https://raw.githubusercontent.com/Skills-Plugins/dissent-board-skill/main/skills/dissent-board/SKILL.md
```

The one-liner installs only `SKILL.md`. The five director profiles will not be available — use Option A, C, or D for full board operation.

### Option F — CLAUDE.md paste (zero-install, works everywhere)

The [`CLAUDE.md`](CLAUDE.md) file contains the complete methodology without YAML frontmatter — ready to paste directly into any project.

1. Copy the contents of [`CLAUDE.md`](CLAUDE.md)
2. Paste into your project's `CLAUDE.md` file (merge with existing content if needed)

Suitable for environments without skill loading.

### Option G — Cursor IDE

Copy the committed Cursor rule into your project:

```bash
mkdir -p .cursor/rules
curl -o .cursor/rules/dissent-board.mdc \
  https://raw.githubusercontent.com/Skills-Plugins/dissent-board-skill/main/.cursor/rules/dissent-board.mdc
```

See [`CURSOR.md`](CURSOR.md) for full Cursor setup, invocation, and troubleshooting.

### Option H — Codex CLI

A Codex-compatible skill is bundled at [`skills/dissent-board`](skills/dissent-board), including [`agents/openai.yaml`](skills/dissent-board/agents/openai.yaml) for Codex UI metadata.

```bash
mkdir -p ~/.codex/skills
cp -R skills/dissent-board ~/.codex/skills/
```

Restart Codex, then invoke explicitly with `$dissent-board`.

See [`CODEX.md`](CODEX.md) for full Codex setup, configuration, and troubleshooting.

---

## How to Use

Once installed, you can invoke Dissent Board on any high-stakes decision:

> "Apply dissent-board to this plan."
>
> "Get adversarial review on this proposal."
>
> "Convene the board for this migration."
>
> "Tear this design apart before I commit to it."

The skill auto-triggers on phrases like *board review*, *dissent board*, *expert deliberation*, *tear this proposal apart*, and *get adversarial review*.

For a Fast Pass variant on lower-stakes reviews:

> "Run a fast pass dissent board on this."

### Language

The board's output is produced in **the user's language**. Write your proposal and invocation in Hebrew, Spanish, French, Japanese, or any other language — and the resolution prose, section headers, Action line, concerns, and dissent paragraphs come back in that language.

Protocol constants stay in English regardless of user language — verdict values (`APPROVED`, `REJECTED`, `ESCALATED`), director identifiers (`CA`, `CPO`, `CSO`, `COO`, `CXO`), severity levels (`BLOCKING`, `HIGH`, `MEDIUM`, `LOW`), `file:line` citations, and quoted source code. This keeps the output parseable by downstream tooling across languages.

A board that returns English to a non-English-speaking user has failed its user — even if the analysis is correct.

---

## Verify Installation

Start a Claude Code session and invoke the board on a real proposal:

```
Apply dissent-board to this plan: [paste plan]
```

The response should:
- Identify five director assessments, each with `file:line` evidence
- Show Phase 2 cross-examination with at least one director changing or defending a position (Full mode)
- Produce a structured resolution with **Action**, vote, conditions, dissent, and Auditor findings

### If the skill is not loaded

If you get a generic "looks good" response with no director structure, the skill is not loaded. Recovery:

1. Run `/plugins` in Claude Code.
2. Confirm `dissent-board @ dissent-board` is in the **Installed** tab and toggled on.
3. If it is not listed, repeat the install (Option A above).
4. If it is listed but disabled, enable it and restart Claude Code.
5. If it is listed and enabled but the skill still doesn't trigger, force a clean reinstall (see **Updating → Fallback** below).

### If the board returns 5-0 APPROVE every time

That's convergence failure — the skill is loaded but underperforming. Most likely the proposal is too small for the protocol; try Fast Pass on a substantive proposal. If it still produces unanimous APPROVE on a real decision, the Skeptic framing in the relevant `directors/<role>.md` profile needs sharpening — open an issue.

---

## Success Metrics

This is how you'll know the skill is doing its job, after a few sessions:

| Metric | What success looks like | What failure looks like |
|---|---|---|
| **Verdict distribution** | A mix of APPROVED, APPROVED WITH CONDITIONS, REJECTED, ESCALATED across sessions | 100% APPROVED — convergence failure |
| **Phase 2 verdict changes** | At least one director changes a position in most non-trivial sessions | Zero changes — Phase 2 is theater |
| **Auditor flags** | Calibration, evidence, veto-validity, or hard-rule issues surface in most sessions | Zero flags — Auditor not engaged |
| **Skeptic risks** | The Skeptic finds risks you did not already see | The Skeptic surfaces generic concerns you already wrote down |
| **Outcome on your work** | At least one shipped change you avoided because of the board | The board never changed a decision |

If after 5–10 real sessions you cannot point to any of these positive signals, the skill is not earning its cost. File an issue with anonymized session output and we'll diagnose.

---

## Updating

When a new release is published, update via Claude Code's built-in plugin manager:

1. In Claude Code, run `/plugins`
2. Switch to the **Installed** tab
3. Select **`dissent-board @ dissent-board`** (press Enter to open details)
4. Choose **"Update now"**
5. Close Claude Code completely and reopen

### Fallback — force a clean reinstall

**Windows (PowerShell):**

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\plugins\cache\dissent-board"
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\plugins\marketplaces\eliranpv11-dissent-board-skill*"
```

**macOS / Linux:**

```bash
rm -rf ~/.claude/plugins/cache/dissent-board
rm -rf ~/.claude/plugins/marketplaces/eliranpv11-dissent-board-skill*
```

Then reinstall via Option A.

---

## Compatibility

- Claude Code (CLI) — full protocol with parallel sub-agent dispatch
- Claude.ai (Web & Desktop) — sequential isolation fallback
- Cursor IDE — protocol rule, single-context execution
- Codex CLI — bundled skill with `agents/openai.yaml`
- Any agent supporting the Agent Skills open standard

On platforms without sub-agent isolation, the protocol is executed sequentially with hard role-switching between directors. Convergence resistance is lower in this mode — the parallel-isolated mode in Claude Code is the strongest configuration.

---

## Contributing

If you want to contribute fixes, sharpen director profiles, or propose protocol changes — see [`CONTRIBUTING.md`](CONTRIBUTING.md) for the drift checklist that keeps the protocol consistent across files.

---

## File Structure

```
dissent-board-skill/
├── README.md                              ← This file (English)
├── README.he.md                           ← Hebrew README
├── CLAUDE.md                              ← Drop-in for any CLAUDE.md
├── CURSOR.md                              ← Cursor IDE setup guide
├── CODEX.md                               ← Codex CLI setup guide
├── EXAMPLES.md                            ← Worked board sessions
├── CONTRIBUTING.md                        ← Drift checklist for contributors
├── CHANGELOG.md                           ← Release history
├── SECURITY.md                            ← Threat model + persistence rationale
├── LICENSE                                ← MIT
├── .claude-plugin/
│   ├── marketplace.json                   ← Marketplace listing
│   └── plugin.json                        ← Plugin manifest
├── skills/
│   └── dissent-board/
│       ├── SKILL.md                       ← The protocol (canonical)
│       ├── directors/                     ← Five director profiles
│       │   ├── chief-architect.md
│       │   ├── chief-product-officer.md
│       │   ├── chief-security-officer.md
│       │   ├── chief-operations-officer.md
│       │   └── chief-experience-officer.md
│       └── agents/
│           └── openai.yaml                ← Codex metadata
└── .cursor/
    └── rules/
        └── dissent-board.mdc              ← Cursor IDE rule
```

---

## Tradeoff

This protocol biases toward **surfacing flaws over reaching consensus**, and toward **depth over speed**. For trivial decisions or quick prototypes — do not invoke. For decisions you will live with for a year — apply everything.

If every session ends in unanimous APPROVE with no dissent and no Auditor flags, the board is in convergence failure. Reducing model temperature is not the answer — sharpen the Skeptic framing.

---

## License

MIT — see [LICENSE](LICENSE)
