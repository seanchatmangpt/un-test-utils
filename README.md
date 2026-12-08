# un-test-utils

`un-test-utils` is a Node.js CLI testing toolkit. Its `package.json` describes it as
"Zero-config CLI testing for Node.js — local and Docker cleanroom execution" (version 26.6.19, MIT,
Node >= 18). It ships a fluent scenario DSL, local and Docker ("cleanroom") CLI runners, snapshot and
assertion helpers, a coverage analyser, and a `ctu` command-line tool that scaffolds tests and reports
on a CLI under test. The package is published from `dist/`, built with `unbuild` (no `build.config.*`
is tracked) from the root `index.js`, which re-exports the workspace packages under `packages/*`
(`package.json` `build` script and `exports` map).

The tree also carries a nested copy of the project under its former name, `citty-test-utils/`
(that directory's `package.json` is `"name": "citty-test-utils"`, version 1.0.2), plus `src-backup/`,
`hive/`, `playground/` and `projects/` sample CLIs. The live source is `packages/*` with `src/cli.mjs`
as the CLI entry shim.

## Install

Add the `un-test-utils` package as a dev dependency with the package manager of your choice
(`npm install -D un-test-utils`, `pnpm add -D un-test-utils` or `yarn add -D un-test-utils`).

Docker is optional and only needed for cleanroom runs (`testcontainers` is a runtime dependency,
`package.json` dependencies).

## Usage

```js
import { scenario } from 'un-test-utils/scenario'

await scenario('CLI smoke test')
  .step('Show help', '--help')
  .expectSuccess()
  .expectOutput(/USAGE/)
  .step('Show version', '--version')
  .expectSuccess()
  .expectOutput(/\d+\.\d+\.\d+/)
  .execute()
```

Set `TEST_RUNNER=cleanroom` to run the same test in an isolated Docker container; no code change is
needed (`packages/scenario/index.js`, `mode()` resolution falls back to `process.env.TEST_RUNNER`).

## API

The exports below are defined in the workspace packages. The root `index.js` re-exports the scenario
DSL, the runners, `wrapExpectation` and the snapshot helpers; coverage is exposed only through the
`un-test-utils/coverage` subpath and `packages/cli/index.js`.

| Export | From | Description |
|---|---|---|
| `scenario(name)` | `un-test-utils/scenario` | Fluent scenario builder. Chain `.step()`, `.expectSuccess()`, `.execute()`. |
| `concurrentScenario`, `localScenario`, `cleanroomScenario`, `scenarioTemplates` | `un-test-utils/scenario` | Scenario variants and templates (`packages/scenario/index.js`). |
| `runCitty(args, opts?)` | `un-test-utils` | Run CLI args. Auto-detects local or cleanroom mode from config `mode` / `cleanroom.enabled` or `isCleanroomActive()` (`packages/runners-local/index.js`). |
| `runLocalCitty(args, opts?)` | `un-test-utils` | Run CLI args locally via `spawnSync`. Returns assertion-wrapped result. |
| `runCittySafe(args, opts?)` | `un-test-utils` | Like `runCitty` but never throws; failed runs return a wrapped error result. |
| `setupCleanroom(opts)` | `un-test-utils` | Spin up a Docker cleanroom container before a test suite. |
| `teardownCleanroom()` | `un-test-utils` | Stop and remove the cleanroom container. |
| `SnapshotManager`, `matchSnapshot`, `SnapshotConfig` | `un-test-utils` | Snapshot helpers from `@un-test/core` (`packages/core/src/assertions/snapshot.js`). |
| `ASTAnalyzer`, `ASTCacheLayer`, `CLCoverageAnalyzer` | `un-test-utils/coverage` | Coverage and AST analysis (`packages/coverage/index.js`). |

### Scenario builder methods

Methods live on the builder returned by `scenario()` in `packages/scenario/index.js`.

| Method | Description |
|---|---|
| `.step(name, args, opts?)` | Add a step. `args` is a string (split on spaces) or `string[]`. |
| `.expectSuccess()` | Assert exit code 0. |
| `.expectFailure()` | Assert non-zero exit code. |
| `.expectOutput(pattern)` | Assert stdout contains string or matches regex. |
| `.expectStderr(pattern)` | Assert stderr contains string or matches regex. |
| `.expectExit(code)` | Assert specific exit code. |
| `.expectJson(fn)` | Parse stdout as JSON and pass to validator function. |
| `.expectSnapshot(name)` | Snapshot-test the full result. |
| `.concurrent()` | Run all steps in parallel instead of sequentially. |
| `.mode('local'\|'cleanroom')` | Override auto-detected execution mode. |
| `.execute()` | Run all steps. Returns `Promise<{ scenario, results, success }>`. |

### Subpath imports

```js
import { scenario, concurrentScenario, localScenario, cleanroomScenario } from 'un-test-utils/scenario'
import { runLocalCitty, runCitty, runCittySafe } from 'un-test-utils/runners-local'
```

| Subpath | Contents (`package.json` exports) |
|---|---|
| `un-test-utils` | Root `index.js` re-exports: scenario + runners + `wrapExpectation` + snapshot helpers. No coverage. |
| `un-test-utils/scenario` | Scenario DSL (`scenario`, `concurrentScenario`, `localScenario`, `cleanroomScenario`, `scenarioTemplates`). |
| `un-test-utils/core` | Assertions, snapshot helpers, logging and CLI entry resolution (`packages/core/src/index.js`). |
| `un-test-utils/runners-local` | `runLocalCitty`, `runCitty`, `runCittySafe`, `getCittyConfig`, `wrapWithAssertions`. |
| `un-test-utils/runners-cleanroom` | `setupCleanroom`, `runCitty`, `runCittySafe`, `isCleanroomActive`, `teardownCleanroom`. |
| `un-test-utils/coverage` | `ASTAnalyzer`, `ASTCacheLayer`, `CLCoverageAnalyzer`, helpers. |

## The `ctu` CLI

`package.json` `bin` maps `ctu`, `ctu-showcase` and `un-test-utils` to `dist/packages/cli/index.mjs`;
`src/cli.mjs` is a one-line shim that imports `packages/cli/index.mjs`. The command tree is defined
in `packages/cli/index.mjs` (`subCommands`) and `packages/cli/commands/`:

| Command | Subcommands | Source |
|---|---|---|
| `ctu test` | `run`, `scenario`, `help`, `version`, `error` | `packages/cli/commands/test.js` |
| `ctu gen` | `project`, `test`, `scenario`, `cli`, `config` | `packages/cli/commands/gen.js` |
| `ctu runner` | `execute`, `local`, `cleanroom` | `packages/cli/commands/runner.js` |
| `ctu info` | `version`, `features`, `config`, `all` | `packages/cli/commands/info.js` |
| `ctu analysis` | `discover`, `coverage`, `recommend`, `analyze`, `ast-analyze`, `report`, `export`, `stats` | `packages/cli/commands/analysis.js` |
| `ctu auto` | `magic`, `heal`, `qol`, `cover`, `docs`, `evolve`, `isolate`, `mock`, `record` | `packages/cli/commands/auto.js` |
| `ctu install-deps` | none | `packages/cli/commands/install-deps.js` |

## Environment variables

Defaults are read in `packages/runners-local/index.js` (`TEST_CWD`, `TEST_CLI_PATH`) and
`packages/scenario/index.js` (`TEST_RUNNER`).

| Variable | Default | Description |
|---|---|---|
| `TEST_RUNNER` | `local` | Set to `cleanroom` to use Docker execution. |
| `TEST_CLI_PATH` | `./src/cli.mjs` | Path to the CLI entry point under test. |
| `TEST_CWD` | `process.cwd()` | Working directory for CLI execution. |

The repository's own `vitest.config.js` sets `TEST_CLI_PATH` to `./playground/src/cli.mjs` so the
test suite exercises the sample CLI rather than the library's own entry.

## Repository layout

| Path | Role |
|---|---|
| `packages/core` | `@un-test/core`: assertions, snapshot manager, logging, CLI entry resolution. |
| `packages/runners-local` | `@un-test/runners-local`: `spawnSync`-based runner and config loading. |
| `packages/runners-cleanroom` | `@un-test/runners-cleanroom`: Docker container setup and runner. |
| `packages/scenario` | `@un-test/scenario`: scenario DSL and templates. |
| `packages/coverage` | `@un-test/coverage`: CLI coverage and AST analysis. |
| `packages/autodx` | `@un-test/autodx`: the `auto` verbs (cover, docs, evolve, heal, isolate, magic, mock, qol, record). |
| `packages/cli` | `@un-test/cli`: the `ctu` command tree; `src/cli.mjs` imports it. |
| `src/` | Legacy entry and `src/core` modules (697 lines by `git ls-tree -r --name-only HEAD \| grep -E '^src/' \| xargs -I{} git show HEAD:{} \| wc -l`); not the `exports` target. |
| `test/` | Vitest suites: `unit`, `integration`, `bdd`, `readme`, `helpers`, `setup`. |
| `docs/` | Guides (`docs/guides/getting-started.md`, `migration.md`, `troubleshooting.md`), architecture notes and release plans. Some pages still refer to the former name `citty-test-utils`. |
| `playground/`, `projects/`, `examples/` | Sample CLIs and example tests used by scenarios. |
| `citty-test-utils/` | Nested copy of the project under its former name (see above); not part of the `exports` map. |
| `src-backup/`, `hive/`, `scratch/` | Backup and agent-working directories. |

## Development

Scripts are defined in `package.json` (`scripts`) and wrapped by the `Justfile`. Node 18 or newer is
required (`package.json` `engines`); no `package-lock.json`, `pnpm-lock.yaml` or `yarn.lock` is
tracked at HEAD. Run a script with `npm run <name>`:

| Script | Command |
|---|---|
| `build` | `unbuild` (writes `dist/`, which is not tracked; required before using the package entry) |
| `test:run` | `vitest run test/unit/` |
| `test:unit` | `vitest run test/unit/` |
| `test:integration` | `vitest run test/integration` |
| `test:bdd` | `vitest run test/bdd/` |
| `test:readme` | `vitest run test/readme` |
| `test:cleanroom` | `vitest run test/integration/cleanroom*.test.mjs` (needs Docker) |
| `test:coverage` | `vitest run test/unit/ --coverage` |
| `test:watch` | `vitest watch test/unit/` |
| `lint` | `eslint packages/*/**.{js,mjs} src/` |
| `typecheck` | `tsc --noEmit` |

The `Justfile` recipes map as follows: `just test` runs `npm run test:run`, `just test-full` runs
`npm run test:coverage`, `just test-watch` runs `npm run test:watch`, `just build` runs
`npm run build`, and `just ci` is an alias for `test-full`. The `demo` and `demo:enterprise` scripts
point at `demo.mjs` and `demo-enterprise.js`, which are not tracked at HEAD.

## Repository status

| Item | Value |
|---|---|
| As-of commit | `88cf66efb5` (`git -C /Users/sac/un-test-utils rev-parse HEAD`) |
| Branch | `main` |
| Primary language | JavaScript (`.js` + `.mjs`). By tracked lines excluding `node_modules/`: `.js` 47,287 and `.mjs` 34,547; then `.puml` 7,010 (under `docs/architecture` and `citty-test-utils/docs`), `.json` 2,366 and `.sh` 1,862; `.md` 156,756 is prose. Command: `git ls-tree -r --name-only HEAD \| grep -E '\.js$' \| grep -v node_modules \| xargs -I{} git show HEAD:{} \| wc -l`, repeated per extension. |
| Active source lines | 13,255 in `src/`, `packages/` and `index.js`: `git ls-tree -r --name-only HEAD \| grep -E '^(src\|packages)/.*\.(js\|mjs)$\|^index\.js$' \| xargs -I{} git show HEAD:{} \| wc -l` |
| All tracked `.js`/`.mjs` lines | 81,834 including the nested `citty-test-utils/` copy (38,983) and `test/` (7,769): `git ls-tree -r --name-only HEAD \| grep -E '\.(js\|mjs)$' \| grep -v node_modules \| xargs -I{} git show HEAD:{} \| wc -l` |
| Last commit | 2026-12-05 (`git log -1 --format=%cI`); README last changed 2026-06-19 (`git log -1 --format=%cI -- README.md`) |
| Status | active |
| Evidence | HEAD commit `88cf66e` is dated 2026-12-05, three days before the 2026-12-08 sweep date; the previous commit `aa86d5f` is dated 2026-11-16. |

The repository is a first-party project (`package.json` `repository.url` is
`https://github.com/seanchatmangpt/un-test-utils.git`), not a fixture or vendored checkout.
