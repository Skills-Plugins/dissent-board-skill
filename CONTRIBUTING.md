# Contributing to Dissent Board

Thank you for considering a contribution. This file is short and operational — it tells you how to make changes without breaking the protocol contract that lives across multiple files.

---

## Single Source of Truth

The canonical protocol lives in **[`skills/dissent-board/SKILL.md`](skills/dissent-board/SKILL.md)**.

Every other file that describes the protocol is a derivative of `SKILL.md` and must stay in sync with it:

| File | What it derives from `SKILL.md` |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Drop-in CLAUDE.md version of the protocol — same content, no YAML frontmatter, with a "merge with your project-specific CLAUDE.md" note at top |
| [`.cursor/rules/dissent-board.mdc`](.cursor/rules/dissent-board.mdc) | Cursor IDE rule — same protocol, condensed, with Cursor-specific frontmatter (`description`, `alwaysApply: false`) |
| [`skills/dissent-board/agents/openai.yaml`](skills/dissent-board/agents/openai.yaml) | Codex metadata — short description + default prompt that references the protocol. **Must enumerate all four Auditor checks and reference the Language directive** when those change. |
| [`README.md`](README.md) | User-facing documentation — describes the protocol but does not redefine it |
| [`README.he.md`](README.he.md) | Hebrew translation of `README.md` — must stay in sync with the English README |
| [`EXAMPLES.md`](EXAMPLES.md) | Worked examples — must reference current director names, current Auditor checks, current vote rules |
| [`SECURITY.md`](SECURITY.md) | Security threat model, retention rationale, and PII-handling posture. Update when persistence default or sensitivity-handling changes. |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history. **Must accurately state what each release fixed and what was deferred** — release-note accuracy is a CPO-domain trust commitment. |

If you change `SKILL.md`, you almost always need to change one or more of these files. The Drift Checklist below tells you which.

---

## Drift Checklist — When Changing `SKILL.md`

Run through this list every time you edit `SKILL.md`. Each row is a change-class; if your edit touches the source section, you must update the derived files.

### When you change the four-phase protocol structure

If you add/remove/rename a phase, or change phase order:

- [ ] Update `CLAUDE.md` — phase summary section
- [ ] Update `.cursor/rules/dissent-board.mdc` — protocol section
- [ ] Update `README.md` — "The Protocol" section
- [ ] Update `README.he.md` — Hebrew "Protocol" section
- [ ] Update `EXAMPLES.md` — every worked example
- [ ] Update `skills/dissent-board/agents/openai.yaml` — `default_prompt` references the phases

### When you change director domains, veto authority, or hard rules

If you change what a director covers, what they can veto, or any hard rule:

- [ ] Update `skills/dissent-board/directors/<role>.md` — the relevant director profile
- [ ] Update `SKILL.md` — "The Board" table and "Phase 4 Hard-rule check"
- [ ] Update `CLAUDE.md` — board table + Phase 4 hard-rule list
- [ ] Update `.cursor/rules/dissent-board.mdc` — board table + Phase 4 hard-rule list
- [ ] Update `README.md` — "The Five Directors" table
- [ ] Update `README.he.md` — Hebrew board table

### When you change Skeptic rotation, tiebreaker policy, or resolution rules

- [ ] Update `SKILL.md` — relevant section
- [ ] Update `CLAUDE.md` — matching section
- [ ] Update `.cursor/rules/dissent-board.mdc` — matching section
- [ ] Update `README.md` — relevant section
- [ ] Update `README.he.md` — Hebrew translation
- [ ] Update `EXAMPLES.md` — any example that demonstrates the rule

### When you change Evidence Rules, Persistence, Cost Ceiling, or Language rules

- [ ] Update `SKILL.md` — relevant section
- [ ] Update `CLAUDE.md` — matching section
- [ ] Update `.cursor/rules/dissent-board.mdc` — matching section
- [ ] Update `README.md` if the change affects user-visible behavior (cost numbers, sensitive-data handling, output language)
- [ ] Update `README.he.md` — Hebrew translation
- [ ] Update `skills/dissent-board/agents/openai.yaml` `default_prompt` if the change is contract-bearing (e.g., a new Auditor check, a new Language directive)
- [ ] Update `SECURITY.md` if the change affects the threat model or persistence posture
- [ ] Bump version in `SKILL.md` frontmatter, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `README.md` badge, `README.he.md` badge

### When you bump the version

- [ ] `skills/dissent-board/SKILL.md` — `metadata.version`
- [ ] `.claude-plugin/marketplace.json` — `metadata.version` AND `plugins[0].version`
- [ ] `.claude-plugin/plugin.json` — `version`
- [ ] `README.md` — version badge URL
- [ ] `README.he.md` — version badge URL (mirror)

### When you add or rename a director

This is a v1.0 concern — v0.x is fixed at five directors (CA, CPO, CSO, COO, CXO).

If you do change the board topology:

- [ ] Add/rename `skills/dissent-board/directors/<role>.md`
- [ ] Update `SKILL.md` — board table, Skeptic rotation, hard-rule list
- [ ] Update `CLAUDE.md`, `.cursor/rules/dissent-board.mdc`, `README.md`, `README.he.md`
- [ ] Update **every** example in `EXAMPLES.md`
- [ ] Bump the major-or-minor version (this is a breaking change to the board contract)

---

## Adding a New Language Translation

Currently `README.he.md` exists for Hebrew. To add another language (e.g., Spanish):

1. Copy `README.md` to `README.<lang>.md` (lowercase ISO 639-1 code).
2. Translate prose. Keep code blocks, install commands, file paths, and `file:line` citations in English.
3. Add a link to the new translation at the top of `README.md` (under the existing language line).
4. Add a corresponding link at the top of every other translated README pointing back to English and to sibling languages.
5. Add the new file to the file-structure listing in `README.md` and in every translation.
6. When you update `README.md` in future, you must update every translation in lockstep. The drift checklist above covers this.

---

## Director Profile Quality Bar

If you edit a director profile under `skills/dissent-board/directors/`, your edit should preserve:

1. **Stay in lane.** The Domain and Out-of-Bounds sections must be honored — do not let a director cover another's territory.
2. **Evidence-bound.** Every claim a director can make must have a clearly defined evidence form. If you add a new claim type, add a row to the Evidence Requirements table.
3. **Red Flags must be concrete.** *"Bad performance"* is not a red flag. *"Unbounded query"* is.
4. **Veto must match `SKILL.md`.** The director's veto authority section must be identical to the corresponding row in the SKILL.md board table.
5. **Skeptic framing must be three categories.** A Skeptic with two categories will produce two risks. The protocol requires three.
6. **Anti-Patterns must name what the Auditor will drop.** This is the discipline that keeps the director from producing theater.

---

## Quality Bar for the Protocol Itself

If you propose a change to `SKILL.md` that affects the four-phase structure, the Auditor checks, the cost ceiling, or any mandatory prohibition — open an issue first describing:

1. The user-visible problem the change solves.
2. The failure mode of the current protocol.
3. The concrete evidence (a real session output, a real user complaint, a real attack path) that justifies the change.

Protocol changes without that grounding will be declined. The protocol is the contract — opening it requires the same rigor a director would demand of a proposal.

---

## License

By contributing, you agree your contributions are licensed under the MIT License (see [`LICENSE`](LICENSE)).
