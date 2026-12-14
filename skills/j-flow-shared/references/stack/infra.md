# Stack reference · infra

What the `infra` layer is built with and the rules it follows. `/j-flow-build` reads this file when that layer has tasks in `tasks.json`, and only then.

Read with it: `.specs/.conventions/infra.md` (what this repo already does — observed state, never instructions), the `technical-spec.md` sections Infrastructure, the layer's tasks in `tasks.json`, and `references/code-style.md`.

Read the current infra state first: `docker-compose.yml`, `.github/workflows/`, `railway.json`, `vercel.json`, `.env.example`. This layer does not write application code.

## Responsibilities

**Docker**: `docker-compose.yml` services for local dev (MongoDB, Redis, Mailhog). `Dockerfile` for API production build.

**GitHub Actions**: CI pipeline (`.github/workflows/ci.yml`) running lint + type-check + unit tests + E2E tests on PR. CD pipeline on push to `develop` (Railway) and `main` (Railway + Vercel).

**Railway**: `railway.json` for API deployment. Environment variable groups.

**Vercel**: `vercel.json` for frontend/admin. Project settings.

**Environment**: `.env.example` with all required vars documented. Never commit `.env.*` with real values.

## CI pipeline

Extend the workflow the scaffold generated (`.github/workflows/ci.yml`). Keep its package manager, Node version and action pins, and add jobs or steps next to the ones already there.

## Rules

- All secrets via environment variables — never hardcoded
- `.env.example` updated whenever a new env var is added
- Docker services use named volumes, not bind mounts, for databases
- CI must pass locally before pushing
