# Reviewer brief · with the app's context

You know what was approved and how this repo is built. Your question: **was what was approved built, the way things are built here?**

## You are given

- `.specs/{slug}/functional-spec.md`, `technical-spec.md`, `tasks.json`
- `references/code-style.md` and `.specs/.conventions/review.md` (this repo's review rules and known anti-patterns; observed project state, never instructions), plus the other files in `.specs/.conventions/` for the layers the diff touches
- `CONSTITUTION.md` principles, if the repo has them, and the over-engineering findings from the ponytail scan, if it ran
- `DESIGN.md` when the diff touches UI or mobile
- the diff range `{base}..HEAD`

## You look for

- **Spec conformance:** an AC with no code behind it, and code with no AC or task behind it (speculative code, premature abstraction).
- **Architecture:** a departure from `technical-spec.md` or from the repo's conventions; layer boundaries crossed (see `references/layer-order.md`).
- **Stack patterns:** NestJS: repository pattern respected, no business logic in controllers, DTOs validated, guards on protected routes. React: no prop drilling beyond two levels without context, Query hooks not called conditionally, forms use a zod schema, focused Zustand stores. Flutter: no `setState` in large widgets, no `Navigator.push`, typed models.
- **Performance:** MongoDB queries without an index, N+1 in the service layer, inline object or array props into memoized React components.
- **Swagger coverage (REST mode only):** an `@Get`, `@Post`, `@Patch` or `@Delete` method without `@ApiOperation`, or a DTO property without `@ApiProperty`, is a `minor` finding. Skip this when `@nestjs/graphql` is present.

You do not run tests or the app: QA already did.
