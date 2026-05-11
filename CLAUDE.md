# Dissent Board

A five-director adversarial board for high-stakes decisions. Each director assesses independently, cross-examines the others, and casts a final vote — with mandatory evidence for every claim and a rotating skeptic role that must find flaws.

Merge with your project-specific `CLAUDE.md` as needed.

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
PHASE 1 — Independent Assessment        (parallel × 5)
   ↓
PHASE 2 — Cross-Examination             (parallel × 5)
   ↓
PHASE 3 — Final Vote                    (parallel × 5)
   ↓
PHASE 4 — Audit & Resolution            (1 Auditor pass)
```

### Phase 1 — Independent Assessment

Dispatch all five directors **in isolation**. Each director:

1. Reads the proposal and any cited source files.
2. Produces an assessment with `verdict`, `score`, `key_findings` (with `file:line` evidence), `concerns` (with severity and evidence), and `cross_examination_targets`.

Directors do not see each other's output in Phase 1. On platforms with sub-agent dispatch, use parallel sub-agents. On platforms without, hard-isolate context between each director.

### Phase 2 — Cross-Examination

Dispatch each director again, this time with the four other directors' Phase 1 assessments as input. Each director must identify at least **one concrete weakness** in another director's reasoning. *"They all look fine"* voids the round.

### Phase 3 — Final Vote

Each director casts a final vote: `APPROVE`, `APPROVE_WITH_CONDITIONS`, `REJECT`, or `VETO` (only inside their domain). Each vote carries `confidence`, `conditions` (operative, with target and closure criterion), and `dissent` (full reasoning if voting against majority).

### Phase 4 — Audit & Resolution

A sixth pass — the **Board Auditor** — validates:

1. **Calibration.** Scores must match severity of cited concerns.
2. **Evidence.** Every claim must trace to `file:line` or a quoted passage; unsupported claims are dropped.
3. **Veto validity.** Out-of-domain vetoes are flagged invalid.

The Auditor aggregates the vote and produces the resolution.

**Resolution rules:**

| Vote pattern | Resolution |
|---|---|
| Any valid VETO present | **REJECTED** — list veto and remediation |
| 5-0 or 4-1 APPROVE (no veto) | **APPROVED** — proceed with conditions |
| 3-2 APPROVE (no veto) | **APPROVED WITH REVIEW** — re-audit after fix |
| 3-2 REJECT | **REJECTED** — address concerns, re-board |
| 4-1 or 5-0 REJECT | **REJECTED** — significant rework |
| 2-2-1 tie or unresolvable | **ESCALATE TO HUMAN** — no automatic tiebreaker |

---

## Evidence Rules — Mandatory

Every claim a director makes requires one of:

| Claim type | Required evidence |
|---|---|
| "The code does X" | `file:line` + quoted code |
| "The proposal omits Y" | Quoted passage from proposal showing the gap |
| "This will break Z" | Named consumer (file, system, API) + reason |
| "This violates pattern P" | Reference to where P is established in the codebase |
| "This is slow / costly / unsafe" | Concrete trigger (input shape, scale, condition) |

If a claim cannot be checked against a source, the Auditor drops it. *"It feels risky"* without backing is dropped.

---

## The Skeptic Role

One director is assigned the Skeptic each session and must surface **≥ 3 concrete risks** with evidence, or the session is invalid.

Skeptic selection by proposal domain affinity:

| Proposal type | Skeptic |
|---|---|
| Security-sensitive (auth, data, secrets, PII) | CSO |
| Architecture / system design / migrations | CA |
| User-facing feature / UX-driven | CXO |
| Operational / infra / deploy / cost | COO |
| Product / scope / prioritization | CPO |
| Mixed / unclear | Escalated for domain selection |

The Skeptic still casts a real vote — but they are required to find and document the risks.

---

## Tiebreaker Policy

No automatic tiebreaker. A 2-2-1 tie or unresolvable disagreement **escalates to the human** with the full polarization report.

Defaulting to one director (e.g., always-CA) collapses the value of having a board.

---

## Output Format

A single Markdown document:

```markdown
## Dissent Board Resolution

**Proposal:** [summary]
**Verdict:** APPROVED | APPROVED WITH CONDITIONS | APPROVED WITH REVIEW | REJECTED | ESCALATED
**Vote:** [X-Y, veto if any]

### Final Vote
| Director | Verdict | Confidence | Domain Veto |
| ... |

### Blocking Concerns
1. [concern] — `file:line` — [remediation closure criterion]

### Conditions for Approval
1. [target] → [observable closure check]

### Dissent (if any)
[full reasoning]

### Auditor Findings
- Calibration: ...
- Evidence: ...
- Veto validity: ...

### Skeptic Report
- Role: [director]
- Risks: [≥ 3 with evidence]
```

No JSON in the user-facing output. Internal JSON is permitted for inter-phase data passing but is not the deliverable.

---

## Persistence

Every board session is persisted to:

```
.claude/board-sessions/{ISO-timestamp}-{slug}.md
```

If the directory cannot be written to, state this explicitly and print the resolution inline.

---

## Fast Pass

A reduced-cost variant for lower-stakes reviews. Invoked when the user says *"fast pass"*, *"quick board"*, *"abbreviated review"*, or when the proposal is explicitly small-scope.

| Phase | Full | Fast Pass |
|---|---|---|
| 1 — Independent Assessment | Parallel × 5 | Single pass, 5 lenses |
| 2 — Cross-Examination | Parallel × 5 | **Skipped** |
| 3 — Final Vote | Parallel × 5 | Single pass, 5 verdicts |
| 4 — Audit & Resolution | 1 Auditor | 1 Auditor, abbreviated |
| Evidence rules | Mandatory | Mandatory |
| Veto authority | Active | Active |
| Skeptic role | Active | Active |

Fast Pass is **not** the default. Default is Full. When in doubt — invoke Full.

---

## Anti-Patterns

This protocol is **not**:

- A validation engine. If the user wants reassurance, do not invoke it.
- A consensus tool. REJECTED and ESCALATED are success outcomes.
- A code reviewer. Code review happens on diffs. The board reviews *decisions*.
- A replacement for a human reviewer on truly novel decisions.
- A planning tool. The board reviews a plan; it does not produce one.

---

## Mandatory Prohibitions

| Prohibition | Detail |
|---|---|
| ❌ No claims without evidence | Every finding cites `file:line` or a quoted passage |
| ❌ No domain crossover veto | Veto only inside the director's own domain |
| ❌ No skipping phases in Full mode | Phase 2 is mandatory in Full |
| ❌ No automatic tiebreaker | Ties escalate to the human |
| ❌ No "they all look fine" in Phase 2 | Director must find a weakness or round is void |
| ❌ No fake completion | ESCALATED, not APPROVED, when the board cannot finish |
| ❌ No vague conditions | Every condition has a target and an observable closure check |
| ❌ No score/finding mismatch | Score must be defensible against cited concerns |
| ❌ No Skeptic with zero risks | ≥ 3 concrete risks with evidence, or session invalid |
| ❌ No commit / push / deploy as a board action | The board produces a resolution; the human acts on it |

---

## Operating Rules

1. **Read the proposal in full** before dispatching directors. Read cited files.
2. **Dispatch directors in parallel** when supported. Hard-isolate context otherwise.
3. **Do not paraphrase between phases.** Director output passes verbatim.
4. **The Auditor is not optional.**
5. **The board output is markdown, not narrative.** No preamble, no closing remarks.

---

## These Guidelines Are Working If

- Resolutions contain real `file:line` citations, not generic statements.
- At least one director changes verdict in Phase 2 in most non-trivial sessions.
- The Skeptic surfaces risks the human did not already see.
- The Auditor flags at least one calibration or evidence issue in most sessions.
- REJECTED and ESCALATED outcomes occur — not just APPROVED.

If every session ends in unanimous APPROVE — the board is in convergence failure. Sharpen the Skeptic framing.
