# Knowledge Graph

Every concept this project needs. Status moves **only on demonstrated evidence** —
something explained in your own words, in conversation. Never on self-report,
never on "I typed that file."

- `seed` — named, not yet met
- `introduced` — met it, explained it once
- `practicing` — used it correctly more than once
- `understood` — can explain it, predict its failure, and fix it when broken

**Seeded:** 2026-07-24 (adoption, Phase 2, from 6 probes)

---

## Testing

### tests-as-specification
- **status:** `introduced`
- **depends-on:** —
- **evidence:** 2026-07-24 — read `health.e2e-spec.ts` and derived what the
  unwritten `health.controller.ts` must do: "receive the GET request to /health
  and respond `status: ok` with a 200 status code." Correct.

### unit-vs-e2e-tests
- **status:** `seed`
- **depends-on:** [[tests-as-specification]]
- **evidence:** 2026-07-24 — probed (why two Jest configs): "no idea."

### jest-configuration
- **status:** `seed`
- **depends-on:** [[unit-vs-e2e-tests]]
- **evidence:** 2026-07-24 — probed: "no idea."

### nest-testing-module
- **status:** `seed`
- **depends-on:** [[nestjs-modules]], [[dependency-injection]]
- **evidence:** 2026-07-24 — probed (how `createTestApp` differs from
  `bun run start`): "no idea."

### supertest-http-assertions
- **status:** `seed`
- **depends-on:** [[tests-as-specification]], [[http-basics]]

### test-lifecycle-hooks
- **status:** `seed`
- **depends-on:** [[unit-vs-e2e-tests]]
- **note:** `beforeAll` / `afterAll`, and why `await app.close()` matters.

## NestJS

### nestjs-modules
- **status:** `seed`
- **depends-on:** [[dependency-injection]]
- **evidence:** 2026-07-24 — probed: "I have not used NestJS before, this is my
  first time." The whole framework is new. Everything under this heading is
  first-contact.

### nestjs-controllers-and-routing
- **status:** `seed`
- **depends-on:** [[nestjs-modules]], [[http-basics]]

### nestjs-bootstrap-main-ts
- **status:** `seed`
- **depends-on:** [[nestjs-modules]]

### dependency-injection
- **status:** `seed`
- **depends-on:** [[decorators-and-metadata]]

### decorators-and-metadata
- **status:** `seed`
- **depends-on:** [[typescript-compiler-config]]
- **note:** why `experimentalDecorators` + `emitDecoratorMetadata` are
  load-bearing, not decoration.

### middleware-and-pipes
- **status:** `seed`
- **depends-on:** [[nestjs-bootstrap-main-ts]]
- **note:** `cookieParser()` vs `ValidationPipe` — two different stages of the
  request lifecycle.

### validation-and-dtos
- **status:** `seed`
- **depends-on:** [[middleware-and-pipes]], [[decorators-and-metadata]]

## Language and tooling

### typescript-compiler-config
- **status:** `seed`
- **depends-on:** [[typescript-basics]]

### typescript-basics
- **status:** `seed`
- **depends-on:** —
- **note:** types, interfaces, generics (`Promise<INestApplication>`), `async`/`await`.

### monorepo-workspaces
- **status:** `seed`
- **depends-on:** [[package-scripts]]
- **evidence:** 2026-07-24 — probed: "no idea." (Note: the probe as asked
  contained a wrong premise about where packages installed; the concept is
  unprobed in practice.)

### package-scripts
- **status:** `seed`
- **depends-on:** —

### lockfiles
- **status:** `seed`
- **depends-on:** [[package-scripts]]

### linting
- **status:** `seed`
- **depends-on:** [[typescript-basics]]

### http-basics
- **status:** `seed`
- **depends-on:** —
- **note:** methods, status codes, headers, cookies, request/response bodies.

## Practices this project is currently missing

Absence is curriculum. Each of these is real engineering work that does not
exist in the repo yet.

### version-control-basics
- **status:** `seed`
- **depends-on:** —
- **gap:** git exists with 4 commits, but **all of them are documentation**.
  Every line of code you have written is untracked. Section 1 fixes this.

### environment-variables-and-secrets
- **status:** `seed`
- **depends-on:** [[http-basics]]
- **gap:** `setup-env.ts` reads a `.env.test` that does not exist.
- **evidence:** 2026-07-24 — probed: "no idea."

### databases-and-sql
- **status:** `seed`
- **depends-on:** —

### orm-and-migrations
- **status:** `seed`
- **depends-on:** [[databases-and-sql]], [[nestjs-modules]]
- **note:** Prisma schema, `migrate dev` vs `migrate deploy`.

### password-hashing
- **status:** `seed`
- **depends-on:** [[databases-and-sql]]

### jwt-and-sessions
- **status:** `seed`
- **depends-on:** [[password-hashing]], [[http-basics]]

### authorization-guards
- **status:** `seed`
- **depends-on:** [[jwt-and-sessions]], [[nestjs-modules]]

### websockets-and-socketio
- **status:** `seed`
- **depends-on:** [[authorization-guards]]

### containers-and-docker
- **status:** `seed`
- **depends-on:** [[environment-variables-and-secrets]]

### ci-cd-pipelines
- **status:** `seed`
- **depends-on:** [[version-control-basics]], [[unit-vs-e2e-tests]], [[containers-and-docker]]

### deployment-and-ops
- **status:** `seed`
- **depends-on:** [[ci-cd-pipelines]]
- **note:** VM, reverse proxy, HTTPS, backups.
