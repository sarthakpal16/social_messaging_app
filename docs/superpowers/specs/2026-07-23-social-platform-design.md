# Social Platform v1 — Design

**Date:** 2026-07-23
**Status:** Draft for review

## Overview

A social platform, built as a learning and portfolio project. Version 1 is a
messenger with a friend system: users sign up, find and befriend other users,
and chat with friends in real time. Posts, feeds, and other Facebook-style
features are deliberately deferred to later versions.

**Author's goals:** learn backend development (auth, databases, APIs,
WebSockets) and real-world deployment (Docker, CI/CD), and produce a
portfolio piece using an in-demand stack.

## Goals (v1)

- User signup, login, and session management
- User search, friend requests (send / accept / decline), friends list
- Real-time one-to-one chat between friends, with persistent history
- Web app installable as a PWA
- Deployed to a public URL on free-tier infrastructure, with an automated
  test-and-deploy pipeline (see Deployment & CI/CD)

## Non-goals (v1)

- Posts, comments, likes, news feed
- Media uploads
- Notifications (in-app or push)
- Group chats
- Native mobile app (React Native planned after the API stabilizes)
- End-to-end encryption (see Future Directions)

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Backend | NestJS (Node.js, TypeScript) | Structured framework that teaches architecture; best-in-class WebSocket story for chat |
| Database | PostgreSQL via Prisma | Social graph is relational; Prisma gives type-safe queries and easy migrations |
| Real-time | Socket.IO (NestJS gateway) | Rooms, reconnection handling, broad client support |
| Auth | JWT (access + refresh) with Passport.js | Same tokens will serve web, WebSocket, and future mobile clients |
| Frontend | Next.js (React, TypeScript) | Separate SPA-style client consuming the API |
| PWA | Web-app manifest + Serwist service worker | Installable on phones, offline app shell |
| Tooling | npm workspaces monorepo; Bun as package manager | One repo, two apps; fast installs |
| Hosting | Oracle Cloud Always Free VM (ARM Ampere A1) | Genuinely free forever; a full Linux box teaches real ops |
| Containers | Docker Compose | Whole stack described in one file; industry standard |
| Reverse proxy | Caddy | Automatic HTTPS via Let's Encrypt; minimal config (swapping to nginx is a future exercise) |
| CI/CD | GitHub Actions + GitHub Container Registry | Free unlimited minutes and image hosting for public repos |

## Architecture

```
social_messaging_app/
├── apps/
│   ├── api/    → NestJS backend (REST + WebSocket gateway)
│   └── web/    → Next.js frontend (PWA-enabled)
└── package.json  (npm workspaces)
```

- The backend is a pure JSON API; it never renders HTML.
- The web app uses REST for normal operations and one authenticated
  Socket.IO connection for chat.
- Single API server, no Redis, no queues, no microservices in v1. At
  portfolio scale a single process handles everything; introducing that
  infrastructure later is a deliberate future exercise.

### Backend modules (NestJS)

- **AuthModule** — signup, login, token refresh, guards
- **UsersModule** — profile read/update, user search
- **FriendsModule** — friend requests, friendships, friends list
- **ChatModule** — conversations, messages, WebSocket gateway

Each module owns its controllers/gateway, services, and DTOs. Modules
communicate through exported services, not by reaching into each other's
internals.

## Data model

Five tables (Prisma models):

- **User** — id, email (unique), passwordHash, displayName, avatarUrl?, bio?, createdAt
- **FriendRequest** — id, senderId, receiverId, status (PENDING / ACCEPTED / DECLINED), createdAt; unique on (senderId, receiverId)
- **Friendship** — id, userAId, userBId, createdAt; created when a request is accepted; stored once per pair (canonical ordering userAId < userBId)
- **Conversation** — id, userAId, userBId, createdAt; one per friend pair, created lazily on first message
- **Message** — id, conversationId, senderId, content (text), createdAt, readAt?

Rules:

- A conversation can only exist between users with an accepted friendship.
- Message content is stored in plaintext (see Future Directions on AI and E2EE).

## Feature behavior

### Auth

- Signup with email + password (bcrypt hash), login returns short-lived
  access token + refresh token in httpOnly cookies.
- Refresh endpoint rotates tokens. Route guards protect all non-auth routes.
- The WebSocket connection authenticates with the same access token at
  connection time.

### Friends

- Search users by display name (simple `ILIKE` match, paginated).
- Send friend request; receiver can accept or decline. Accepting sets the
  request status to ACCEPTED and creates a Friendship. Duplicate and
  reverse-direction requests are rejected.
- Friends list shows accepted friends; unfriending removes the Friendship.
  An existing conversation and its history are retained but become read-only
  until the users are friends again.

### Chat

- Chat is only available between friends.
- Sending a message: persist to Postgres first, then broadcast to the
  conversation's Socket.IO room. History survives refresh; offline
  recipients see messages on next load.
- Conversation list shows friends with existing conversations, most recent
  first, with unread counts derived from `readAt`.
- Stretch goals (only after basics work): typing indicators, read receipts.

## PWA

- Web-app manifest (name, icons, theme color) → installable to home screen.
- Serwist service worker caches the app shell for offline startup.
- Web push notifications are explicitly out of scope for v1.

## Error handling

- API errors use consistent JSON problem responses with proper status codes
  (400 validation, 401 unauthenticated, 403 not-your-resource / not friends,
  404 missing, 409 duplicates such as repeated friend requests).
- Validation via DTOs + class-validator at the controller boundary.
- Socket errors are emitted back to the sender as an error event; the client
  retries or surfaces the failure.

## Testing

- Jest unit tests for service logic: friend-request state transitions, the
  friends-only chat rule, auth token flows.
- Supertest e2e tests for the critical path:
  signup → login → search → friend request → accept → send message → history.
- WebSocket gateway covered by an e2e test using a Socket.IO test client.
- Frontend testing kept light in v1.

## Deployment & CI/CD

### Hosting

- **Oracle Cloud Always Free ARM VM** (Ampere A1, up to 4 OCPUs / 24 GB
  RAM). Free-tier accounts have no billing relationship: the card is used
  only for a one-time verification hold, and charges are impossible unless
  the account is explicitly upgraded to Pay As You Go — which we never do.
- Signup caveat: popular regions often report "out of capacity"; retry or
  choose a less busy home region. Fallback if Oracle won't cooperate:
  GCP always-free e2-micro (1 GB RAM — workable but tight).
- The VM is **ARM64**, so CI builds `linux/arm64` images with
  `docker buildx`.
- Cost guardrails: never upgrade the account tier, create only resources
  labeled "Always Free", set a budget alert at the minimum threshold.

### What runs on the VM

One Docker Compose stack, four containers:

- **caddy** — reverse proxy; automatic HTTPS (Let's Encrypt). Routes the
  web domain to `web` and an `api.` subdomain to `api`; proxies WebSocket
  upgrades for Socket.IO.
- **web** — Next.js standalone build
- **api** — NestJS; runs `prisma migrate deploy` on startup so schema
  migrations apply automatically on each deploy
- **postgres** — data on a named Docker volume

Domain: a free DuckDNS subdomain (or a personally owned domain later);
required for HTTPS certificates.

### Backups

Nightly `pg_dump` via cron on the VM to a local backups directory,
optionally synced to Cloudflare R2 free tier (10 GB) for an off-box copy.

### Pipeline (GitHub Actions)

- **On every pull request:** lint → unit tests → e2e tests against a
  throwaway Postgres service container → build both apps. Branch
  protection blocks merging on failure.
- **On merge to main:** re-run tests → build `linux/arm64` images with
  buildx → push to GitHub Container Registry → SSH into the VM →
  `docker compose pull && docker compose up -d` → smoke-check the live
  health endpoint.
- Deploy credentials (SSH private key, host) live in GitHub repo secrets.

## Future directions (recorded decisions)

- **AI features (planned):** LLM-powered chat summaries and other assistant
  features. This requires the server to read message content, which is why
  messages are stored in plaintext.
- **E2EE (considered, deferred indefinitely):** end-to-end encryption is
  fundamentally incompatible with server-side AI reading messages. If E2EE
  is ever adopted, AI features must move client-side. This trade-off was
  made consciously on 2026-07-23.
- **v2 candidates:** posts/comments/likes/feed, media uploads, notifications,
  group chat, React Native mobile app, swapping Caddy for nginx as an ops
  exercise.
