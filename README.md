# Dissent Board

> *A five-director adversarial board that tears your proposal apart before you ship it.
> Forces real dissent, evidence-backed opinions, and a mandatory skeptic role —
> built so the board surfaces flaws, not so it manufactures consensus.*

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.1.0-green.svg)](skills/dissent-board/SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Plugin-blueviolet.svg)](https://docs.anthropic.com/en/docs/claude-code)

---

## The Problem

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

Each director assesses independently, then re-runs with the other four assessments as input and is required to find at least one concrete weakness in another's reasoning. A separate Auditor then validates calibration, evidence, and veto validity — and produces the resolution.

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

Each director's full lens, evidence requirements, red flags, and skeptic framing are in [`skills/dissent-board/directors/`](skills/dissent-board/directors/).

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
| **Evidence** | Every claim must trace to `file:line` or a quoted passage. Unsupported claims are dropped. |
| **Veto validity** | Vetoes outside the director's domain are flagged invalid. |

The Auditor then aggregates the vote and produces the final resolution.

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

---

## Installation

### Option A — Claude Code Plugin (recommended)

In a Claude Code session, run:

```
/plugin marketplace add eliranpv11/dissent-board-skill
/plugin install dissent-board@dissent-board
```

The skill is installed globally across all your Claude Code sessions immediately.

---

### Option B — Claude.ai (Web & Desktop)

1. Go to **claude.ai → Customize → Skills**
2. Click **+** → **Create skill**
3. Paste the contents of [`skills/dissent-board/SKILL.md`](skills/dissent-board/SKILL.md) into the skill editor
4. Name it `dissent-board` and save
5. Toggle it on ✅

For full board operation on Claude.ai, also paste each of the five director profiles from [`skills/dissent-board/directors/`](skills/dissent-board/directors/) as additional skill files, or include them inline.

---

### Option C — Personal install (all your projects)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/eliranpv11/dissent-board-skill.git \
  ~/.claude/skills/dissent-board
```

---

### Option D — Project install (shared with team)

```bash
mkdir -p .claude/skills
git clone https://github.com/eliranpv11/dissent-board-skill.git \
  .claude/skills/dissent-board
git add .claude/skills/
git commit -m "chore: add Dissent Board skill"
```

---

### Option E — One-liner (no git required)

Download just the core skill file:

```bash
mkdir -p ~/.claude/skills/dissent-board && \
  curl -o ~/.claude/skills/dissent-board/SKILL.md \
  https://raw.githubusercontent.com/eliranpv11/dissent-board-skill/main/skills/dissent-board/SKILL.md
```

The one-liner installs only `SKILL.md`. The five director profiles will not be available — use Option A, C, or D for full board operation.

---

### Option F — CLAUDE.md paste (zero-install, works everywhere)

The [`CLAUDE.md`](CLAUDE.md) file contains the complete methodology without YAML frontmatter — ready to paste directly into any project.

1. Copy the contents of [`CLAUDE.md`](CLAUDE.md)
2. Paste into your project's `CLAUDE.md` file (merge with existing content if needed)

The CLAUDE.md path bundles the protocol but not the per-director deep profiles. Suitable for environments without skill loading.

---

### Option G — Cursor IDE

A committed Cursor project rule (`.cursor/rules/dissent-board.mdc`) applies the protocol when you open a project that includes the rule.

To use the rule in a different project, copy `.cursor/rules/dissent-board.mdc` from this repo into that project's `.cursor/rules/` directory.

---

### Option H — Codex CLI

A Codex-compatible skill is bundled at [`skills/dissent-board`](skills/dissent-board), including [`agents/openai.yaml`](skills/dissent-board/agents/openai.yaml) for Codex UI metadata and invocation policy.

```bash
mkdir -p ~/.codex/skills
cp -R skills/dissent-board ~/.codex/skills/
```

Restart Codex, then invoke explicitly with `$dissent-board` or let Codex load it implicitly when the task fits.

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

---

## Verify Installation

Start a Claude Code session and invoke the board on a real proposal:

```
Apply dissent-board to this plan: [paste plan]
```

The response should:
- Identify five director assessments, each with evidence
- Show Phase 2 cross-examination with at least one director changing or defending a position
- Produce a structured resolution with vote, conditions, dissent, and Auditor findings

If it just outputs a generic "looks good" — the skill is not loaded.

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

- ✅ Claude Code (CLI) — full protocol with parallel sub-agent dispatch
- ✅ Claude.ai (Web & Desktop) — sequential isolation fallback
- ✅ Cursor IDE — protocol rule, single-context execution
- ✅ Codex CLI — bundled skill with `agents/openai.yaml`
- ✅ Any agent supporting the Agent Skills open standard

On platforms without sub-agent isolation, the protocol is executed sequentially with hard role-switching between directors. Convergence resistance is lower in this mode — the parallel-isolated mode in Claude Code is the strongest configuration.

---

## File Structure

```
dissent-board-skill/
├── README.md                              ← This file
├── CLAUDE.md                              ← Drop-in for any CLAUDE.md
├── EXAMPLES.md                            ← Worked board sessions
├── LICENSE                                ← MIT
├── .claude-plugin/
│   ├── marketplace.json                   ← Marketplace listing
│   └── plugin.json                        ← Plugin manifest
├── skills/
│   └── dissent-board/
│       ├── SKILL.md                       ← The protocol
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

If every session ends in unanimous APPROVE with no dissent and no Auditor flags, the board is in convergence failure. Reduce model temperature is not the answer — sharpen the Skeptic framing.

---

## License

MIT — see [LICENSE](LICENSE)
