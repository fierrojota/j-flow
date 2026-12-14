# Build Layer Order

Fixed implementation order for j-flow. Applied by `/j-flow-plan` (task grouping) and `/j-flow-build` (execution sequencing).

| Layer | Type | Content | Stack reference |
|-------|------|---------|-----------------|
| 1 | `data` | Mongoose schemas + DTOs + indexes | `stack/api.md` |
| 2 | `service` | NestJS services + business logic + unit tests | `stack/api.md` |
| 3 | `api` | Controllers + guards + pipes + NestJS E2E specs (`*.e2e-spec.ts`) | `stack/api.md` |
| 4 | `ui` | React components + hooks + pages + Storybook stories | `stack/web.md` |
| 5 | `mobile` | Flutter screens + widgets + providers + Widgetbook + `integration_test` | `stack/mobile.md` |
| 6 | `infra` | Docker + CI/CD + deployment config + env vars | `stack/infra.md` |

## Execution order

`1 → 2 → 3 → 4 → 5 → 6`

Layers run sequentially. Each layer commits independently. The api layer (3) must complete before ui (4) or mobile (5) start, because they consume API contracts.

## Harness layers (no build row)

Some STACK layers are not build layers — they toggle a test/tooling harness rather than adding an implementation row. They get **no numbered row and no renumber**.

- **`e2e`** — the Playwright end-to-end harness (`apps/e2e`). Written and run in the qa phase, not a build layer. Runs against the local web app when `web` is present, else an external `BASE_URL` target. Its tests live in `apps/e2e/tests/*.spec.ts` and run in QA Stage 5, gated on `has_e2e`.
- **`cli`** — a TypeScript commander app (`apps/cli`, or the repo root in `bare-single-package`). Built during `/j-flow-build` for `cli`-layer tasks, with `stack/cli.md` (no NestJS/Mongoose). It is a client of the api contract like ui/mobile — when `api` is present it consumes `packages/api-client`; it is built in the client tier and takes **no numbered build-order row**. Unit tests (vitest) live in `apps/cli/**/*.test.ts` (or `src/**/*.test.ts` when bare).

## Skipping layers

Layers with no tasks in `tasks.json` are skipped. Document the omission in `gate-context.md` after build:

```
[BUILD] completed 2026-06-12
  → layers: data ✓ service ✓ api ✓ ui ✓ mobile - infra -
```

Use `-` for skipped layers, `✓` for completed layers.

## Test placement

| Test type | Lives in | Written in |
|-----------|----------|------------|
| Unit (backend) | `apps/api/src/**/*.spec.ts` | the `service` layer |
| Unit (frontend) | `packages/ui/src/**/*.test.tsx`, `apps/web/**/*.test.tsx` | the `ui` layer |
| Unit (mobile) | `apps/mobile/test/**/*_test.dart` | the `mobile` layer |
| NestJS E2E | `apps/api/test/*.e2e-spec.ts` | the `api` layer |
| Flutter integration | `apps/mobile/integration_test/*_test.dart` | the `mobile` layer |
| Playwright E2E | `apps/e2e/tests/*.spec.ts` | the qa phase |
| Storybook stories | `packages/ui/src/**/*.stories.tsx` | the `ui` layer |
| Widgetbook entries | `apps/mobile/widgetbook/lib/**/*.dart` | the `mobile` layer |
