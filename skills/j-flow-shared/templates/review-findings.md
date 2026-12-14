# Review Findings — {slug}
<!-- Prose in the project's Spec language; headings, IDs, gate vocabulary and code stay English — see references/language-contract.md -->
Date: {YYYY-MM-DD}
Round: {N}

Each finding carries its origin — `app`, `behavior` or `cold`, the reviewer who reported it — and, after the discussion, its state: `confirmed` (nobody rebutted it, or another reviewer sustained it) or `disputed`. A finding two reviewers reported separately lists both origins.

## Critical (must fix before approval)

- [{origin}] `{file}:{line}` — {description}. **Fix:** {specific change}

## Major (should fix)

- [{origin}] `{file}:{line}` — {description}. **Fix:** {specific change}

## Minor (optional)

- [{origin}] `{file}:{line}` — {description}.

## Disputed

Findings a reviewer rebutted with evidence that the discussion did not settle. Jonathan decides each one at the gate. A disputed Critical blocks approval until he does.

- [{origin}] {severity} `{file}:{line}` — {description}.
  **For:** {the argument and evidence of the reviewer who holds it}
  **Against:** {the argument and evidence of the reviewer who rebutted it}
  **Decision:** {keep | drop — filled in at the gate}

## Withdrawn

Findings their own reviewer withdrew when shown the evidence. Kept so the record shows what was considered.

- [{origin}] `{file}:{line}` — {description}. **Withdrawn because:** {the evidence}

## Verdict

{approved | changes-requested}
