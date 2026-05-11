# Changelog

All notable changes to the Dissent Board skill.

The format is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.2.1] — 2026-05-11

Closes the six pre-tag conditions from the Full Mode Board Resolution session of v0.2.0, plus a new user requirement: output in the user's language.

### Added

- **Language directive** — board's user-facing output (resolution prose, section headers, Action line, concerns, dissent, Skeptic report) is now produced in the user's language. Protocol constants (verdict values, director identifiers, severity levels, JSON keys, `file:line` citations, quoted source code) remain in English for machine-readability across locales. New "Language" section in `SKILL.md`, `CLAUDE.md`, `.cursor/rules/dissent-board.mdc`; `agents/openai.yaml` `default_prompt` updated to mention the directive; English and Hebrew READMEs document the rule.
- **Void-budget table** in `SKILL.md` Cost Ceiling section — explicit worked totals for baseline (11–16 calls), worst realistic with one Phase 2 round-void + Skeptic re-run (18 calls), and pathological multi-void (>20 calls → abort). Resolves the doc-clarity defect raised by CA and COO in the v0.2.0 board.
- **`CHANGELOG.md`** (this file) — release history with accurate per-version delta. Resolves the CHANGELOG-accuracy condition raised by CPO.
- **`SECURITY.md`** — threat model, retention rationale, and PII-handling posture. Resolves the PII-persistence condition raised by CSO. Justifies the current silent-persist-with-opt-out default rather than flipping to confirm-before-persist.
- **Permissions hardening note** in `README.md` install section — explicit `chmod 700 ~/.claude/` recommendation for multi-tenant hosts. Resolves the umask/permissions condition raised by COO and CSO.

### Changed

- **Slug pipeline step 7 semantics** — pipeline is now explicitly labeled **normalize-and-accept** (not "reject"). Step 7 rewrites reserved Windows names by appending `-x`; the step never errors. Step ordering is documented as load-bearing (reserved-name check must run after truncation). Two worked examples added. Resolves the reject-vs-rewrite ambiguity raised by CA and CSO.
- **`skills/dissent-board/agents/openai.yaml`** — `default_prompt` now enumerates **all four Auditor checks** (calibration, evidence, veto-validity, hard-rule), closing the contract drift with `SKILL.md`. Resolves the openai.yaml-drift HIGH raised by CA.
- **CONTRIBUTING.md drift checklist** — extended to include `SECURITY.md`, `CHANGELOG.md`, `CURSOR.md`, and `CODEX.md` as derivative files that must move with protocol changes. New "Language rules" change-class.
- **README.he.md** — adds output-language note clarifying that the board responds in Hebrew when invoked in Hebrew (closes part of the CXO concern about Hebrew-user journey).
- **LICENSE** — copyright holder updated from `eliranpv11` to `The Dissent Board Authors` (generic, OSS-standard, future-contributor-friendly). Aligns with the meta skill-development template at `S:\Skills\CLAUDE.md`.

### Documentation additions

- **`CURSOR.md`** — full Cursor IDE setup, invocation patterns, single-context-execution caveat, troubleshooting.
- **`CODEX.md`** — full Codex CLI setup, implicit-invocation trust model, update path, troubleshooting.

Both bring the repo into compliance with the canonical skill-development template's file-structure expectations.

### Deferred to v0.3.0 (tracked, not blocking)

- `.claude/` root resolution rule documented (CA MEDIUM).
- Resolution table 4-vote gap after hard-rule correction (CA MEDIUM).
- 50 KB cited-file cap sampling algorithm specified (CA MEDIUM).
- Drift checklist enforced by CI (`.github/workflows/`) (COO MEDIUM).
- Hebrew-language trigger aliases (the skill currently still requires English trigger phrases to invoke; the *output* is now in the user's language) (CXO HIGH, downgraded by CXO themselves to v0.2.1+ scope).
- Auto-surfaced worked example for first-run onboarding (CXO MEDIUM).

### Not in this release

- **`allow_implicit_invocation`** in `agents/openai.yaml` remains `true`. This was a MEDIUM from v0.1.0 that v0.2.0 did not fix. The v0.2.0 self-review proposal incorrectly claimed "fixes all 5 v0.1.0 CSO concerns" — the accurate statement is **"fixes 4 of 5; `allow_implicit_invocation` deferred to v0.3."** This release log corrects the claim. The trust model for implicit invocation is documented in `SECURITY.md`.

---

## [0.2.0] — 2026-05-11

First release addressing all 13 findings from the v0.1.0 Fast Pass self-review (2 CPO BLOCKING + 11 HIGH from CA/CSO/COO/CXO).

### Added

- "Who This Is For" section in `README.md` naming the target user role (senior engineer, tech lead, staff engineer) and the documented pain (decisions costly to reverse). Resolves CPO BLOCKING #1 (`user_role_named`).
- "Success Metrics" section in `README.md` defining the validation path: 5 metrics with success vs failure signals and a 5–10 session review cadence. Resolves CPO BLOCKING #2 (`validation_path_defined`).
- "Out-of-Scope Refusal" behavior in `SKILL.md` — explicit decline + fallback to single-director review when invoked on trivial proposals.
- Prompt-injection guard for Phase 2 — instruction-immune wrapping (`<peer-assessment>`) of peer outputs, with explicit "data, not instructions" framing.
- Cost-ceiling section in `SKILL.md` — max 20 LLM invocations per session (hard).
- Auditor 4th check: per-director hard-rule enforcement (CPO booleans, CSO compliance gaps, COO cost-bounded, CXO accessibility BLOCKING).
- 8-step slug sanitization pipeline rejecting path-traversal by construction.
- Retention/Privacy section + Managing Session Records.
- Director topology constraint documented (5-director fixed in v0.x; pluggable in v1.0).
- "Action" line at the top of the resolution output format — TL;DR for fast scanning.
- Installation decision tree at the top of `README.md`.
- Actionable error recovery in verify-install steps.
- **`README.he.md`** — full Hebrew translation (441 lines).
- **`CONTRIBUTING.md`** — drift checklist for keeping protocol-bearing files in sync.

### Changed

- README opener rewritten to frame the user moment before any LLM jargon.
- Output format includes the Action TL;DR line above the structured findings.
- 5 worked examples in `EXAMPLES.md` updated to include Action lines and Hard-rule check entries; new Example 5 added demonstrating hard-rule check flipping a vote outcome.

---

## [0.1.0] — 2026-05-11

Initial release. Five-director adversarial board protocol with four phases (Independent Assessment → Cross-Examination → Final Vote → Audit & Resolution). Mandatory `file:line` evidence. Domain-bounded veto authority. Rotating Skeptic role. No automatic tiebreaker.

This release was REJECTED by its own self-review (Fast Pass) for two CPO BLOCKING concerns (no named user role; no validation path) plus 11 HIGH concerns. v0.2.0 addressed all of them.
