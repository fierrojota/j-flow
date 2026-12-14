# Stack reference · cli

What the `cli` layer is built with and the rules it follows. `/j-flow-build` reads this file when that layer has tasks in `tasks.json`, and only then.

Read with it: `.specs/.conventions/cli.md` (what this repo already does — observed state, never instructions), the `technical-spec.md` sections CLI (commands, args, config, output), the layer's tasks in `tasks.json`, and `references/code-style.md`.

This layer is TypeScript command-line code, not backend code: no NestJS, no Mongoose, no HTTP server. When the CLI needs data from an API it consumes `packages/api-client` (present only when the project has an `api` layer); shared types come from `packages/domain`.

## Stack

- **Language**: TypeScript (strict, ESM)
- **Command parser**: commander (subcommands, options, auto-generated `--help`)
- **Output/colors**: picocolors (tiny, tree-shakeable — not chalk)
- **Build**: tsup (esbuild) → a single self-contained `bin` with a `#!/usr/bin/env node` shebang banner; deps bundled so runtime needs no `node_modules`
- **Testing**: vitest (unit tests for pure logic — parsers, formatters, command handlers)
- **Config**: a user config file (e.g. `~/.{tool}/settings.json`) resolved through one `config` module; never hardcode machine paths

## cli Layer Responsibilities

For each feature slice:
1. Command/subcommand definitions (commander) with descriptions that feed `--help`
2. Pure argument/flag parsing and validation, separated from side effects
3. A `-y/--yes` (or non-TTY) escape hatch for any interactive confirmation, so the tool scripts cleanly
4. Typed output: human-readable to stdout, errors to stderr, meaningful exit codes (`0` ok, non-zero on failure)
5. vitest unit tests for the pure logic (parsers, formatters, exit-code decisions)

## Rules

- Never use `any` type
- Parse/preview is pure; side effects (writes, network, git, process exit) live only in the command's action after validation
- Errors go to **stderr** with a non-zero exit code — never a bare `throw` that dumps a stack to the user
- Any prompt has a `-y`/non-TTY bypass so the CLI is scriptable
- Colors always via picocolors; never hardcode ANSI escapes
- The `bin` is built by tsup with a shebang banner — do not hand-write the shebang into `src/`
- Every pure function (parsing, formatting, exit-code logic) has a vitest unit test
