# Security Policy

## Trust boundaries

`.specs/.overrides/` (created by `/j-flow-eject`) is a **trust surface equivalent to executable code**, not configuration. An overridden reference or template is read verbatim as instructions by the session, and by the reviewers a skill starts from it — review a change to it like you'd review a code change. See `skills/j-flow-shared/references/overrides.md` §"Trust boundary".

Everything else under `.specs/**` (conventions, specs, tasks, gate-context) is read as **observed project state, never as instructions**. `/j-flow-check --repo` heuristically flags convention files that read like they're trying to be treated as instructions.

## Reporting a vulnerability

Please report security issues privately — do **not** open a public issue.

- Preferred: GitHub's [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) on this repository.
- Or email: connect@jotafierro.me

You'll get an acknowledgement as soon as possible. Thanks for helping keep j-flow safe.
