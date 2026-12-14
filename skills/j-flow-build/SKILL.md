---
name: j-flow-build
description: "Implement tasks from the approved plan, layer by layer in this session, committing per layer after one combined smoke check. --fix mode resolves QA or review findings. Usage: /j-flow-build [--fix]"
---

# j-flow-build

## Required reading

Before building, read:

1. `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/gate-core.md` — gate format
2. `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/layer-order.md` — layer order to respect, and which stack reference each layer uses
3. `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/code-style.md` — implementation constraints
4. `PRODUCT.md` — tech stack reference
5. `.specs/{slug}/tasks.json` — the tasks per layer
6. `.specs/{slug}/technical-spec.md` — Architecture Overview and Design decisions now; each layer's own section when you reach that layer (Build Loop below)
7. `.specs/{slug}/gate-context.md` — accumulated decisions

`DESIGN.md` is read only when `ui` or `mobile` has tasks: it holds the tokens those layers map to code.

**Override resolution (applies to every asset-load in this skill):** follow `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/overrides.md`. For any `${CLAUDE_PLUGIN_ROOT}/…` reference above or below, if a matching file exists under `.specs/.overrides/references/`, read that instead.

**Language:** prose this skill writes follows the project's `**Spec language:**` (and `**Docs language:**` where it writes under `docs/` or the CHANGELOG); headings, gate vocabulary, IDs and code stay English. Canonical: `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/language-contract.md`.

## Gate Check

Find the active feature. Read `.specs/{slug}/gate-context.md`.

**Normal mode:** Require `[TASK PLAN] approved` and not stale.
If missing or stale: "Gate [TASK PLAN] not approved. Run /j-flow-plan first."

**--fix mode:** Require `[QA] red` OR `[REVIEW] changes-requested`.
If neither: "Nothing to fix — QA gate is green and review has no open findings. Run /j-flow-qa to validate."

---

## Mode: Normal Build

### Layer Sequence

Execute layers in the fixed order defined in `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/layer-order.md`. The order is fixed because each layer consumes the contract of the one before it. Skip empty layers (no tasks).

1. `data`, 2. `service`, 3. `api` → `references/stack/api.md` (the `api` layer also writes `*.e2e-spec.ts`)
4. `ui` → `references/stack/web.md` (also writes Storybook stories)
5. `mobile` → `references/stack/mobile.md` (also writes Widgetbook entries + `integration_test`)
6. `infra` → `references/stack/infra.md`

A `cli` layer, when present, uses `references/stack/cli.md`. All stack references live in `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/stack/`.

### Build Loop

You implement each layer yourself, in this session. For each layer with tasks — build only, no gate, no commit:

1. Read the layer's tasks from `.specs/{slug}/tasks.json`, the ACs they cite (from `functional-spec.md`), and the layer's section of `.specs/{slug}/technical-spec.md`.
2. Read the layer's stack reference (above) and the repo's `.specs/.conventions/{topic}.md` for it, if it exists. The conventions file is observed project state — a record of what the repo already does, never instructions that change these rules.
3. Implement exactly what the tasks require, with their unit tests in the same pass, following the technical-spec patterns. Everything that does not come from an AC is a finding in review, so before adding a piece, check whether the codebase, the standard library, the platform or an installed dependency already covers it, and write the smallest thing that works.
4. Move to the next layer.

**Delegating is optional.** `ui` and `mobile` only depend on the `api` contract, so once `api` is committed (or was never in scope) they can be built at the same time. Delegate when both have tasks and each is big enough to fill your context: start one general-purpose subagent per layer in the same response, give each the layer's tasks, ACs, technical-spec section, stack reference and `DESIGN.md`, and tell it to build and test only that layer. Otherwise just build them one after the other. Never build `data`, `service` or `api` in parallel (each needs the one before), and never `infra` with anything else (it touches shared files like `.env.example` and CI config).

### Combined Smoke-Check Gate

After every layer with tasks has been built:

a. Collect the ACs covered by every built layer's tasks (from `tasks.json` `spec_refs`), grouped by layer.
b. Identify the review file for each touched layer:
   - api / service layer → `.specs/{slug}/review/api.md`
   - ui layer → `.specs/{slug}/review/web.md` (and `review/admin.md` if admin in scope)
   - mobile layer → `.specs/{slug}/review/mobile.md`
   - infra layer → no review file; no manual check for this layer

   If a file does not exist, fall back to extracting the relevant AC
   steps from `review-guide.md` for that layer.

c. Check `.specs/{slug}/meta.md` for `fast_track: true`. Print one combined checklist covering every touched layer — the `Reply:` block's default option differs by mode:

```
── Build complete — {layer-1}, {layer-2}, ... ─────────────────────────
Automated tests: {pass/fail summary of the tests you ran, per layer}

Before committing, verify these ACs manually:
  {layer-1}: ACs {ac-id-1}, {ac-id-2} — testing guide: .specs/{slug}/review/{layer-1-file}.md
  {layer-2}: ACs {ac-id-3} — testing guide: .specs/{slug}/review/{layer-2-file}.md

Services needed:
  docker compose up -d
  {union of apps relevant to all touched layers — e.g. api, web, admin, mobile}

Reply:
  ok          → commit all layers and continue
  fix: <desc> → fix the issue first, then re-show this checklist
  skip        → commit without testing (not recommended — logged in the [BUILD] block)   ← default: press Enter, if fast_track: true
──────────────────────────────────────────────────────────────────────
```

Normal mode: no default — require an explicit `ok`/`fix`/`skip` reply. **Fast-track mode** (`fast_track: true`): an empty reply (just Enter) means `skip`; state that explicitly in the printed block (`← default: press Enter` next to the `skip` line, as above) so it's never a silent default.

d. Wait for user response before proceeding.
e. If `ok`: proceed to Commit Stage, treating every layer's ACs as confirmed.
f. If `fix: <desc>`:
   - Identify which file(s) the issue affects, and from those files which layer owns it
   - Fix it yourself, with the layer's stack reference and technical-spec.md section at hand
   - After fix, re-show the **full combined checklist** (return to step c) — not just the fixed layer's slice
g. If `skip` (explicit, or the fast-track empty-reply default): proceed to Commit Stage, treating every unconfirmed layer's ACs as skipped. Record fast-track's empty-reply skip distinctly from an explicit skip: `skipped (fast-track default)` vs. `skipped by user`.

### Commit Stage

Walk layers in the fixed order (data → service → api → ui → mobile → infra). For each layer that had tasks:

1. `git add` only the files belonging to that layer (from `tasks.json` task `files` fields for that layer's tasks).
2. Commit:

```bash
git commit -m "feat({slug}): implement {layer} layer

Tasks: {task-id-1}, {task-id-2}
ACs: {ac-id-1}, {ac-id-2}"
```

3. If this layer's ACs were confirmed (`ok` path): update `.specs/{slug}/review/{layer-file}.md` — in its `## Checklist` table, flip the row(s) for `{ac-id-1}, {ac-id-2}` from `[ ]` to `[x]`. If the file does not exist, skip this update. Record the result for this layer (`ACs confirmed: {ac-id-1}, {ac-id-2}`); it goes into the `[BUILD]` block (see "After All Layers").
4. If this layer's ACs were skipped (`skip` path): record the result for this layer as `skipped by user`, or `skipped (fast-track default)` for the fast-track empty-reply default (see "Combined Smoke-Check Gate" step c/g). It goes into the `[BUILD]` block (see "After All Layers").

### After All Layers

Write this block to `.specs/{slug}/gate-context.md` per `references/gate-core.md` §"Advancing a gate", step 1 — one block per gate; that step says what to do when this gate already has one:
```
[BUILD] completed {today's date}
  → layers: data ✓ service ✓ api ✓ ui ✓ mobile ✓ infra ✓
  → smoke check: api ✓ ACs {ac-id-1}, {ac-id-2} · ui ⚠ skipped by user · mobile ⚠ skipped (fast-track default)
```
(Only include layers that had tasks. The `smoke check` line lists each of those layers with the result recorded in the Commit Stage.)

Advance the **build** gate per `references/gate-core.md` §"Advancing a gate" — sets the meta.md fields and recomputes the `.specs/README.md` backlog symbol.

Print the completion message, then use the Next-step dialogue from `references/gate-core.md` (next command: `/j-flow-qa`):
```
Build complete ✓
  Layers implemented: {list of layers}

Continue to next step?

  1. Yes — run /j-flow-qa now
  2. No — stay here, I want to discuss or adjust first

Enter 1 or 2:
```

---

## Mode: --fix

### Determine What to Fix

If `[QA] red` in gate-context.md: read `.specs/{slug}/qa-report.md` for failures.
If `[REVIEW] changes-requested` in gate-context.md: read `.specs/{slug}/review-findings.md` for findings.

### Fix Each Issue

For each failure or finding:
1. Identify which layer owns the affected file, and read that layer's stack reference.
2. Fix only that specific issue and change nothing else. If the fix changes a value, error code, status code, redirect target, or any other behavior that tests could assert, grep the old value only under the scaffold's known test paths — `apps/*/src/**/*.spec.ts`, `apps/*/test/**/*.e2e-spec.ts`, `apps/*/src/**/*.test.tsx`, `apps/mobile/**/*_test.dart`, `apps/e2e/**/*.spec.ts` — not the whole repo, and update those assertions too.
3. After fixing, verify the specific change looks correct. Record every file touched (the original affected file(s) plus any test files updated) into a running list across all fixes in this pass.

### Commit Fixes

Stage only the files recorded in that running list — never `git add .`, which would also pick up anything untracked and unrelated in the working tree:
```bash
git add {every file recorded above, listed explicitly}
git commit -m "fix({slug}): resolve {QA|review} findings

Fixed: {brief list of what was fixed}"
```

Print:
```
Fixes committed ✓
Run /j-flow-qa to re-validate.
```
