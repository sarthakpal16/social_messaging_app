# Project — Social Messaging App

**Adopted:** 2026-07-24
**Triage decision:** Adopt (no trim)

## About me

Learning backend development and real-world deployment (CI/CD, Docker, ops).
This is both a learning project and a portfolio piece.

**How the code got built:** I wrote the design spec and an implementation plan
(Plan 1 of 5) with AI assistance, then typed the code by hand myself, file by
file, following the plan. I deliberately declined having the AI write the code
for me.

**Honest self-assessment (2026-07-24):** "Most of it was 'the plan says so.' I
didn't understand completely why we did what we did." Typing it is not the same
as understanding it — that gap is exactly what this adoption exists to close.

**Scariest area, self-reported:** the testing files (`apps/api/test/*`) — two
Jest configs, `Test.createTestingModule`, `ValidationPipe`, `cookieParser`,
`setup-env.ts`. Phase 2 probes concentrated here.

**How I work:** step-by-step guidance, I type the code myself, Claude reviews
and explains but does not write project code for me.

## The idea

A messenger with a friend system. Users sign up, search for and befriend other
users, and chat with friends in real time. Installable as a PWA, deployed to a
public URL on free-tier infrastructure with an automated test-and-deploy
pipeline.

Facebook-style features (posts, feed, likes) are deliberately deferred to v2.

Full design: [`docs/superpowers/specs/2026-07-23-social-platform-design.md`](../docs/superpowers/specs/2026-07-23-social-platform-design.md)

## MVP

### In

1. **Auth** — signup (email + bcrypt password), login, JWT access + refresh
   tokens in httpOnly cookies, token rotation, route guards.
2. **Users** — profile read/update, user search by display name.
3. **Friends** — send / accept / decline friend requests, friends list,
   unfriend.
4. **Chat** — one-to-one real-time messaging between friends via Socket.IO,
   persisted to Postgres, history survives refresh, unread counts.
5. **Deploy** — Docker Compose stack (caddy / web / api / postgres) on a free
   VM, HTTPS, GitHub Actions pipeline that tests on PR and deploys on merge.

Plus a PWA manifest + service worker so the web app installs to a phone.

### Frozen

Nothing. There are no half-built features to freeze — the MVP is **unbuilt**,
not overbuilt. Current state is a scaffold: workspace config, API config, and
e2e test harness, with three empty source files.

### Parking lot

From the spec's own non-goals and future directions:

- Posts, comments, likes, news feed
- Media uploads
- Notifications (in-app and web push)
- Group chats
- React Native mobile app
- Typing indicators, read receipts (chat stretch goals)
- AI chat summaries (planned; the reason messages are stored in plaintext)
- End-to-end encryption (consciously deferred 2026-07-23 — incompatible with
  server-side AI reading messages)
- Swapping Caddy for nginx as an ops exercise

## Triage decision and reasoning

**Adopt, no trim.**

Verified on disk 2026-07-24:

- Git history has 4 commits, all documentation (spec + Plan 1). **No code is
  committed.** Everything under `apps/` is untracked.
- `apps/api/` has real config (`package.json`, `tsconfig.json`,
  `nest-cli.json`, `eslint.config.mjs`) and a real e2e test harness
  (`test/create-app.ts`, `test/health.e2e-spec.ts`, `test/jest-e2e.json`,
  `test/setup-env.ts`).
- `src/main.ts`, `src/app.module.ts`, `src/health/health.controller.ts` exist
  but are **0 bytes**.
- The app does not run. `bun run test:e2e` fails: cannot resolve
  `../src/app.module`.

Why adopt rather than trim or rebuild:

- Nothing to trim. Trimming is for repos with more half-built features than
  working ones; here there are zero of both.
- Rebuild is not warranted. The app "not running" is because it is unwritten,
  not because it is broken. The stack (NestJS / Postgres / Prisma / Next.js /
  Docker) is mainstream and well-documented — learning on it teaches
  transferable things.
- The spec and Plan 1 are genuinely good assets. They stay.

The one real gap this adoption fixes: understanding. The scaffold was typed
from a plan without the "why" landing. So this project adopts *forward* —
future sections build new features, and each one reclaims a piece of the
scaffold that feature depends on.

## Where I paused

Plan 1 (`docs/superpowers/plans/2026-07-23-01-api-foundation-and-auth.md`),
Task 1, Step 6: create the contents of `src/main.ts`, `src/app.module.ts`, and
`src/health/health.controller.ts`, then run `bun run test:e2e` expecting a pass.

Environment: bun installed. Docker installed but the daemon must be started
before Plan 1 Task 2. Repo is public at github.com/sarthakpal16/social_messaging_app.
