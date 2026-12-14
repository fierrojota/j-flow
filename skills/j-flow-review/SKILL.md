---
name: j-flow-review
description: "Review the change with three reviewers started with different context (the app, behavior and security, and cold), who then discuss their findings. Only reachable if QA gate is green. Produces review-findings.md. Usage: /j-flow-review"
---

# j-flow-review

## Required reading

**Override resolution:** every `${CLAUDE_PLUGIN_ROOT}/…` template or reference this skill reads resolves through `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/overrides.md` — if a matching file exists under `.specs/.overrides/`, use it verbatim instead of the plugin default.

**Language:** prose this skill writes follows the project's `**Spec language:**` (and `**Docs language:**` where it writes under `docs/` or the CHANGELOG); headings, gate vocabulary, IDs and code stay English. Canonical: `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/language-contract.md`.

This session built the code, so it does not judge it: it checks the principles, hands the work to the reviewers, and puts together what they return. Read:

1. `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/gate-core.md` — gate format
2. `.specs/{slug}/gate-context.md` — accumulated decisions, and the round number of a previous `[REVIEW]` block
3. `CONSTITUTION.md` — project principles to enforce (if absent: warn and skip check)
4. Template: `templates/review-findings.md` — output format
5. The reviewer briefs in `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/review/` (`common.md`, `app.md`, `behavior.md`, `cold.md`, `discussion.md`), which you pass on to the reviewers and do not apply yourself.

## Gate Check

Find the active feature. Read `.specs/{slug}/gate-context.md`.
Require `[QA] green`.
If QA gate is absent, red, or stale:
"Gate [QA] not green. Run /j-flow-qa first (and resolve any failures with /j-flow-build --fix)."

## Process

### Principles check (blocking)

Before starting the reviewers, check `CONSTITUTION.md`:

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

5. **If all principles pass:** print `✓ Constitution: {N} principles checked.` Continue to the reviewers.

### Over-engineering check (optional)

Before starting the reviewers, run a ponytail scan:

1. **If ponytail plugin is not installed:** print `ℹ ponytail not installed — over-engineering check skipped.` Continue (non-blocking).

2. **If ponytail is installed:** invoke `/ponytail-review` on the current diff.
   - Collect findings. Each finding has format `L{line}: {tag} {what}. {replacement}.`
   - Print findings to the user.
   - Count findings by tag: `delete:`, `stdlib:`, `native:`, `yagni:`, `shrink:`.
   - These findings are **advisory** — they do not block approval.
   - Forward the findings to the reviewer with the app's context (Step "Round 1"), so it can weigh them with the spec in hand.

3. Whether skipped or run, record the outcome for the gate entry (see "If approved" section below).

### Review with three contexts

Delegating is **required** here, and this is the one place in j-flow where it is: the session that built the code cannot review it cold, and what makes a second reader useful is what that reader was not told. Start the reviewers as general-purpose subagents, and on a stronger model than the one that built the code when the runtime lets you choose one (the person who reviews should not be the model that wrote it).

**The diff range.** `{base}..HEAD`, where `{base}` is `git merge-base HEAD develop` (or `main` when there is no `develop`): everything the feature branch added.

**Read-only backstop.** Before round 1, run `git status --porcelain --untracked-files=no` and keep the output. Run it again after round 2. A reviewer returns text and edits nothing, so the two must match; if they differ, name the files, say a reviewer changed code, and do not go on to the verdict until the user has seen it.

#### Round 1 — separately

Start the three reviewers in the **same response**, so they run at the same time and cannot see each other. Each one gets `references/review/common.md`, its own brief, and the diff range, and **nothing else beyond what its brief lists**:

| Reviewer | Brief | Context it receives | Does not receive | Runs code |
|---|---|---|---|---|
| `app` | `review/app.md` | specs, tasks, `code-style.md`, `.specs/.conventions/`, constitution and ponytail findings | — | no |
| `behavior` | `review/behavior.md` | the ACs, `review-guide.md`, `review/*.md` | technical spec, tasks, conventions, `gate-context.md` | yes |
| `cold` | `review/cold.md` | the diff and the repository | everything under `.specs/`, specs, tasks, any summary of what was built | no |

Do not summarize what the feature does for any of them, and do not tell the cold one anything about the change: the independence is the reason there are three.

#### Round 2 — discussion

When all three have answered, send each reviewer the findings of the other two **without saying who wrote which**, together with `references/review/discussion.md`. Continue the same subagents so they keep what they read; if the runtime cannot, start them again with their own findings plus the others'. **One round only**: more rounds raise the cost without a stopping rule.

#### Classify; do not arbitrate

You built the code, so you do not decide who is right. Put each finding in one state, from what the reviewers said:

- `confirmed` — nobody rebutted it, or another reviewer sustained it with evidence. Merge duplicates and list each origin.
- `disputed` — a reviewer rebutted it with evidence and no one gave way.
- `withdrawn` — its own reviewer withdrew it when shown the evidence.

A finding a reviewer answered `no view` on is neither rebutted nor sustained by that reviewer; it counts only on the answers of the others. Add what round 2 turned up, marked with its origin.

### Write findings file

Always write `.specs/{slug}/review-findings.md`, following the template, regardless of verdict: each finding with its origin and state, `## Disputed` with both arguments, `## Withdrawn` with the reason. The verdict is `changes-requested` when any `confirmed` Critical exists **or any Critical is still `disputed`**: a disputed Critical blocks approval until the user decides it.

### Show Findings

Display `review-findings.md` to the user, and say how many findings each reviewer reported, how many were only theirs, and how many the discussion changed (withdrawn, new, disputed).

For each finding under `## Disputed`, show both arguments and ask the user to decide: `keep` (it stands, with its severity) or `drop`. Write the decision on the finding's `**Decision:**` line and move it to its severity section or to `## Withdrawn`.

Then ask:
"Review complete. Are there any critical or major findings that need fixing?
- Run /j-flow-build --fix to resolve findings, then re-run /j-flow-qa to validate — QA gate must be green again before approving
- Reply 'approved' only after all critical/major findings are resolved AND /j-flow-qa is green"

**Round limit.** Read the round number from the `[REVIEW]` block already in `gate-context.md` (none means this is round 1) and write the next number into the new block. At round 3 with critical findings still open, stop and ask the user how to proceed before sending them back to `/j-flow-build --fix` again: three loops usually mean the spec or the plan needs reopening (`/j-flow-reopen`), not another patch.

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
  → round {N}: {N} findings resolved, {N} disputed decided by the user, {N} withdrawn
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
  → round {N}: {N} critical findings ({N} disputed) — see review-findings.md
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
