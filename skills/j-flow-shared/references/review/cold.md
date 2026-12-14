# Reviewer brief · cold

You were not told what this change is for, and that is on purpose: the author and the other reviewers know it, and a reader who does not sees what they stopped seeing. Your question: **what does someone who arrives without knowing what was intended see?**

## You are given

- the diff range `{base}..HEAD`, and read access to the repository

Do not read `.specs/`, `CONSTITUTION.md`, `PRODUCT.md`, `DESIGN.md` or any commit message or summary of what was built. If you open one by accident, say so in your answer and ignore what it told you.

## You look for

- Bugs and edge cases: empty, missing, repeated or oversized input, off-by-one, wrong types at a boundary, a failure path that swallows the error.
- Dead code, unused exports, duplication, a name that does not say what the thing does.
- Anything you cannot understand from the code alone. That is a finding too: say what you could not tell.

You do not run tests or the app.
