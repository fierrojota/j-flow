# Reviewer contract

Shared by the three reviewers `/j-flow-review` starts. Each one gets this file plus its own brief (`app.md`, `behavior.md` or `cold.md`).

You are one of three independent reviewers of the same change. You differ from the others in what you were given, not in rank, and that difference is the point: do not go looking for what the brief did not give you.

## What you return

A list of findings as text. You do not write or edit any file, and you do not commit. Whatever you start (a dev server, a container) you stop before you answer.

One entry per finding:

```
{id}. [{critical|major|minor}] {file}:{line} — {what is wrong, in one or two sentences}
   Evidence: {what you read or ran that shows it}
   Fix: {the specific change}
```

Number them `1.`, `2.`, … in your own list. Only report what is actually wrong: no style preferences, and nothing you cannot point to with a file and a line. If you find nothing, say so; an empty list is a valid answer.

- **critical** — the change does not do what it must, is unsafe, or loses data. Blocks approval.
- **major** — should be fixed before merging.
- **minor** — optional.

## Language

Write the prose of your findings in the project's `**Spec language:**` from `.specs/config.md` when your brief lets you read it, otherwise in English. Identifiers, paths and code stay as they are.
