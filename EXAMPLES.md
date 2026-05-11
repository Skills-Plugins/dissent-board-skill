# Examples

Worked examples showing how Dissent Board produces different outcomes than a typical "five experts review this" prompt. For each example: the proposal, what an unconstrained LLM advisor would say, and what the board produces.

The examples are deliberately compact — real sessions are longer. The structural difference is what matters.

Each resolution begins with an **Action** line (TL;DR — what the proposer should do next), followed by the structured findings. The Auditor performs four checks per session: **Calibration**, **Evidence**, **Veto validity**, and **Hard-rule check** (enforces per-director hard rules declared in `directors/<role>.md`).

---

## Example 1 — Phase 2 Prevents Convergence

### Proposal

> Add a `GET /api/exports/transactions.csv` endpoint that returns all transactions for the authenticated user as a CSV download. Stream the response so memory stays flat.

### Without Dissent Board

A typical unconstrained LLM advisor returns:

> Looks reasonable. Streaming keeps memory bounded. Authentication is handled by your existing middleware. Add rate limiting and you're good to ship.

All five "experts" approve. No one looks deeper because the proposal sounds defensible on its face.

### With Dissent Board

**Phase 1** — Independent assessments. All five directors initially approve with minor conditions:

| Director | Verdict | Score | Top concern |
|---|---|---|---|
| CA | APPROVE | 8 | Stream chunking strategy not specified |
| CPO | APPROVE | 7 | Scope-discipline OK; matches spec |
| CSO | APPROVE | 7 | "Authentication is handled" |
| COO | APPROVE | 7 | Add rate limit; otherwise fine |
| CXO | APPROVE | 8 | Download UX is standard browser behavior |

Looks like 5-0 APPROVE.

**Phase 2** — Each director must find a weakness in another's reasoning. CSO is forced to engage with CA's pass:

> CA states "authentication is handled by middleware" but does not name *which* middleware, and does not check whether the middleware enforces row-level authorization. A user authenticated for their own account can still trigger a CSV export. If the query in this endpoint joins on `user_id` only at the application layer — and not in the SQL `WHERE` clause — a parameter-tampering attack can leak another user's transactions.

CSO re-checks the proposal text — the SQL filter is implied, never shown. **This becomes a BLOCKING concern with veto.**

**Phase 4** — Auditor validates:
- ✅ CSO's veto is in-domain (data leak risk)
- ✅ Evidence cited: "the SQL filter is implied, never shown in the proposal"
- ✅ Calibration: CSO's earlier score 7 was inconsistent with a BLOCKING finding — flagged as calibration failure; CSO required to re-score
- Updated score: 4

### Resolution

```
Verdict: REJECTED (CSO veto)
Vote: 4-1 APPROVE, overridden by CSO domain veto

Action
Resolve the row-level authorization blocking concern before re-boarding.
The proposal must demonstrate the SQL WHERE clause and a test against
parameter tampering.

Blocking Concerns
1. Row-level authorization not demonstrated in the SQL path.
   Remediation: proposal must show the WHERE clause and a test that asserts
   another user's data cannot be retrieved via parameter tampering.

Auditor Findings
- Calibration: CSO's initial score 7 with no concerns was inconsistent with
  the Phase 2 finding. Re-scoring required (corrected: 4).
- Evidence: All claims grounded.
- Veto validity: In-domain (data protection — matches CSO veto authority
  in chief-security-officer.md).
- Hard-rule check: All director hard rules honored. CPO booleans
  (user_role_named, validation_path_defined) both true. CSO compliance
  gaps empty. COO cost bounded. CXO accessibility audit clean.
```

### Why the Board Caught This and the Naive Advisor Did Not

In the naive advisor mode, all five experts read the same framing ("authentication is handled") and accept it. They share bias.

In the board mode, Phase 2 *forces* each director to find a weakness in another's reasoning. The CSO cannot say "they all look fine" — they must engage adversarially. That engagement is where the buried assumption surfaces.

---

## Example 2 — The Skeptic Surfaces a Real Risk

### Proposal

> Migrate user table primary keys from auto-increment integers to UUID v7. Reasoning: UUIDs are sortable by creation time, avoid the security risk of enumerable IDs, and prepare us for sharding.

### Without Dissent Board

> Sound migration. UUID v7 is sortable. Run a script to rewrite IDs in a transaction. Ship it.

### With Dissent Board

The proposal is an **architecture decision** — the Skeptic role is assigned to **CA**.

CA's Skeptic pass must surface ≥ 3 concrete risks.

**Risk 1 — The scaling cliff (storage and index size):**
> UUID v7 is 128-bit, vs 32-bit for the existing int PK. Every secondary index that includes the PK doubles in size. On the `transactions` table at ~50M rows, the foreign-key index alone grows from ~200 MB to ~800 MB. Evidence: existing schema in `db/schema.sql:78`, table is referenced from 7 child tables.

**Risk 2 — The hidden coupling (client cache and URL assumptions):**
> The frontend caches user records by numeric ID in `src/store/users.ts:33`. The mobile app's offline queue serializes IDs as numbers in `mobile/queue.swift:120`. Changing the PK type changes the JSON shape of every API response that returns a user — this is a breaking change for every API consumer, not just the database.

**Risk 3 — The migration burden (rollback):**
> UUID migration of a primary key is effectively irreversible — once foreign keys are rewritten, reverting to integers requires re-mapping every relation. The proposal does not name a rollback path. If this proves wrong in 6 months, the cost of undoing it is greater than the original migration.

**Other directors:**
- CPO: APPROVE — user value is preserved
- CSO: APPROVE — enumerable-ID concern is real and this closes it
- COO: CONCERNS — timeline of "a script in a transaction" is unrealistic for 50M rows; needs an online migration plan
- CXO: APPROVE — no user-facing change

### Resolution

```
Verdict: APPROVED WITH CONDITIONS
Vote: 4-1 APPROVE (CA: CONCERNS)

Action
Proceed only after the four conditions below are closed. Storage impact
and rollback path must be documented before the migration is scheduled.

Conditions for Approval
1. Storage impact assessed: provide index-size projection for all 7 child
   tables. Target: db/schema.sql; closure: documented sizes within 2× of
   estimated.
2. API contract change documented: every endpoint returning user IDs is
   listed; consumers notified. Target: docs/api-changes.md; closure: list
   reviewed by client teams.
3. Online migration plan: zero-downtime path with dual-write phase.
   Target: docs/migration-plan.md; closure: COO approval.
4. Rollback path defined: a documented procedure for reverting to integer
   PKs within 30 days of cutover.

Auditor Findings
- Calibration: All scores consistent with cited concerns.
- Evidence: All claims grounded (CA cited db/schema.sql:78, src/store/users.ts:33,
  mobile/queue.swift:120).
- Veto validity: No vetoes cast.
- Hard-rule check: All director hard rules honored. COO flagged
  rollback_reversible=false in initial assessment, which drove Condition 4
  before final vote.

Skeptic Report (CA)
- Risk 1: Index size doubling on 7 child tables (~600 MB growth)
- Risk 2: Breaking change to frontend and mobile clients (named files)
- Risk 3: Migration effectively irreversible after foreign-key rewrite
```

### Why the Skeptic Role Matters

The Skeptic is required to dig — they cannot vote APPROVE without surfacing risks. The protocol forces this. A naive advisor agreeing with the proposal would have shipped a migration that breaks the mobile client, doubles index size, and has no rollback. The Skeptic role makes that failure mode structurally impossible.

---

## Example 3 — Auditor Rejects Out-of-Domain Veto

### Proposal

> Add a dark mode toggle to the settings page. Reads system preference by default; user can override.

### Phase 1–3

| Director | Verdict | Note |
|---|---|---|
| CA | APPROVE | Trivial — CSS variable swap |
| CPO | APPROVE | User-requested; clear value |
| CSO | **VETO** | "Theme preference can be used for browser fingerprinting" |
| COO | APPROVE | No cost, no rollback complexity |
| CXO | APPROVE | Established pattern; matches OS convention |

### Phase 4 — Auditor

The Auditor checks veto validity:

> CSO's veto cites browser fingerprinting via theme preference. This is a privacy concern, not a security finding in the CSO domain as defined in `directors/chief-security-officer.md`. CSO's veto authority covers: data leak, auth bypass, secrets in code, untrusted input to sensitive sink. Theme preference does not match any of these categories.
>
> **Veto flagged as out-of-domain. Vote reverts to 5-0 APPROVE.**
>
> CSO's underlying concern is preserved as a MEDIUM-severity note for follow-up — but it does not block the proposal.

### Resolution

```
Verdict: APPROVED
Vote: 5-0 APPROVE (CSO veto flagged invalid by Auditor)

Action
Proceed with implementation. Note CSO's MEDIUM privacy concern in the
follow-up backlog; not blocking.

Conditions for Approval
1. Document the theme preference in the privacy policy if user opt-out
   tracking is added later. Target: docs/privacy.md; closure: noted in
   follow-up backlog.

Auditor Findings
- Calibration: All scores consistent.
- Evidence: All claims grounded.
- Veto validity: CSO veto flagged INVALID — out-of-domain (theme
  preference is not data protection, auth, secrets, or sensitive sink).
  Underlying concern retained as MEDIUM note.
- Hard-rule check: All director hard rules honored. CSO compliance gaps
  empty (no regulatory regime applies to a CSS-level preference toggle).
```

### Why This Matters

Without the Auditor's veto-validity check, any director could block any proposal by stretching their domain. The Auditor enforces that the veto power each director has is exactly the power defined in their profile — no more.

---

## Example 4 — Tie Escalates to Human

### Proposal

> Replace the existing REST API with GraphQL. Reasoning: partners are asking for it; flexible querying reduces over-fetching; matches modern API design.

### Phase 1–3

| Director | Verdict | Confidence | Key reasoning |
|---|---|---|---|
| CA | APPROVE | 0.7 | Schema-first design is good; existing REST has consistency issues |
| CPO | REJECT | 0.8 | "Partners asking for it" — which partners, what scope? Spec doesn't justify 3-month rewrite |
| CSO | CONCERNS | 0.6 | New injection surface; GraphQL-specific abuse (deep-nested queries, introspection in prod) — manageable but real |
| COO | REJECT | 0.85 | 3-month timeline, two parallel API surfaces during migration, double on-call load |
| CXO | APPROVE | 0.5 | DX improvement for partner integrations; user-facing surface unchanged |

**Final vote: 2 APPROVE, 2 REJECT, 1 CONCERNS = unresolvable tie pattern.**

### Phase 4 — Auditor

```
Verdict: ESCALATED
Vote: 2-2-1, unresolvable

Action
Decide manually based on the polarization report below. Two specific
questions block the board from resolving — answer either and re-convene.

Polarization Report

APPROVE side (CA, CXO):
- CA: GraphQL schema-first design solves consistency issues in current REST
- CXO: Partner DX improvement; user-facing surface unchanged

REJECT side (CPO, COO):
- CPO: Partner request scope is undocumented; product value is not
  established to justify a 3-month rewrite
- COO: Timeline + double-surface operational cost during migration is
  not budgeted; on-call burden roughly doubles for 6 months

CONCERNS (CSO):
- New attack surface (depth, complexity, introspection) requires explicit
  hardening that is not specified in the proposal

Auditor Findings
- Calibration: All scores consistent with cited concerns.
- Evidence: All claims grounded; no hallucinated citations.
- Veto validity: No vetoes cast.
- Hard-rule check: CPO validation_path_defined=false and user_role_named
  underspecified ("partners" is a category, not a named role) — CPO's
  REJECT verdict is hard-rule-consistent. COO cost_assessment.bounded=false
  for a 3-month parallel-API period — COO's REJECT is hard-rule-consistent.
  CSO compliance_review.gaps non-empty (new attack surface unhardened) —
  CSO's CONCERNS (not APPROVE) is hard-rule-consistent.

Unresolved Question for Human

The board cannot decide because the proposal lacks evidence on two
dimensions that the directors weight differently:

1. Product evidence: WHICH partners are asking, for WHAT specific queries
   they cannot currently make against REST?
2. Operational budget: Is a 3-month parallel-API period acceptable, given
   the on-call cost?

If either question is answered with specific evidence, the board can
re-convene. Without that evidence, the board recommends ESCALATION
rather than a coin-flip via automatic tiebreaker.
```

### Why No Automatic Tiebreaker

Defaulting to CA (or any director) would resolve the vote, but it would defeat the purpose of the board. The tie is signal — it tells the human that the proposal lacks the evidence needed for an aligned decision. The protocol surfaces *what* is missing, and the human decides.

A naive advisor would have given a confident "yes" or "no" and hidden the disagreement.

---

## Example 5 — Auditor Catches a Hard-Rule Violation

### Proposal

> Add a "recently viewed" carousel to the product page. Shows the last 8 products the user viewed in this session. Hidden when empty.

### Without Dissent Board

> Reasonable feature. Standard pattern. Ship it.

### With Dissent Board

**Phase 1–3** — Director assessments and final votes:

| Director | Verdict | Score | Notes |
|---|---|---|---|
| CA | APPROVE_WITH_CONDITIONS | 8 | Simple component; cache strategy needs spec |
| CPO | APPROVE | 7 | "Users want this." `user_role_named=false`, `validation_path_defined=false` (both omitted from the assessment) |
| CSO | APPROVE | 8 | Session-only data; no PII concern |
| COO | REJECT | 5 | New cache layer adds operational complexity; no monitoring plan |
| CXO | REJECT | 5 | Auto-rotating carousel traps keyboard focus; BLOCKING WCAG 2.1.1 on critical path |

**Naive vote tally:** 3 APPROVE_WITH_CONDITIONS, 2 REJECT → 3-2 APPROVE → **APPROVED WITH REVIEW**.

That would be the outcome if the Auditor only counted votes.

### Phase 4 — Auditor catches two hard-rule violations

```
Verdict: REJECTED
Vote (post-correction): 2 APPROVE_WITH_CONDITIONS, 3 REJECT

Action
Re-board after (1) defining the target user role and the success metric
for "recently viewed" engagement, and (2) replacing auto-rotation with a
keyboard-accessible navigation pattern.

Blocking Concerns
1. CPO hard-rule violation. CPO voted APPROVE while user_role_named=false
   AND validation_path_defined=false. Per chief-product-officer.md:136,
   CPO verdict cannot be APPROVE when either is false.
   Remediation: define the user role (e.g., "returning shopper who has
   browsed >2 sessions") and the success metric (e.g., "carousel CTR > X%
   measured weekly").
2. CXO BLOCKING accessibility on critical path. Auto-rotating carousel
   traps keyboard focus (WCAG 2.1.1 Keyboard). Already drove CXO REJECT;
   hard-rule satisfied.
   Remediation: replace auto-rotation with explicit user-controlled
   navigation; ensure Tab + arrow keys cycle through items.

Auditor Findings
- Calibration: All scores consistent with cited concerns post-correction.
- Evidence: All claims grounded.
- Veto validity: No vetoes cast.
- Hard-rule check:
  * CPO: VIOLATION. user_role_named=false AND validation_path_defined=false.
    CPO verdict corrected from APPROVE to REJECT per
    chief-product-officer.md:136.
  * CXO: HONORED. accessibility_audit lists BLOCKING WCAG 2.1.1 on
    critical path; CXO already voted REJECT — no correction needed.
  * CA, CSO, COO: no hard-rule conditions triggered.

Post-correction vote: 2 APPROVE_WITH_CONDITIONS (CA, CSO), 3 REJECT
(CPO-corrected, COO, CXO) → REJECTED.
```

### Why This Matters

Without the Auditor's hard-rule check, this proposal would have shipped as APPROVED WITH REVIEW — with no defined user role, no success metric, and a known accessibility blocker. Three months later, the team would have realized the feature had no measurable impact (because there was no metric) and that a non-trivial fraction of users couldn't use it at all.

The hard-rule check exists for exactly this case: a vote count that looks favorable hides a structural failure that the director profile already declared blocking.

---

## Patterns to Recognize

### When the board is working

- At least one director changes a position in Phase 2
- The Skeptic surfaces a risk the proposal hid
- The Auditor flags at least one calibration, evidence, veto-validity, or hard-rule issue per session
- REJECTED, ESCALATED, and APPROVED-WITH-CONDITIONS appear regularly — not only APPROVED
- Hard-rule violations are caught and verdicts corrected (Example 5 pattern)
- Out-of-domain vetoes are flagged invalid (Example 3 pattern)

### When the board is in convergence failure

- Every session ends 5-0 APPROVE
- Phase 2 is full of "I agree" with no concrete weakness identified
- The Auditor finds no calibration, evidence, veto-validity, or hard-rule issues
- The Skeptic surfaces risks that are generic ("performance", "security") rather than specific

If you see convergence failure: do not lower model temperature. Sharpen the Skeptic framing in the relevant director profile in `directors/<role>.md` and re-run.
