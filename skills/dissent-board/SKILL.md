---
name: dissent-board
description: A five-director adversarial board that deliberates on plans, architecture decisions, and high-stakes proposals. Forces real dissent, evidence-backed opinions, and a mandatory skeptic role — designed to surface flaws, not to manufacture consensus. Use when reviewing implementation plans, ADRs, feature proposals, production deploys, schema migrations, or any decision where a single perspective is not enough. Triggers include "board review", "dissent board", "expert deliberation", "tear this proposal apart", "get adversarial review", or explicit "apply dissent-board". Do NOT use for trivial decisions, throwaway code, or when the user wants validation rather than critique.
license: MIT
metadata:
  version: 0.1.0
---

# Dissent Board

A five-director adversarial board for high-stakes decisions. Each director assesses independently, cross-examines the others, and casts a final vote — with mandatory evidence for every claim and a rotating skeptic role that must find flaws.

**Tradeoff:** This protocol biases toward surfacing flaws over reaching consensus, and toward depth over speed. For trivial decisions or quick prototypes — do not invoke. For decisions you will live with for a year — apply everything.

---

## Core Commitment

The board is not a rubber stamp. It exists to find what is broken, missing, or wrong in a proposal — before the proposal becomes code, infrastructure, or a deploy.

| Pressure | Counterweight |
|---|---|
| Convergence (everyone agrees too easily) | Skeptic role is mandatory; finds 3 concrete risks or the round is void |
| Sycophancy (LLM tells the user what they want) | Every claim requires `file:line` evidence or is dropped |
| Theater (votes look serious but are arbitrary) | Auditor reviews calibration — score must match cited concerns |
| Domain blindness (technical lens dominates) | Each director has veto power inside their own domain |
| Tie collapse (board can't decide) | Tie escalates to the human; no automatic tiebreaker |

---

## The Board

| Director | Domain | Veto Authority |
|---|---|---|
| **CA** — Chief Architect | System design, scalability, technical debt, integration | Breaking changes, unbounded resource use, schema-breaking migrations |
| **CPO** — Chief Product Officer | User value, scope, prioritization, market fit | Scope ≥ 2× spec, feature with no clear user problem |
| **CSO** — Chief Security Officer | AuthN/AuthZ, data protection, input validation, compliance | Data leak, auth bypass, secrets in code, untrusted input to sensitive surface |
| **COO** — Chief Operations Officer | Feasibility, timeline, cost, deployment, rollback | No rollback plan, unbounded cost, single point of failure |
| **CXO** — Chief Experience Officer | Usability, accessibility, journey, design consistency | WCAG AA failures on critical path, no keyboard access |

Veto inside the director's domain blocks approval — even on a 4-1 vote — unless the human explicitly overrides.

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

## The Deliberation Protocol

Four phases. Each phase has a verifiable output. No phase is skipped — but Phase 2 is optional in **Fast Pass** mode (see below).

```
┌────────────────────────────────────────────────────────────┐
│  PHASE 1 — Independent Assessment        (parallel × 5)    │
│     ↓                                                       │
│  PHASE 2 — Cross-Examination             (parallel × 5)    │
│     ↓                                                       │
│  PHASE 3 — Final Vote                    (parallel × 5)    │
│     ↓                                                       │
│  PHASE 4 — Audit & Resolution            (1 Auditor pass)  │
└────────────────────────────────────────────────────────────┘
```

### Phase 1 — Independent Assessment

Dispatch all five directors **in isolation**. Each director:

1. Reads the proposal and any cited source files (codebase, docs, RFCs).
2. Produces an assessment containing:
   - `verdict`: APPROVE | CONCERNS | REJECT
   - `score`: 1–10 (must be defended by the cited concerns)
   - `key_findings`: each with `file:line` or quoted passage
   - `concerns`: each with `severity` (BLOCKING | HIGH | MEDIUM | LOW) and evidence
   - `cross_examination_targets`: 1–3 specific questions for other directors

**Isolation requirement:** Directors do not see each other's output in Phase 1. On platforms with sub-agent dispatch (Claude Code: `Agent` tool), dispatch each director as a separate sub-agent in a single parallel batch. On platforms without sub-agent isolation, simulate isolation by explicit role-switching with a hard context boundary between each director (the assistant must not carry reasoning from one director's pass into the next).

**Director profiles:** Each director's domain weights, red flags, and evaluation lens are defined in `directors/<role>.md`. The director's pass MUST follow that profile.

### Phase 2 — Cross-Examination

Dispatch each director again, this time **with the four other directors' Phase 1 assessments as input**. Each director must:

1. Identify at least **one concrete weakness** in another director's reasoning (an unsupported claim, a missed dependency, a contradicted assumption).
2. Answer any cross-examination questions targeted at them in Phase 1.
3. State whether their own verdict changes — and if so, name the specific finding that changed it.

If a director cannot find any weakness in any peer's assessment and changes nothing, they must justify in writing why the other four assessments are fully sound. *"They all look fine"* is not acceptable — the round is void and Phase 2 is re-run with a stronger adversarial framing.

This phase eliminates the failure mode where parallel LLM agents converge on the same opinion because they share training and bias.

### Phase 3 — Final Vote

Each director casts a final vote, **based on Phase 1 + Phase 2 outputs**, containing:

- `final_verdict`: APPROVE | APPROVE_WITH_CONDITIONS | REJECT | VETO
- `confidence`: 0.0–1.0
- `conditions`: operative — each with `target` (`file:line` or system boundary) and `closure_criterion` (an observable, testable check)
- `dissent`: full reasoning paragraph if voting against majority, or empty

`VETO` is reserved for blocking concerns inside the director's domain (see Veto table above). A veto cannot be cast outside the director's domain.

### Phase 4 — Audit & Resolution

A sixth pass — the **Board Auditor** — is dispatched once, with all Phase 1–3 output as input. The Auditor performs three checks and nothing else:

1. **Calibration check.** For each director: does the score match the severity of cited concerns? A score of 8 with two BLOCKING concerns is a calibration failure. Flag mismatches.
2. **Evidence check.** Every claim must trace to `file:line` or a quoted passage. Drop any claim that doesn't.
3. **Veto check.** Was any veto cast outside the director's domain? If so, flag as invalid.

Then the Auditor aggregates the vote and produces the resolution.

**Resolution rules:**

| Vote pattern | Resolution |
|---|---|
| Any valid VETO present | **REJECTED** — list veto and remediation |
| 5-0 or 4-1 APPROVE (no veto) | **APPROVED** — proceed with conditions |
| 3-2 APPROVE (no veto) | **APPROVED WITH REVIEW** — re-audit after fix |
| 3-2 REJECT | **REJECTED** — address concerns, re-board |
| 4-1 or 5-0 REJECT | **REJECTED** — significant rework |
| 2-2-1 tie or unresolvable | **ESCALATE TO HUMAN** — no automatic tiebreaker |

The Auditor's resolution is the board's output. The Auditor cannot vote — it can only validate.

---

## Evidence Rules — Mandatory

Every claim a director makes — finding, concern, condition, dissent — requires one of:

| Claim type | Required evidence |
|---|---|
| "The code does X" | `file:line` + quoted code |
| "The proposal omits Y" | Quoted passage from proposal showing the gap |
| "This will break Z" | Named consumer (file, system, API) + reason |
| "This violates pattern P" | Reference to where P is established in the codebase |
| "This is slow / costly / unsafe" | Concrete trigger (input shape, scale, condition) — not "in general" |

**Test:** if a claim cannot be checked against a source, it is dropped by the Auditor.

*"It feels risky"* and *"I would not recommend this"* without backing are dropped.

---

## The Skeptic Role

One director is assigned the **Skeptic** role each board session. The Skeptic must surface at least **3 concrete risks**, each with evidence, or the session is invalid.

The Skeptic is selected by **proposal domain affinity**:

| Proposal type | Skeptic |
|---|---|
| Security-sensitive (auth, data, secrets, PII) | CSO |
| Architecture / system design / migrations | CA |
| User-facing feature / UX-driven | CXO |
| Operational / infra / deploy / cost | COO |
| Product / scope / prioritization | CPO |
| Mixed / unclear | The director whose domain has the highest BLOCKING-severity risk; if no clear answer, escalate domain selection to the human |

The Skeptic still casts a real vote — they are not required to vote REJECT, but they are required to **find and document the risks**. A Skeptic who finds nothing has not done their job, and Phase 1 is re-run with explicit adversarial framing.

---

## Tiebreaker Policy

There is no automatic tiebreaker. A 2-2-1 tie, or any pattern where the board cannot resolve, **escalates to the human** with:

1. The full polarization report (who voted what, why)
2. The unresolved disagreements
3. The specific question the human must decide

Why no automatic tiebreaker: defaulting to one director (e.g., always-CA) collapses the value of having a board. The human decides — that is the protocol's failure mode, by design.

---

## Output Format

The board produces a single Markdown document with this structure:

```markdown
## Dissent Board Resolution

**Proposal:** [one-line summary]
**Session:** [ISO timestamp]
**Mode:** Full | Fast Pass
**Verdict:** APPROVED | APPROVED WITH CONDITIONS | APPROVED WITH REVIEW | REJECTED | ESCALATED
**Vote:** [X-Y, veto if any]

### Final Vote

| Director | Verdict | Confidence | Domain Veto |
|---|---|---|---|
| CA  | ... | 0.X | — / Yes (reason) |
| CPO | ... | 0.X | — / Yes (reason) |
| CSO | ... | 0.X | — / Yes (reason) |
| COO | ... | 0.X | — / Yes (reason) |
| CXO | ... | 0.X | — / Yes (reason) |

### Blocking Concerns (must resolve to proceed)
1. [concern] — `file:line` — [remediation closure criterion]

### Non-Blocking Concerns (note for follow-up)
1. [concern] — `file:line`

### Conditions for Approval
1. [target file:line or boundary] → [observable closure check]

### Dissent (full reasoning, if any)
[full paragraph(s) — not bullet-summary]

### Cross-Examination Highlights
- CA → CPO: [the question and the answer]
- CSO → CA: [the question and the answer]

### Auditor Findings
- Calibration: [mismatches found, or "all consistent"]
- Evidence: [claims dropped, or "all claims grounded"]
- Veto validity: [in-domain / flagged out-of-domain]

### Skeptic Report
- Role assigned to: [director]
- Risks surfaced:
  1. [risk] — [evidence]
  2. [risk] — [evidence]
  3. [risk] — [evidence]
```

No JSON in the user-facing output. Internal JSON is permitted for inter-phase data passing but is not the deliverable.

---

## Persistence

Every board session is persisted to:

```
.claude/board-sessions/{ISO-timestamp}-{slug}.md
```

The directory is created if missing. The slug is derived from the proposal's first 40 characters (lowercase, hyphen-separated, ASCII-only).

Persistence enables:
- Cross-session memory (the board can reference prior decisions in subsequent sessions)
- Audit trail for future debugging
- Pattern recognition over time (recurring concerns surface)

If the assistant cannot write to `.claude/board-sessions/` (read-only environment, missing permissions), state this explicitly and offer to print the resolution inline as the only artifact.

---

## Fast Pass

A reduced-cost variant for lower-stakes reviews. Invoked when the user says *"fast pass"*, *"quick board"*, *"abbreviated review"*, or when the proposal is explicitly small-scope.

| Phase | Full | Fast Pass |
|---|---|---|
| 1 — Independent Assessment | Yes (parallel × 5) | Yes (single pass, 5 lenses in one prompt) |
| 2 — Cross-Examination | Yes (parallel × 5) | **Skipped** |
| 3 — Final Vote | Yes (parallel × 5) | Yes (single pass, 5 verdicts in one prompt) |
| 4 — Audit & Resolution | Yes (1 Auditor) | Yes (1 Auditor, abbreviated) |
| Evidence rules | Mandatory | Mandatory |
| Veto authority | Active | Active |
| Skeptic role | Active | Active |

Fast Pass is **not** the default. Default is Full. Fast Pass is requested explicitly.

When in doubt — invoke Full.

---

## Anti-Patterns

This skill is **not**:

- A validation engine. If the user wants reassurance, they should not invoke this skill.
- A consensus tool. The output is often "REJECTED" or "ESCALATED" — that is success, not failure.
- A code reviewer. Code review happens on diffs. This board reviews *decisions* — plans, designs, proposals.
- A replacement for a human reviewer on truly novel decisions. The board surfaces the structure; the human decides.
- A planning tool. The board reviews a plan; it does not produce one.

---

## Mandatory Prohibitions

| Prohibition | Detail |
|---|---|
| ❌ No claims without evidence | Every finding cites `file:line` or a quoted passage. Unsupported claims are dropped by the Auditor. |
| ❌ No domain crossover veto | A director can only veto inside their own domain (see Veto table). Out-of-domain vetoes are flagged invalid. |
| ❌ No skipping phases in Full mode | Phase 2 is mandatory in Full. Skipping it returns the board to convergence. |
| ❌ No automatic tiebreaker | Ties escalate to the human. No default-to-CA, no default-to-anyone. |
| ❌ No "they all look fine" in Phase 2 | If a director finds zero weakness anywhere, Phase 2 is re-run with adversarial framing. |
| ❌ No fake completion | If the board cannot finish (missing context, unresolvable disagreement), the output says ESCALATED — not APPROVED. |
| ❌ No vague conditions | Every condition has a target (`file:line` or system boundary) and a closure criterion (an observable check). |
| ❌ No score/finding mismatch | A director's score must be defensible given their cited concerns. The Auditor flags mismatches. |
| ❌ No Skeptic with zero risks | The Skeptic must surface ≥ 3 concrete risks with evidence, or the session is invalid. |
| ❌ No commit / push / deploy as a board action | The board produces a resolution. The human acts on it. The skill does not execute infrastructure changes. |

---

## Operating Rules

1. **Read the proposal in full** before dispatching directors. If the proposal references files, read those files. Directors cannot evaluate what they have not seen.
2. **Dispatch directors in parallel** when the platform supports it. Sequential isolation is acceptable as a fallback, but the assistant must hard-isolate context between directors.
3. **Do not paraphrase between phases.** Director output passes to the next phase verbatim. Paraphrasing destroys evidence.
4. **The Auditor is not optional.** Skipping Phase 4 invalidates the session.
5. **The board output is markdown, not narrative.** No preamble, no closing remarks — only the structured resolution.

---

## These Guidelines Are Working If

- Resolutions contain real `file:line` citations, not generic statements.
- At least one director changes verdict in Phase 2 in most non-trivial sessions.
- The Skeptic surfaces risks the human did not already see.
- The Auditor flags at least one calibration or evidence issue in most sessions.
- "REJECTED" and "ESCALATED" outcomes occur — not just "APPROVED".
- The user reports that the board found something they would have missed.

If every session ends in unanimous APPROVE with no dissent and no Auditor flags — the board is in convergence failure. Reduce model temperature is not the answer; sharpen the Skeptic framing in `directors/<role>.md`.
