---
name: j-flow-shared
description: Bundle of shared templates and references for j-flow skills. This skill is not user-invocable — it exposes assets at known paths. Skills read files in `templates/` and `references/` directly via `${CLAUDE_PLUGIN_ROOT}`.
---

# j-flow-shared

This skill does not execute. It bundles shared assets that other j-flow skills read:

- `templates/` — placeholder-bearing markdown and JSON files written into target feature folders. Skills read a template, substitute placeholders, and write the result.
- `references/` — read-only docs that skills consult for canonical rules. Treat these as the single source of truth.

## Canonical sources

| Topic | File |
|-------|------|
| Gate format, status values, how to find the active feature, gate check algorithm, slug validation | `references/gate-core.md` |
| Reopen/update cascade rules, resetting a gate, stale markers | `references/gate-cascade.md` |
| Backlog symbol lookup | `references/gate-symbols.md` |
| Clarification markers, AC format | `references/spec-markers.md` |
| Build layer order, which stack reference each layer uses | `references/layer-order.md` |
| Implementation + spec constraints | `references/code-style.md` |
| What each layer is built with | `references/stack/{api,web,mobile,cli,infra}.md` |
| What each reviewer is told (three contexts, discussion round) | `references/review/{common,app,behavior,cold,discussion}.md` |
| Override resolution — how ejected assets under `.specs/.overrides/` take precedence over plugin defaults | `references/overrides.md` |
| Workflow modes (`solo`/`team`), base-branch resolution | `references/workflow-modes.md` |
| Language contract — what is translated and what is frozen | `references/language-contract.md` |
| meta.md schema | `templates/meta.md` |
| gate-context.md seed and append format | `templates/gate-context.md` + `references/gate-core.md` |
| CHANGELOG seed | `templates/changelog.md` |
| Feature artifacts: functional/technical spec, tasks, review guide, qa report, review findings, feature README | `templates/<artifact>.md` |
| Project-level templates | `templates/product.md`, `templates/design.md`, `templates/specs-index.md` |
| Project workflow config (seed) | `templates/config.md` |
| Repo convention templates | `templates/conventions/{architecture,api,web,mobile,cli,infra,testing,review}.md` |

## How to reference

Skills resolve paths as `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/templates/<file>` or `${CLAUDE_PLUGIN_ROOT}/skills/j-flow-shared/references/<file>`. Never duplicate the content here — edit the canonical file.
