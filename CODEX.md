# Dissent Board — Codex CLI Setup

This document covers how to install and use Dissent Board with OpenAI's Codex CLI.

The Codex adapter lives at [`skills/dissent-board/agents/openai.yaml`](skills/dissent-board/agents/openai.yaml).

---

## Installation

Codex looks for skills under `~/.codex/skills/`. Copy this repo's skill directory into that location:

**macOS / Linux:**

```bash
mkdir -p ~/.codex/skills
cp -R skills/dissent-board ~/.codex/skills/
```

If you cloned the repo elsewhere, run the `cp -R` from inside the repo root.

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force skills\dissent-board "$env:USERPROFILE\.codex\skills\"
```

Restart Codex after copying so it discovers the new skill.

---

## How to Invoke

### Explicit invocation

```
$dissent-board
```

Then provide the proposal:

> "Apply $dissent-board to this proposal: [proposal text]"

### Implicit invocation

The skill is configured with `allow_implicit_invocation: true` (see [`agents/openai.yaml`](skills/dissent-board/agents/openai.yaml)). Codex auto-activates the skill when a task matches the trigger phrases: *board review*, *dissent board*, *expert deliberation*, *tear this proposal apart*, *get adversarial review*, *apply dissent-board*.

If you prefer manual-only invocation (more deterministic, no surprise activations), edit `~/.codex/skills/dissent-board/agents/openai.yaml` and set `allow_implicit_invocation: false`.

---

## Auditor Coverage on Codex

The Codex adapter's `default_prompt` enumerates **all four Auditor checks** (calibration, evidence, veto-validity, hard-rule) to match the canonical protocol in [`SKILL.md`](skills/dissent-board/SKILL.md). When the protocol updates the Auditor's check list, `agents/openai.yaml` must update with it — see the drift checklist in [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## Security Posture on Codex

The Codex adapter has `allow_implicit_invocation: true`. The trust model is:

- Implicit invocation does **not** expand the capability surface. The Codex host already has filesystem write authority in the user's workspace; the flag only changes who decides when the board convenes (model heuristic vs. user-typed trigger).
- The session-write target is constrained to `.claude/board-sessions/` (yes — even on Codex; the path is canonical regardless of host), and the slug pipeline rejects path-traversal by construction.

Full security rationale is in [`SECURITY.md`](SECURITY.md). For maximum-paranoia deployments (e.g., Codex running as a non-interactive agent with no user gating), set `allow_implicit_invocation: false` and require explicit invocation.

---

## Updating

When a new release is published:

**macOS / Linux:**

```bash
rm -rf ~/.codex/skills/dissent-board
cp -R skills/dissent-board ~/.codex/skills/
```

**Windows (PowerShell):**

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\skills\dissent-board"
Copy-Item -Recurse -Force skills\dissent-board "$env:USERPROFILE\.codex\skills\"
```

Restart Codex to pick up the new skill body.

If you installed via symlink instead of copy, the update happens automatically when you `git pull` this repo.

---

## Troubleshooting

### The skill does not auto-activate

1. Confirm the skill is installed: `ls ~/.codex/skills/dissent-board/` should list `SKILL.md`, `directors/`, `agents/`.
2. Confirm `agents/openai.yaml` parses as valid YAML — Codex skips skills with broken YAML silently.
3. Try explicit invocation with `$dissent-board` to confirm the skill is loaded.
4. Check Codex logs for skill-loading errors.

### Explicit invocation returns a generic response

The skill body may not have been loaded. Restart Codex and try again. If the issue persists, re-run the install commands above with `-Force` (Windows) or `cp -R` overwrite (macOS/Linux).

### The board returns 5-0 APPROVE on every session

Convergence failure — see the canonical "These Guidelines Are Working If" section in [`SKILL.md`](skills/dissent-board/SKILL.md). On Codex, the protocol runs without true parallel sub-agent isolation; sharpen the Skeptic framing in the relevant director profile and re-invoke.

---

## Caveat — Format Validation

The `agents/openai.yaml` schema is **community-convention**, not formally documented by Anthropic. The format used here is validated against working skills (e.g., the karpathy reference) but may evolve.

If a future Codex version rejects the YAML format, file an issue at https://github.com/Skills-Plugins/dissent-board-skill/issues with the parser error and Codex version.

---

## Reporting Issues

Open issues at https://github.com/Skills-Plugins/dissent-board-skill/issues. Include:
- Codex version
- Output of `ls ~/.codex/skills/dissent-board/`
- The proposal that triggered the issue (anonymized)
- The resolution output (if any was produced)
- Expected vs actual behavior
