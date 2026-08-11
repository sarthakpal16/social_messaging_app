# File Map

Every file on disk, and **why it exists**. Statuses come from evidence only:

- `known` — explained in conversation, in your own words
- `parked` — not yet earned. Bookkeeping, not judgment. Each line says when it comes due.
- `generated` — machine-made. Never edit by hand. Always rebuildable.

**Last updated:** 2026-07-24 (adoption, Phase 2)

This map is parked-heavy. That is the honest ledger: 6 probes were run, 1 was
answered. Every `parked` line below is a lesson already scheduled.

---

## Root

| Path | Why it exists | Status |
|---|---|---|
| `package.json` | Declares the repo a **workspace root** (`workspaces: ["apps/*"]`) so `apps/api` and a future `apps/web` are one installable project. → [[monorepo-workspaces]] | `parked` — Section 1 |
| `bun.lock` | Records the exact resolved version of every dependency so installs are reproducible. → [[lockfiles]] | `generated` |
| `.gitignore` | Keeps `node_modules/`, build output, and `.env` out of version control. → [[version-control-basics]], [[environment-variables-and-secrets]] | `parked` — Section 1 |
| `notes.md` | Empty scratch file. No role yet. | `parked` — delete or claim it |
| `node_modules/` | Holds only a `.bun` cache marker — bun put the actual packages in `apps/api/node_modules/`. | `generated` |
| `learning/` | This adoption's artifacts: project, map, graph, plan. | `known` |

## docs/

| Path | Why it exists | Status |
|---|---|---|
| `docs/superpowers/specs/2026-07-23-social-platform-design.md` | The v1 design: goals, stack, data model, feature behavior, deployment, recorded trade-offs (AI-vs-E2EE). The source of truth for *what* gets built. | `parked` — you authored this, so it will flip fast; entered parked only because it wasn't probed |
| `docs/superpowers/plans/2026-07-23-01-api-foundation-and-auth.md` | Plan 1 of 5: step-by-step build of the API skeleton, Docker Postgres, Prisma, and auth. The source of truth for *how* to build it. | `parked` — same |

## apps/api/ — config

| Path | Why it exists | Status |
|---|---|---|
| `package.json` | Declares the API's own dependencies and the four scripts you actually run (`start:dev`, `lint`, `test`, `test:e2e`). Also embeds the **unit-test** Jest config. → [[package-scripts]], [[unit-vs-e2e-tests]] | `parked` — Section 1 |
| `tsconfig.json` | Tells TypeScript how to compile. Two settings are load-bearing for Nest: `experimentalDecorators` and `emitDecoratorMetadata` — without them, `@Controller()` and dependency injection do not work. → [[typescript-compiler-config]], [[decorators-and-metadata]] | `parked` — Section 2 |
| `nest-cli.json` | Config for the `nest` command (`nest build`, `nest start --watch`): where source lives, wipe `dist/` before each build. | `parked` — Section 1 |
| `eslint.config.mjs` | Lint rules — catches mistakes before they run. → [[linting]] | `parked` — Section 1 |
| `node_modules/` | Where bun actually installed the API's packages. | `generated` |

## apps/api/src/ — the app itself

| Path | Why it exists | Status |
|---|---|---|
| `src/main.ts` | **Empty (0 bytes).** Will be the entry point: creates the Nest app, wires cookie-parser and the validation pipe, listens on a port. → [[nestjs-bootstrap-main-ts]] | `parked` — **you write this next** |
| `src/app.module.ts` | **Empty (0 bytes).** Will be the root module: the registry telling Nest which controllers and providers exist. → [[nestjs-modules]] | `parked` — **you write this next** |
| `src/health/health.controller.ts` | **Empty (0 bytes).** Will answer `GET /health` with `{ status: 'ok' }` — the endpoint CI and the deploy smoke-check will hit. → [[nestjs-controllers-and-routing]] | `parked` — **you write this next** |

## apps/api/test/ — the test harness

Your self-flagged black box. All four probed; one answered.

| Path | Why it exists | Status |
|---|---|---|
| `test/health.e2e-spec.ts` | The e2e test for `/health`: starts the app, sends a real HTTP request, asserts `200` and `{ status: 'ok' }`. **You read this correctly** — derived the unwritten controller's behavior straight from the test. → [[tests-as-specification]], [[supertest-http-assertions]] | `known` |
| `test/create-app.ts` | Shared helper that boots an app instance *for tests* using Nest's testing utilities, applying the same middleware and pipes the real app will use — so tests exercise the real configuration. → [[nest-testing-module]], [[test-lifecycle-hooks]] | `parked` — probed 2026-07-24, "no idea"; Section 2 |
| `test/jest-e2e.json` | The **e2e** Jest config: different root, different filename pattern, and an env-loading step — which is why there are two configs, not one. → [[jest-configuration]], [[unit-vs-e2e-tests]] | `parked` — probed 2026-07-24, "no idea"; Section 2 |
| `test/setup-env.ts` | Runs before e2e tests and loads `.env.test` into `process.env` — so tests hit a test database, not a real one. The file it reads does not exist yet; the `existsSync` guard makes that harmless today. → [[environment-variables-and-secrets]] | `parked` — probed 2026-07-24, "no idea"; Section 3 (when Postgres arrives) |

---

## Not on disk yet, but named in the spec

Listed so they aren't surprises later: `apps/web/` (Next.js), `prisma/schema.prisma`,
`.env` / `.env.test`, `Dockerfile`s, `docker-compose.yml`, `Caddyfile`,
`.github/workflows/`. Each arrives in its own section.
