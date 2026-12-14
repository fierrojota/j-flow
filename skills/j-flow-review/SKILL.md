---
name: j-flow-review
description: "Review the change against the approved specs with a reviewer that did not write it. Only reachable if QA gate is green. Produces review-findings.md. Usage: /j-flow-review"
---

# j-flow-review

## Required reading

**Override resolution:** every `${CLAUDE_PLUGIN_ROOT}/…` template or reference this skill reads resolves through `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/overrides.md` — if a matching file exists under `.specs/.overrides/`, use it verbatim instead of the plugin default.

**Language:** prose this skill writes follows the project's `**Spec language:**` (and `**Docs language:**` where it writes under `docs/` or the CHANGELOG); headings, gate vocabulary, IDs and code stay English. Canonical: `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/language-contract.md`.

This session built the code, so it does not judge it: it checks the principles, hands the work to a reviewer, and writes down what comes back. Read:

1. `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/gate-core.md` — gate format
2. `.specs/{slug}/gate-context.md` — accumulated decisions, and the round number of a previous `[REVIEW]` block
3. `CONSTITUTION.md` — project principles to enforce (if absent: warn and skip check)
4. Template: `templates/review-findings.md` — output format
5. The reviewer brief `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/review/reviewer.md`, which you pass on to the reviewer and do not apply yourself.

## Gate Check

Find the active feature. Read `.specs/{slug}/gate-context.md`.
Require `[QA] green`.
If QA gate is absent, red, or stale:
"Gate [QA] not green. Run /j-flow-qa first (and resolve any failures with /j-flow-build --fix)."

## Process

### Principles check (blocking)

Before starting the reviewer, check `CONSTITUTION.md`:

1. **If file does not exist:** print `⚠ CONSTITUTION.md not found — principles check skipped. Run /j-flow-project to generate it.` Continue (non-blocking).

2. **If file exists but contains the placeholder** (line matching `*(none defined`): print `⚠ No principles defined in CONSTITUTION.md — skipping check.` Continue (non-blocking).

3. **If principles are defined:** for each principle (P1, P2, ...):
   - Read the principle name and text.
   - Evaluate the feature's changed files (from `tasks.json` file list) against the principle.
   - Report:
     - `✓ P{N} — {name}` if no violation detected.
     - `✗ P{N} — {name}: {specific violation, with file and location if possible}` if violated.

4. **If any principle is violated (`✗`):**
   ```
   [REVIEW] BLOCKED — constitution violation(s) found:

     ✗ P{N} — {name}: {violation detail}

   Fix the violation(s) above before re-running /j-flow-review.
   CONSTITUTION.md principles are inviolable — they cannot be overridden per-feature.
   ```
   Do NOT write any gate entry. Stop here.

5. **If all principles pass:** print `✓ Constitution: {N} principles checked.` Continue to the reviewer.

### Over-engineering check (optional)

Before starting the reviewer, run a ponytail scan:

1. **If ponytail plugin is not installed:** print `ℹ ponytail not installed — over-engineering check skipped.` Continue (non-blocking).

2. **If ponytail is installed:** invoke `/ponytail-review` on the current diff.
   - Collect findings. Each finding has format `L{line}: {tag} {what}. {replacement}.`
   - Print findings to the user.
   - Count findings by tag: `delete:`, `stdlib:`, `native:`, `yagni:`, `shrink:`.
   - These findings are **advisory** — they do not block approval.
   - Forward the findings to the reviewer (Step "Start the reviewer") so it can weigh them with the spec in hand; they go in `review-findings.md` under an `## Over-engineering` section.

3. Whether skipped or run, record the outcome for the gate entry (see "If approved" section below).

### Start the reviewer

Delegating is **required** here: the session that built the code should not be the one that reviews it. Start one general-purpose subagent, and on a stronger model than the one that built the code when the runtime lets you choose one (a reviewer should not be the model that wrote the change). Give it `references/review/reviewer.md` plus what that brief lists: the specs, `tasks.json`, `review-guide.md` and `review/*.md`, `references/code-style.md`, `.specs/.conventions/review.md` (if it exists), `DESIGN.md` for UI or mobile, the ponytail findings, and the diff range `{base}..HEAD`, where `{base}` is `git merge-base HEAD develop` (or `main` when there is no `develop`). The template `templates/review-findings.md` is yours, not the reviewer's.

**Read-only backstop.** Before starting it, run `git status --porcelain --untracked-files=no` and keep the output; run it again when the reviewer answers. A reviewer returns text and edits nothing, so the two must match. If they differ, name the files and say the reviewer changed code before going on.

The reviewer returns findings as text. You write `review-findings.md` from them, following the template, in the `Critical` / `Major` / `Minor` sections, with its verdict.

**Round limit.** Read the round number from the `[REVIEW]` block already in `gate-context.md` (none means this is round 1) and write the next number into the new block. At round 3 with critical findings still open, stop and ask the user how to proceed before sending them back to `/j-flow-build --fix` again: three loops usually mean the spec or the plan needs reopening (`/j-flow-reopen`), not another patch.

### Show Findings

Display `review-findings.md` to the user.

Ask:
"Review complete. Are there any critical or major findings that need fixing?
- Run /j-flow-build --fix to resolve findings, then re-run /j-flow-qa to validate — QA gate must be green again before approving
- Reply 'approved' only after all critical/major findings are resolved AND /j-flow-qa is green"

### Write findings file

Always write `.specs/{slug}/review-findings.md` regardless of verdict (if you have not already).

### If approved (no critical findings or all resolved):

Before accepting approval, verify the most recent gate-context.md `[QA]` entry is `green` and dated **after** the last `[REVIEW] changes-requested` entry. If QA is stale or absent:
```
Cannot approve — QA gate must be re-run after review fixes.
Run /j-flow-qa first, then reply 'approved'.
```

Write this block to `.specs/{slug}/gate-context.md` per `references/gate-core.md` §"Advancing a gate", step 1 — one block per gate; that step says what to do when this gate already has one:
```
[REVIEW] approved {today's date}
  → constitution: ✓ {N} principles checked
  → ponytail: {✓ N findings | skipped — not installed}
  → round {N}: {N} findings resolved
```

Advance the **review** gate per `references/gate-core.md` §"Advancing a gate" — sets the meta.md fields and recomputes the `.specs/README.md` backlog symbol.

Print the completion message, then use the Next-step dialogue from `references/gate-core.md` (next command: `/j-flow-finish`):
```
Review approved ✓

Continue to next step?

  1. Yes — run /j-flow-finish now
  2. No — stay here, I want to discuss or adjust first

Enter 1 or 2:
```

### If changes requested (critical findings remain):

Write this block to `.specs/{slug}/gate-context.md` per `references/gate-core.md` §"Advancing a gate", step 1 — one block per gate; that step says what to do when this gate already has one:
```
[REVIEW] changes-requested {today's date}
  → round {N}: {N} critical findings — see review-findings.md
```

Print the completion message, then use the Next-step dialogue from `references/gate-core.md` (next command: `/j-flow-build --fix`):
```
Review: changes requested
{N} critical finding(s) need resolution.
See .specs/{slug}/review-findings.md

Continue to next step?

  1. Yes — run /j-flow-build --fix now
  2. No — stay here, I want to discuss or adjust first

Enter 1 or 2:
```
