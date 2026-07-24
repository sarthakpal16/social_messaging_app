# Plan 1: API Foundation & Auth — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up the monorepo and a tested NestJS API with full auth: signup, login with JWT cookies, a global route guard, `GET /users/me`, and refresh-token rotation.

**Architecture:** npm-workspaces monorepo (`apps/api` now, `apps/web` in a later plan). The API is a pure JSON NestJS app backed by Postgres via Prisma. Auth issues short-lived access JWTs and longer-lived refresh JWTs, both in httpOnly cookies; a global guard protects everything not marked `@Public()`. Refresh tokens are stateless (no server-side revocation) — a conscious v1 trade-off consistent with the spec's data model.

**Tech Stack:** NestJS 11, Prisma 6 + PostgreSQL 16 (Docker), Passport JWT, bcryptjs, Jest + Supertest, TypeScript 5, Bun as package manager.

**Plan sequence:** This is Plan 1 of 5 (2: friends, 3: chat, 4: frontend, 5: deployment). Spec: `docs/superpowers/specs/2026-07-23-social-platform-design.md`.

## Global Constraints

- Package manager is **Bun** (`bun install`, `bunx`); scripts still run through Node — Bun is not the runtime.
- API listens on port **3001**; the future web app origin is `http://localhost:3000` (CORS with credentials).
- All non-auth routes require a valid access token; auth routes and `/health` are `@Public()`.
- Tokens live in **httpOnly cookies**: `access_token` (15 min), `refresh_token` (7 days, path `/auth/refresh`).
- Error codes per spec: 400 validation, 401 unauthenticated, 409 duplicates.
- Passwords hashed with bcrypt (via `bcryptjs` — pure JS, no native build headaches on the ARM deploy target).
- Emails are stored lowercased.
- Local Postgres runs via `docker-compose.dev.yml`; dev DB `social_dev`, e2e DB `social_test`, both user/pass `social`/`social` on port 5432.
- Run all `bun`/`bunx`/test commands from `apps/api/` unless a step says otherwise.
- Commit style: conventional prefixes (`feat:`, `test:`, `chore:`).

---

### Task 1: Monorepo scaffold + NestJS API with /health

**Files:**
- Create: `package.json` (repo root)
- Create: `.gitignore` (repo root)
- Create: `apps/api/package.json`
- Create: `apps/api/tsconfig.json`
- Create: `apps/api/nest-cli.json`
- Create: `apps/api/eslint.config.mjs`
- Create: `apps/api/src/main.ts`
- Create: `apps/api/src/app.module.ts`
- Create: `apps/api/src/health/health.controller.ts`
- Create: `apps/api/test/jest-e2e.json`
- Create: `apps/api/test/create-app.ts`
- Test: `apps/api/test/health.e2e-spec.ts`

**Interfaces:**
- Consumes: nothing (first task).
- Produces: `AppModule` (root Nest module all later tasks add imports to); `createTestApp(): Promise<INestApplication>` test helper (`test/create-app.ts`) used by every later e2e test; `GET /health` → `200 {"status":"ok"}`.

- [ ] **Step 1: Create the repo-root workspace files**

`package.json` (root):

```json
{
  "name": "social_messaging_app",
  "private": true,
  "workspaces": ["apps/*"]
}
```

`.gitignore` (root):

```
node_modules/
dist/
coverage/
.next/
.env
*.tsbuildinfo
```

- [ ] **Step 2: Create the API package manifest and configs**

`apps/api/package.json`:

```json
{
  "name": "@social/api",
  "version": "0.0.1",
  "private": true,
  "scripts": {
    "build": "nest build",
    "start": "node dist/main.js",
    "start:dev": "nest start --watch",
    "lint": "eslint \"{src,test}/**/*.ts\"",
    "test": "jest",
    "test:e2e": "jest --config ./test/jest-e2e.json --runInBand"
  },
  "dependencies": {
    "@nestjs/common": "^11.0.0",
    "@nestjs/core": "^11.0.0",
    "@nestjs/platform-express": "^11.0.0",
    "class-transformer": "^0.5.1",
    "class-validator": "^0.14.1",
    "cookie-parser": "^1.4.7",
    "reflect-metadata": "^0.2.2",
    "rxjs": "^7.8.1"
  },
  "devDependencies": {
    "@eslint/js": "^9.18.0",
    "@nestjs/cli": "^11.0.0",
    "@nestjs/schematics": "^11.0.0",
    "@nestjs/testing": "^11.0.0",
    "@types/cookie-parser": "^1.4.8",
    "@types/express": "^5.0.0",
    "@types/jest": "^29.5.14",
    "@types/node": "^22.10.0",
    "@types/supertest": "^6.0.2",
    "eslint": "^9.18.0",
    "jest": "^29.7.0",
    "source-map-support": "^0.5.21",
    "supertest": "^7.0.0",
    "ts-jest": "^29.2.5",
    "ts-loader": "^9.5.1",
    "ts-node": "^10.9.2",
    "tsconfig-paths": "^4.2.0",
    "typescript": "^5.7.0",
    "typescript-eslint": "^8.20.0"
  },
  "jest": {
    "moduleFileExtensions": ["js", "json", "ts"],
    "rootDir": "src",
    "testRegex": ".*\\.spec\\.ts$",
    "transform": { "^.+\\.ts$": "ts-jest" },
    "testEnvironment": "node"
  }
}
```

`apps/api/tsconfig.json`:

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "declaration": true,
    "removeComments": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "target": "ES2023",
    "sourceMap": true,
    "outDir": "./dist",
    "baseUrl": "./",
    "incremental": true,
    "skipLibCheck": true,
    "strict": true,
    "strictPropertyInitialization": false
  },
  "exclude": ["node_modules", "dist"]
}
```

`apps/api/nest-cli.json`:

```json
{
  "$schema": "https://json.schemastore.org/nest-cli",
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": { "deleteOutDir": true }
}
```

`apps/api/eslint.config.mjs`:

```js
// @ts-check
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  { ignores: ['dist/**'] },
  eslint.configs.recommended,
  ...tseslint.configs.recommended,
);
```

- [ ] **Step 3: Install dependencies**

Run from the repo root:

```bash
bun install
```

Expected: completes without errors; creates root `bun.lock` and `node_modules/`.

- [ ] **Step 4: Write the failing e2e test for /health**

`apps/api/test/jest-e2e.json`:

```json
{
  "moduleFileExtensions": ["js", "json", "ts"],
  "rootDir": ".",
  "testEnvironment": "node",
  "testRegex": ".e2e-spec.ts$",
  "transform": { "^.+\\.ts$": "ts-jest" },
  "setupFiles": ["<rootDir>/setup-env.ts"]
}
```

`apps/api/test/setup-env.ts` (loads test env vars; the `.env.test` file arrives in Task 2 — missing file is fine):

```ts
import * as fs from 'fs';
import * as path from 'path';

const envFile = path.join(__dirname, '..', '.env.test');
if (fs.existsSync(envFile)) {
  for (const line of fs.readFileSync(envFile, 'utf8').split('\n')) {
    const match = line.match(/^([A-Z_]+)=(.*)$/);
    if (match) process.env[match[1]] = match[2];
  }
}
```

`apps/api/test/create-app.ts`:

```ts
import { Test } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import cookieParser from 'cookie-parser';
import { AppModule } from '../src/app.module';

export async function createTestApp(): Promise<INestApplication> {
  const moduleRef = await Test.createTestingModule({ imports: [AppModule] }).compile();
  const app = moduleRef.createNestApplication();
  app.use(cookieParser());
  app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));
  await app.init();
  return app;
}
```

`apps/api/test/health.e2e-spec.ts`:

```ts
import { INestApplication } from '@nestjs/common';
import request from 'supertest';
import { createTestApp } from './create-app';

describe('Health (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    app = await createTestApp();
  });

  afterAll(async () => {
    await app.close();
  });

  it('GET /health returns ok', () => {
    return request(app.getHttpServer())
      .get('/health')
      .expect(200)
      .expect({ status: 'ok' });
  });
});
```

- [ ] **Step 5: Run the test to verify it fails**

Run from `apps/api/`:

```bash
bun run test:e2e
```

Expected: FAIL — cannot find module `../src/app.module`.

- [ ] **Step 6: Write the app bootstrap, module, and health controller**

`apps/api/src/main.ts`:

```ts
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import cookieParser from 'cookie-parser';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.use(cookieParser());
  app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));
  app.enableCors({
    origin: process.env.WEB_ORIGIN ?? 'http://localhost:3000',
    credentials: true,
  });
  await app.listen(process.env.PORT ?? 3001);
}
void bootstrap();
```

`apps/api/src/app.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { HealthController } from './health/health.controller';

@Module({
  controllers: [HealthController],
})
export class AppModule {}
```

`apps/api/src/health/health.controller.ts`:

```ts
import { Controller, Get } from '@nestjs/common';

@Controller('health')
export class HealthController {
  @Get()
  check() {
    return { status: 'ok' };
  }
}
```

- [ ] **Step 7: Run the test to verify it passes**

Run from `apps/api/`:

```bash
bun run test:e2e
```

Expected: PASS (1 test).

- [ ] **Step 8: Verify lint and dev server**

Run from `apps/api/`:

```bash
bun run lint
```

Expected: no errors.

```bash
bun run start:dev
```

Expected: logs `Nest application successfully started`; `curl http://localhost:3001/health` returns `{"status":"ok"}`. Stop the server (Ctrl-C).

- [ ] **Step 9: Commit**

```bash
git add package.json .gitignore bun.lock apps/api
git commit -m "feat: scaffold monorepo and NestJS API with health endpoint"
```

---

### Task 2: Local Postgres, Prisma, and the User model

**Files:**
- Create: `docker-compose.dev.yml` (repo root)
- Create: `docker/postgres-init.sql` (repo root)
- Create: `apps/api/prisma/schema.prisma`
- Create: `apps/api/.env` (gitignored) and `apps/api/.env.example`
- Create: `apps/api/.env.test`
- Create: `apps/api/src/prisma/prisma.module.ts`
- Create: `apps/api/src/prisma/prisma.service.ts`
- Modify: `apps/api/package.json` (add Prisma deps + `pretest:e2e` script)
- Modify: `apps/api/src/app.module.ts` (import PrismaModule)
- Test: `apps/api/test/prisma.e2e-spec.ts`

**Interfaces:**
- Consumes: `AppModule`, `createTestApp()` from Task 1.
- Produces: global `PrismaService` (extends `PrismaClient`; inject anywhere, no import needed thanks to `@Global()`); Prisma `User` model (`id: string cuid`, `email: string unique`, `passwordHash: string`, `displayName: string`, `avatarUrl?: string`, `bio?: string`, `createdAt: DateTime`); env vars `DATABASE_URL`, `PORT`, `WEB_ORIGIN`.

- [ ] **Step 1: Create the dev database stack**

`docker-compose.dev.yml` (repo root):

```yaml
services:
  postgres:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: social
      POSTGRES_PASSWORD: social
      POSTGRES_DB: social_dev
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./docker/postgres-init.sql:/docker-entrypoint-initdb.d/init.sql

volumes:
  pgdata:
```

`docker/postgres-init.sql`:

```sql
CREATE DATABASE social_test;
```

Start it (repo root):

```bash
docker compose -f docker-compose.dev.yml up -d
```

Expected: `postgres` container running; `docker compose -f docker-compose.dev.yml exec postgres psql -U social -l` lists `social_dev` and `social_test`.

- [ ] **Step 2: Add Prisma and env files**

Run from `apps/api/`:

```bash
bun add @prisma/client@^6.2.0 && bun add -d prisma@^6.2.0
```

`apps/api/prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id           String   @id @default(cuid())
  email        String   @unique
  passwordHash String
  displayName  String
  avatarUrl    String?
  bio          String?
  createdAt    DateTime @default(now())
}
```

`apps/api/.env` (gitignored) and `apps/api/.env.example` (identical content for now):

```
DATABASE_URL=postgresql://social:social@localhost:5432/social_dev
PORT=3001
WEB_ORIGIN=http://localhost:3000
```

`apps/api/.env.test` (committed; test-only values):

```
DATABASE_URL=postgresql://social:social@localhost:5432/social_test
```

In `apps/api/package.json` scripts, add:

```json
"pretest:e2e": "DATABASE_URL=postgresql://social:social@localhost:5432/social_test prisma migrate deploy",
```

- [ ] **Step 3: Create and run the first migration**

Run from `apps/api/`:

```bash
bunx prisma migrate dev --name init-user
```

Expected: creates `prisma/migrations/<timestamp>_init_user/migration.sql`, applies it to `social_dev`, and generates the Prisma client.

- [ ] **Step 4: Write the failing e2e test for PrismaService**

`apps/api/test/prisma.e2e-spec.ts`:

```ts
import { INestApplication } from '@nestjs/common';
import { createTestApp } from './create-app';
import { PrismaService } from '../src/prisma/prisma.service';

describe('Prisma (e2e)', () => {
  let app: INestApplication;
  let prisma: PrismaService;

  beforeAll(async () => {
    app = await createTestApp();
    prisma = app.get(PrismaService);
  });

  beforeEach(async () => {
    await prisma.user.deleteMany();
  });

  afterAll(async () => {
    await app.close();
  });

  it('creates and reads a User', async () => {
    await prisma.user.create({
      data: {
        email: 'a@example.com',
        passwordHash: 'x',
        displayName: 'A',
      },
    });
    const found = await prisma.user.findUnique({ where: { email: 'a@example.com' } });
    expect(found?.displayName).toBe('A');
  });
});
```

- [ ] **Step 5: Run the test to verify it fails**

Run from `apps/api/`:

```bash
bun run test:e2e
```

Expected: FAIL — cannot find module `../src/prisma/prisma.service`.

- [ ] **Step 6: Implement PrismaService and PrismaModule**

`apps/api/src/prisma/prisma.service.ts`:

```ts
import { Injectable, OnModuleDestroy, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

`apps/api/src/prisma/prisma.module.ts`:

```ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global()
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

`apps/api/src/app.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { HealthController } from './health/health.controller';
import { PrismaModule } from './prisma/prisma.module';

@Module({
  imports: [PrismaModule],
  controllers: [HealthController],
})
export class AppModule {}
```

- [ ] **Step 7: Run the tests to verify they pass**

Run from `apps/api/`:

```bash
bun run test:e2e
```

Expected: PASS (health + prisma suites; the pretest hook migrates `social_test` first).

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "feat: add Postgres via Docker, Prisma, and User model"
```

---

### Task 3: Signup endpoint

**Files:**
- Create: `apps/api/src/auth/auth.module.ts`
- Create: `apps/api/src/auth/auth.controller.ts`
- Create: `apps/api/src/auth/auth.service.ts`
- Create: `apps/api/src/auth/dto/signup.dto.ts`
- Modify: `apps/api/package.json` (add bcryptjs)
- Modify: `apps/api/src/app.module.ts` (import AuthModule)
- Test: `apps/api/src/auth/auth.service.spec.ts`
- Test: `apps/api/test/auth.e2e-spec.ts`

**Interfaces:**
- Consumes: `PrismaService` from Task 2.
- Produces: `AuthService.signup(dto: SignupDto): Promise<{ id: string; email: string; displayName: string; createdAt: Date }>`; `POST /auth/signup` → 201 with that shape, 400 invalid body, 409 duplicate email; `SignupDto { email: string; password: string; displayName: string }`.

- [ ] **Step 1: Add bcryptjs**

Run from `apps/api/`:

```bash
bun add bcryptjs@^3.0.2
```

- [ ] **Step 2: Write the failing unit test for AuthService.signup**

`apps/api/src/auth/auth.service.spec.ts`:

```ts
import { ConflictException } from '@nestjs/common';
import { Test } from '@nestjs/testing';
import { Prisma } from '@prisma/client';
import * as bcrypt from 'bcryptjs';
import { PrismaService } from '../prisma/prisma.service';
import { AuthService } from './auth.service';

describe('AuthService', () => {
  let service: AuthService;
  const prisma = {
    user: { create: jest.fn(), findUnique: jest.fn() },
  };

  beforeEach(async () => {
    jest.clearAllMocks();
    const moduleRef = await Test.createTestingModule({
      providers: [AuthService, { provide: PrismaService, useValue: prisma }],
    }).compile();
    service = moduleRef.get(AuthService);
  });

  describe('signup', () => {
    it('stores a bcrypt hash and lowercased email, never the raw password', async () => {
      prisma.user.create.mockImplementation(({ data }: { data: { email: string; passwordHash: string; displayName: string } }) =>
        Promise.resolve({ id: 'u1', email: data.email, displayName: data.displayName, createdAt: new Date() }),
      );

      await service.signup({ email: 'New@Example.com', password: 'hunter22', displayName: 'New' });

      const data = prisma.user.create.mock.calls[0][0].data;
      expect(data.email).toBe('new@example.com');
      expect(data.passwordHash).not.toBe('hunter22');
      expect(bcrypt.compareSync('hunter22', data.passwordHash)).toBe(true);
    });

    it('throws ConflictException on duplicate email', async () => {
      prisma.user.create.mockRejectedValue(
        new Prisma.PrismaClientKnownRequestError('duplicate', {
          code: 'P2002',
          clientVersion: 'test',
        }),
      );

      await expect(
        service.signup({ email: 'dup@example.com', password: 'hunter22', displayName: 'Dup' }),
      ).rejects.toThrow(ConflictException);
    });
  });
});
```

- [ ] **Step 3: Run the test to verify it fails**

Run from `apps/api/`:

```bash
bun run test -- auth.service
```

Expected: FAIL — cannot find module `./auth.service`.

- [ ] **Step 4: Implement DTO, service, controller, module**

`apps/api/src/auth/dto/signup.dto.ts`:

```ts
import { IsEmail, IsString, Length, MinLength } from 'class-validator';

export class SignupDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;

  @IsString()
  @Length(1, 50)
  displayName: string;
}
```

`apps/api/src/auth/auth.service.ts`:

```ts
import { ConflictException, Injectable } from '@nestjs/common';
import { Prisma } from '@prisma/client';
import * as bcrypt from 'bcryptjs';
import { PrismaService } from '../prisma/prisma.service';
import { SignupDto } from './dto/signup.dto';

@Injectable()
export class AuthService {
  constructor(private readonly prisma: PrismaService) {}

  async signup(dto: SignupDto) {
    const passwordHash = await bcrypt.hash(dto.password, 10);
    try {
      return await this.prisma.user.create({
        data: {
          email: dto.email.toLowerCase(),
          passwordHash,
          displayName: dto.displayName,
        },
        select: { id: true, email: true, displayName: true, createdAt: true },
      });
    } catch (e) {
      if (e instanceof Prisma.PrismaClientKnownRequestError && e.code === 'P2002') {
        throw new ConflictException('Email already registered');
      }
      throw e;
    }
  }
}
```

`apps/api/src/auth/auth.controller.ts`:

```ts
import { Body, Controller, Post } from '@nestjs/common';
import { AuthService } from './auth.service';
import { SignupDto } from './dto/signup.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Post('signup')
  signup(@Body() dto: SignupDto) {
    return this.authService.signup(dto);
  }
}
```

`apps/api/src/auth/auth.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';

@Module({
  controllers: [AuthController],
  providers: [AuthService],
})
export class AuthModule {}
```

`apps/api/src/app.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { AuthModule } from './auth/auth.module';
import { HealthController } from './health/health.controller';
import { PrismaModule } from './prisma/prisma.module';

@Module({
  imports: [PrismaModule, AuthModule],
  controllers: [HealthController],
})
export class AppModule {}
```

- [ ] **Step 5: Run the unit test to verify it passes**

Run from `apps/api/`:

```bash
bun run test -- auth.service
```

Expected: PASS (2 tests).

- [ ] **Step 6: Write the e2e test for POST /auth/signup**

`apps/api/test/auth.e2e-spec.ts`:

```ts
import { INestApplication } from '@nestjs/common';
import request from 'supertest';
import { createTestApp } from './create-app';
import { PrismaService } from '../src/prisma/prisma.service';

describe('Auth (e2e)', () => {
  let app: INestApplication;
  let prisma: PrismaService;

  beforeAll(async () => {
    app = await createTestApp();
    prisma = app.get(PrismaService);
  });

  beforeEach(async () => {
    await prisma.user.deleteMany();
  });

  afterAll(async () => {
    await app.close();
  });

  const signupBody = {
    email: 'alice@example.com',
    password: 'password123',
    displayName: 'Alice',
  };

  describe('POST /auth/signup', () => {
    it('creates a user and never returns the password hash', async () => {
      const res = await request(app.getHttpServer())
        .post('/auth/signup')
        .send(signupBody)
        .expect(201);

      expect(res.body.email).toBe('alice@example.com');
      expect(res.body.displayName).toBe('Alice');
      expect(res.body.id).toBeDefined();
      expect(res.body.passwordHash).toBeUndefined();
    });

    it('rejects a duplicate email with 409', async () => {
      await request(app.getHttpServer()).post('/auth/signup').send(signupBody).expect(201);
      await request(app.getHttpServer()).post('/auth/signup').send(signupBody).expect(409);
    });

    it('rejects an invalid body with 400', async () => {
      await request(app.getHttpServer())
        .post('/auth/signup')
        .send({ email: 'not-an-email', password: 'short', displayName: '' })
        .expect(400);
    });
  });
});
```

- [ ] **Step 7: Run the e2e tests to verify they pass**

Run from `apps/api/`:

```bash
bun run test:e2e
```

Expected: PASS (health, prisma, auth suites).

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "feat: add signup endpoint with bcrypt hashing and duplicate handling"
```

---

### Task 4: Login with JWT cookies

**Files:**
- Create: `apps/api/src/auth/dto/login.dto.ts`
- Modify: `apps/api/package.json` (add @nestjs/jwt, @nestjs/config)
- Modify: `apps/api/src/auth/auth.service.ts` (add login + issueTokens)
- Modify: `apps/api/src/auth/auth.controller.ts` (add login route + cookie helper)
- Modify: `apps/api/src/auth/auth.module.ts` (register JwtModule)
- Modify: `apps/api/src/app.module.ts` (ConfigModule)
- Modify: `apps/api/.env`, `apps/api/.env.example`, `apps/api/.env.test` (JWT secrets)
- Test: `apps/api/src/auth/auth.service.spec.ts` (extend)
- Test: `apps/api/test/auth.e2e-spec.ts` (extend)

**Interfaces:**
- Consumes: `AuthService`, `PrismaService`, e2e/unit test files from Task 3.
- Produces: `AuthService.login(dto: LoginDto): Promise<{ accessToken: string; refreshToken: string }>`; `AuthService.issueTokens(userId: string, email: string): { accessToken: string; refreshToken: string }`; `POST /auth/login` → 200 `{ ok: true }` + httpOnly cookies `access_token` and `refresh_token`; JWT payload shape `{ sub: userId, email }`; env vars `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`.

- [ ] **Step 1: Add packages and secrets**

Run from `apps/api/`:

```bash
bun add @nestjs/jwt@^11.0.0 @nestjs/config@^4.0.0
```

Append to `apps/api/.env` AND `apps/api/.env.example`:

```
JWT_ACCESS_SECRET=dev-access-secret-change-me
JWT_REFRESH_SECRET=dev-refresh-secret-change-me
```

Append to `apps/api/.env.test`:

```
JWT_ACCESS_SECRET=test-access-secret
JWT_REFRESH_SECRET=test-refresh-secret
```

- [ ] **Step 2: Write the failing unit tests for login**

Replace the `beforeEach` block in `apps/api/src/auth/auth.service.spec.ts` and add a `login` describe block. The full updated file:

```ts
import { ConflictException, UnauthorizedException } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { JwtService } from '@nestjs/jwt';
import { Test } from '@nestjs/testing';
import { Prisma } from '@prisma/client';
import * as bcrypt from 'bcryptjs';
import { PrismaService } from '../prisma/prisma.service';
import { AuthService } from './auth.service';

describe('AuthService', () => {
  let service: AuthService;
  const prisma = {
    user: { create: jest.fn(), findUnique: jest.fn() },
  };
  const jwt = { sign: jest.fn().mockReturnValue('signed-token'), verify: jest.fn() };
  const config = {
    getOrThrow: jest.fn((key: string) => `secret-for-${key}`),
  };

  beforeEach(async () => {
    jest.clearAllMocks();
    jwt.sign.mockReturnValue('signed-token');
    const moduleRef = await Test.createTestingModule({
      providers: [
        AuthService,
        { provide: PrismaService, useValue: prisma },
        { provide: JwtService, useValue: jwt },
        { provide: ConfigService, useValue: config },
      ],
    }).compile();
    service = moduleRef.get(AuthService);
  });

  describe('signup', () => {
    it('stores a bcrypt hash and lowercased email, never the raw password', async () => {
      prisma.user.create.mockImplementation(({ data }: { data: { email: string; passwordHash: string; displayName: string } }) =>
        Promise.resolve({ id: 'u1', email: data.email, displayName: data.displayName, createdAt: new Date() }),
      );

      await service.signup({ email: 'New@Example.com', password: 'hunter22', displayName: 'New' });

      const data = prisma.user.create.mock.calls[0][0].data;
      expect(data.email).toBe('new@example.com');
      expect(data.passwordHash).not.toBe('hunter22');
      expect(bcrypt.compareSync('hunter22', data.passwordHash)).toBe(true);
    });

    it('throws ConflictException on duplicate email', async () => {
      prisma.user.create.mockRejectedValue(
        new Prisma.PrismaClientKnownRequestError('duplicate', {
          code: 'P2002',
          clientVersion: 'test',
        }),
      );

      await expect(
        service.signup({ email: 'dup@example.com', password: 'hunter22', displayName: 'Dup' }),
      ).rejects.toThrow(ConflictException);
    });
  });

  describe('login', () => {
    const storedUser = {
      id: 'u1',
      email: 'alice@example.com',
      passwordHash: bcrypt.hashSync('password123', 10),
      displayName: 'Alice',
    };

    it('returns an access and refresh token for valid credentials', async () => {
      prisma.user.findUnique.mockResolvedValue(storedUser);

      const tokens = await service.login({ email: 'Alice@Example.com', password: 'password123' });

      expect(prisma.user.findUnique).toHaveBeenCalledWith({ where: { email: 'alice@example.com' } });
      expect(tokens).toEqual({ accessToken: 'signed-token', refreshToken: 'signed-token' });
      expect(jwt.sign).toHaveBeenCalledWith(
        { sub: 'u1', email: 'alice@example.com' },
        expect.objectContaining({ expiresIn: '15m' }),
      );
      expect(jwt.sign).toHaveBeenCalledWith(
        { sub: 'u1', email: 'alice@example.com' },
        expect.objectContaining({ expiresIn: '7d' }),
      );
    });

    it('throws UnauthorizedException for a wrong password', async () => {
      prisma.user.findUnique.mockResolvedValue(storedUser);

      await expect(
        service.login({ email: 'alice@example.com', password: 'wrong-password' }),
      ).rejects.toThrow(UnauthorizedException);
    });

    it('throws UnauthorizedException for an unknown email', async () => {
      prisma.user.findUnique.mockResolvedValue(null);

      await expect(
        service.login({ email: 'ghost@example.com', password: 'password123' }),
      ).rejects.toThrow(UnauthorizedException);
    });
  });
});
```

- [ ] **Step 3: Run the tests to verify the new ones fail**

Run from `apps/api/`:

```bash
bun run test -- auth.service
```

Expected: FAIL — `service.login is not a function` (signup tests still pass).

- [ ] **Step 4: Implement login**

`apps/api/src/auth/dto/login.dto.ts`:

```ts
import { IsEmail, IsString } from 'class-validator';

export class LoginDto {
  @IsEmail()
  email: string;

  @IsString()
  password: string;
}
```

`apps/api/src/auth/auth.service.ts` (full updated file):

```ts
import { ConflictException, Injectable, UnauthorizedException } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { JwtService } from '@nestjs/jwt';
import { Prisma } from '@prisma/client';
import * as bcrypt from 'bcryptjs';
import { PrismaService } from '../prisma/prisma.service';
import { LoginDto } from './dto/login.dto';
import { SignupDto } from './dto/signup.dto';

export interface TokenPair {
  accessToken: string;
  refreshToken: string;
}

@Injectable()
export class AuthService {
  constructor(
    private readonly prisma: PrismaService,
    private readonly jwt: JwtService,
    private readonly config: ConfigService,
  ) {}

  async signup(dto: SignupDto) {
    const passwordHash = await bcrypt.hash(dto.password, 10);
    try {
      return await this.prisma.user.create({
        data: {
          email: dto.email.toLowerCase(),
          passwordHash,
          displayName: dto.displayName,
        },
        select: { id: true, email: true, displayName: true, createdAt: true },
      });
    } catch (e) {
      if (e instanceof Prisma.PrismaClientKnownRequestError && e.code === 'P2002') {
        throw new ConflictException('Email already registered');
      }
      throw e;
    }
  }

  async login(dto: LoginDto): Promise<TokenPair> {
    const user = await this.prisma.user.findUnique({
      where: { email: dto.email.toLowerCase() },
    });
    if (!user || !(await bcrypt.compare(dto.password, user.passwordHash))) {
      throw new UnauthorizedException('Invalid credentials');
    }
    return this.issueTokens(user.id, user.email);
  }

  issueTokens(userId: string, email: string): TokenPair {
    const payload = { sub: userId, email };
    return {
      accessToken: this.jwt.sign(payload, {
        secret: this.config.getOrThrow<string>('JWT_ACCESS_SECRET'),
        expiresIn: '15m',
      }),
      refreshToken: this.jwt.sign(payload, {
        secret: this.config.getOrThrow<string>('JWT_REFRESH_SECRET'),
        expiresIn: '7d',
      }),
    };
  }
}
```

`apps/api/src/auth/auth.controller.ts` (full updated file):

```ts
import { Body, Controller, HttpCode, Post, Res } from '@nestjs/common';
import { Response } from 'express';
import { AuthService, TokenPair } from './auth.service';
import { LoginDto } from './dto/login.dto';
import { SignupDto } from './dto/signup.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Post('signup')
  signup(@Body() dto: SignupDto) {
    return this.authService.signup(dto);
  }

  @Post('login')
  @HttpCode(200)
  async login(@Body() dto: LoginDto, @Res({ passthrough: true }) res: Response) {
    const tokens = await this.authService.login(dto);
    this.setAuthCookies(res, tokens);
    return { ok: true };
  }

  private setAuthCookies(res: Response, tokens: TokenPair) {
    const secure = process.env.NODE_ENV === 'production';
    res.cookie('access_token', tokens.accessToken, {
      httpOnly: true,
      secure,
      sameSite: 'lax',
      maxAge: 15 * 60 * 1000,
    });
    res.cookie('refresh_token', tokens.refreshToken, {
      httpOnly: true,
      secure,
      sameSite: 'lax',
      path: '/auth/refresh',
      maxAge: 7 * 24 * 60 * 60 * 1000,
    });
  }
}
```

`apps/api/src/auth/auth.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';

@Module({
  imports: [JwtModule.register({})],
  controllers: [AuthController],
  providers: [AuthService],
})
export class AuthModule {}
```

`apps/api/src/app.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { AuthModule } from './auth/auth.module';
import { HealthController } from './health/health.controller';
import { PrismaModule } from './prisma/prisma.module';

@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true }), PrismaModule, AuthModule],
  controllers: [HealthController],
})
export class AppModule {}
```

- [ ] **Step 5: Run the unit tests to verify they pass**

Run from `apps/api/`:

```bash
bun run test -- auth.service
```

Expected: PASS (5 tests).

- [ ] **Step 6: Extend the e2e test with login cases**

Add inside the top-level `describe` in `apps/api/test/auth.e2e-spec.ts` (after the signup block):

```ts
  describe('POST /auth/login', () => {
    beforeEach(async () => {
      await request(app.getHttpServer()).post('/auth/signup').send(signupBody).expect(201);
    });

    it('sets httpOnly access and refresh cookies for valid credentials', async () => {
      const res = await request(app.getHttpServer())
        .post('/auth/login')
        .send({ email: signupBody.email, password: signupBody.password })
        .expect(200);

      const cookies = res.headers['set-cookie'] as unknown as string[];
      const accessCookie = cookies.find((c) => c.startsWith('access_token='));
      const refreshCookie = cookies.find((c) => c.startsWith('refresh_token='));
      expect(accessCookie).toContain('HttpOnly');
      expect(refreshCookie).toContain('HttpOnly');
      expect(refreshCookie).toContain('Path=/auth/refresh');
    });

    it('rejects a wrong password with 401', async () => {
      await request(app.getHttpServer())
        .post('/auth/login')
        .send({ email: signupBody.email, password: 'wrong-password' })
        .expect(401);
    });
  });
```

- [ ] **Step 7: Run the e2e tests to verify they pass**

Run from `apps/api/`:

```bash
bun run test:e2e
```

Expected: PASS (all suites).

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "feat: add login issuing JWT access/refresh tokens in httpOnly cookies"
```

---

### Task 5: Global JWT guard and GET /users/me

**Files:**
- Create: `apps/api/src/auth/jwt.strategy.ts`
- Create: `apps/api/src/auth/jwt-auth.guard.ts`
- Create: `apps/api/src/auth/public.decorator.ts`
- Create: `apps/api/src/auth/current-user.decorator.ts`
- Create: `apps/api/src/users/users.module.ts`
- Create: `apps/api/src/users/users.controller.ts`
- Create: `apps/api/src/users/users.service.ts`
- Modify: `apps/api/package.json` (add passport deps)
- Modify: `apps/api/src/auth/auth.module.ts` (provide JwtStrategy)
- Modify: `apps/api/src/auth/auth.controller.ts` (mark routes @Public)
- Modify: `apps/api/src/health/health.controller.ts` (mark @Public)
- Modify: `apps/api/src/app.module.ts` (global guard, UsersModule)
- Test: `apps/api/test/users.e2e-spec.ts`

**Interfaces:**
- Consumes: `AuthService.issueTokens`, cookie names, JWT payload `{ sub, email }` from Task 4.
- Produces: `@Public()` decorator (marks a route as unauthenticated — every later public route uses this); `@CurrentUser()` param decorator returning `{ userId: string; email: string }`; global `JwtAuthGuard` (accepts `access_token` cookie or `Authorization: Bearer`); `UsersService.getProfile(userId: string)` returning `{ id, email, displayName, avatarUrl, bio, createdAt }`; `GET /users/me` → 200 profile or 401.

- [ ] **Step 1: Add passport packages**

Run from `apps/api/`:

```bash
bun add @nestjs/passport@^11.0.0 passport@^0.7.0 passport-jwt@^4.0.1 && bun add -d @types/passport-jwt@^4.0.1
```

- [ ] **Step 2: Write the failing e2e test for /users/me**

`apps/api/test/users.e2e-spec.ts`:

```ts
import { INestApplication } from '@nestjs/common';
import request from 'supertest';
import { createTestApp } from './create-app';
import { PrismaService } from '../src/prisma/prisma.service';

describe('Users (e2e)', () => {
  let app: INestApplication;
  let prisma: PrismaService;

  beforeAll(async () => {
    app = await createTestApp();
    prisma = app.get(PrismaService);
  });

  beforeEach(async () => {
    await prisma.user.deleteMany();
  });

  afterAll(async () => {
    await app.close();
  });

  async function signupAndLogin(): Promise<string[]> {
    await request(app.getHttpServer())
      .post('/auth/signup')
      .send({ email: 'alice@example.com', password: 'password123', displayName: 'Alice' })
      .expect(201);
    const res = await request(app.getHttpServer())
      .post('/auth/login')
      .send({ email: 'alice@example.com', password: 'password123' })
      .expect(200);
    return res.headers['set-cookie'] as unknown as string[];
  }

  describe('GET /users/me', () => {
    it('returns 401 without a token', async () => {
      await request(app.getHttpServer()).get('/users/me').expect(401);
    });

    it('returns the profile of the logged-in user', async () => {
      const cookies = await signupAndLogin();
      const res = await request(app.getHttpServer())
        .get('/users/me')
        .set('Cookie', cookies)
        .expect(200);

      expect(res.body.email).toBe('alice@example.com');
      expect(res.body.displayName).toBe('Alice');
      expect(res.body.passwordHash).toBeUndefined();
    });

    it('still allows /health without a token (public route)', async () => {
      await request(app.getHttpServer()).get('/health').expect(200);
    });
  });
});
```

- [ ] **Step 3: Run the test to verify it fails**

Run from `apps/api/`:

```bash
bun run test:e2e
```

Expected: FAIL — `GET /users/me` returns 404 (route doesn't exist), not 401/200.

- [ ] **Step 4: Implement the strategy, guard, decorators, and users module**

`apps/api/src/auth/public.decorator.ts`:

```ts
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

`apps/api/src/auth/jwt.strategy.ts`:

```ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PassportStrategy } from '@nestjs/passport';
import { Request } from 'express';
import { ExtractJwt, Strategy } from 'passport-jwt';

const cookieExtractor = (req: Request): string | null =>
  (req?.cookies?.['access_token'] as string | undefined) ?? null;

export interface AuthenticatedUser {
  userId: string;
  email: string;
}

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromExtractors([
        cookieExtractor,
        ExtractJwt.fromAuthHeaderAsBearerToken(),
      ]),
      secretOrKey: config.getOrThrow<string>('JWT_ACCESS_SECRET'),
    });
  }

  validate(payload: { sub: string; email: string }): AuthenticatedUser {
    return { userId: payload.sub, email: payload.email };
  }
}
```

`apps/api/src/auth/jwt-auth.guard.ts`:

```ts
import { ExecutionContext, Injectable } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { AuthGuard } from '@nestjs/passport';
import { IS_PUBLIC_KEY } from './public.decorator';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private readonly reflector: Reflector) {
    super();
  }

  canActivate(context: ExecutionContext) {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (isPublic) return true;
    return super.canActivate(context);
  }
}
```

`apps/api/src/auth/current-user.decorator.ts`:

```ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';
import { AuthenticatedUser } from './jwt.strategy';

export const CurrentUser = createParamDecorator(
  (_data: unknown, ctx: ExecutionContext): AuthenticatedUser =>
    ctx.switchToHttp().getRequest().user,
);
```

`apps/api/src/users/users.service.ts`:

```ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class UsersService {
  constructor(private readonly prisma: PrismaService) {}

  async getProfile(userId: string) {
    const user = await this.prisma.user.findUnique({
      where: { id: userId },
      select: {
        id: true,
        email: true,
        displayName: true,
        avatarUrl: true,
        bio: true,
        createdAt: true,
      },
    });
    if (!user) throw new NotFoundException('User not found');
    return user;
  }
}
```

`apps/api/src/users/users.controller.ts`:

```ts
import { Controller, Get } from '@nestjs/common';
import { CurrentUser } from '../auth/current-user.decorator';
import { AuthenticatedUser } from '../auth/jwt.strategy';
import { UsersService } from './users.service';

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get('me')
  me(@CurrentUser() user: AuthenticatedUser) {
    return this.usersService.getProfile(user.userId);
  }
}
```

`apps/api/src/users/users.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

Update `apps/api/src/auth/auth.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { JwtStrategy } from './jwt.strategy';

@Module({
  imports: [JwtModule.register({})],
  controllers: [AuthController],
  providers: [AuthService, JwtStrategy],
})
export class AuthModule {}
```

Update `apps/api/src/app.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { APP_GUARD } from '@nestjs/core';
import { AuthModule } from './auth/auth.module';
import { JwtAuthGuard } from './auth/jwt-auth.guard';
import { HealthController } from './health/health.controller';
import { PrismaModule } from './prisma/prisma.module';
import { UsersModule } from './users/users.module';

@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true }), PrismaModule, AuthModule, UsersModule],
  controllers: [HealthController],
  providers: [{ provide: APP_GUARD, useClass: JwtAuthGuard }],
})
export class AppModule {}
```

Mark the existing public routes. In `apps/api/src/health/health.controller.ts`, add the decorator on the class:

```ts
import { Controller, Get } from '@nestjs/common';
import { Public } from '../auth/public.decorator';

@Public()
@Controller('health')
export class HealthController {
  @Get()
  check() {
    return { status: 'ok' };
  }
}
```

In `apps/api/src/auth/auth.controller.ts`, import `Public` and decorate both routes:

```ts
import { Public } from './public.decorator';
```

Add `@Public()` directly above `@Post('signup')` and above `@Post('login')`.

- [ ] **Step 5: Run all tests to verify they pass**

Run from `apps/api/`:

```bash
bun run test && bun run test:e2e
```

Expected: PASS — all unit and e2e suites, including the new users suite.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "feat: add global JWT guard, Public decorator, and GET /users/me"
```

---

### Task 6: Refresh rotation and logout

**Files:**
- Modify: `apps/api/src/auth/auth.service.ts` (add refresh)
- Modify: `apps/api/src/auth/auth.controller.ts` (add refresh + logout routes)
- Test: `apps/api/src/auth/auth.service.spec.ts` (extend)
- Test: `apps/api/test/auth.e2e-spec.ts` (extend)

**Interfaces:**
- Consumes: `AuthService.issueTokens`, `TokenPair`, cookie helper, `@Public()` from Tasks 4–5.
- Produces: `AuthService.refresh(refreshToken: string): TokenPair` (throws `UnauthorizedException` on invalid/expired token); `POST /auth/refresh` → 200 `{ ok: true }` + fresh cookies, 401 without/invalid cookie; `POST /auth/logout` → 200 `{ ok: true }` + cleared cookies.

- [ ] **Step 1: Write the failing unit tests for refresh**

Add to `apps/api/src/auth/auth.service.spec.ts`, after the `login` describe block:

```ts
  describe('refresh', () => {
    it('verifies with the refresh secret and issues a new token pair', () => {
      jwt.verify.mockReturnValue({ sub: 'u1', email: 'alice@example.com' });

      const tokens = service.refresh('some-refresh-token');

      expect(jwt.verify).toHaveBeenCalledWith('some-refresh-token', {
        secret: 'secret-for-JWT_REFRESH_SECRET',
      });
      expect(tokens).toEqual({ accessToken: 'signed-token', refreshToken: 'signed-token' });
    });

    it('throws UnauthorizedException when verification fails', () => {
      jwt.verify.mockImplementation(() => {
        throw new Error('jwt expired');
      });

      expect(() => service.refresh('bad-token')).toThrow(UnauthorizedException);
    });
  });
```

- [ ] **Step 2: Run the tests to verify the new ones fail**

Run from `apps/api/`:

```bash
bun run test -- auth.service
```

Expected: FAIL — `service.refresh is not a function`.

- [ ] **Step 3: Implement refresh and logout**

Add to `apps/api/src/auth/auth.service.ts` (inside the class, after `issueTokens`):

```ts
  refresh(refreshToken: string): TokenPair {
    try {
      const payload = this.jwt.verify<{ sub: string; email: string }>(refreshToken, {
        secret: this.config.getOrThrow<string>('JWT_REFRESH_SECRET'),
      });
      return this.issueTokens(payload.sub, payload.email);
    } catch {
      throw new UnauthorizedException('Invalid refresh token');
    }
  }
```

In `apps/api/src/auth/auth.controller.ts`, replace the first two import lines with:

```ts
import { Body, Controller, HttpCode, Post, Req, Res, UnauthorizedException } from '@nestjs/common';
import { Request, Response } from 'express';
```

Then add inside the class, after `login`:

```ts
  @Public()
  @Post('refresh')
  @HttpCode(200)
  refresh(@Req() req: Request, @Res({ passthrough: true }) res: Response) {
    const token = (req.cookies?.['refresh_token'] as string | undefined) ?? null;
    if (!token) throw new UnauthorizedException('Missing refresh token');
    const tokens = this.authService.refresh(token);
    this.setAuthCookies(res, tokens);
    return { ok: true };
  }

  @Public()
  @Post('logout')
  @HttpCode(200)
  logout(@Res({ passthrough: true }) res: Response) {
    res.clearCookie('access_token');
    res.clearCookie('refresh_token', { path: '/auth/refresh' });
    return { ok: true };
  }
```

- [ ] **Step 4: Run the unit tests to verify they pass**

Run from `apps/api/`:

```bash
bun run test -- auth.service
```

Expected: PASS (7 tests).

- [ ] **Step 5: Extend the e2e test with refresh and logout cases**

Add inside the top-level `describe` in `apps/api/test/auth.e2e-spec.ts`:

```ts
  describe('POST /auth/refresh and /auth/logout', () => {
    async function loginAndGetCookies(): Promise<string[]> {
      await request(app.getHttpServer()).post('/auth/signup').send(signupBody).expect(201);
      const res = await request(app.getHttpServer())
        .post('/auth/login')
        .send({ email: signupBody.email, password: signupBody.password })
        .expect(200);
      return res.headers['set-cookie'] as unknown as string[];
    }

    it('refresh with a valid cookie issues fresh cookies', async () => {
      const cookies = await loginAndGetCookies();
      const res = await request(app.getHttpServer())
        .post('/auth/refresh')
        .set('Cookie', cookies)
        .expect(200);

      const newCookies = res.headers['set-cookie'] as unknown as string[];
      expect(newCookies.some((c) => c.startsWith('access_token='))).toBe(true);
      expect(newCookies.some((c) => c.startsWith('refresh_token='))).toBe(true);
    });

    it('refresh without a cookie returns 401', async () => {
      await request(app.getHttpServer()).post('/auth/refresh').expect(401);
    });

    it('logout clears both cookies', async () => {
      const cookies = await loginAndGetCookies();
      const res = await request(app.getHttpServer())
        .post('/auth/logout')
        .set('Cookie', cookies)
        .expect(200);

      const cleared = res.headers['set-cookie'] as unknown as string[];
      expect(cleared.some((c) => c.startsWith('access_token=;'))).toBe(true);
      expect(cleared.some((c) => c.startsWith('refresh_token=;'))).toBe(true);
    });
  });
```

- [ ] **Step 6: Run everything to verify it all passes**

Run from `apps/api/`:

```bash
bun run lint && bun run test && bun run test:e2e
```

Expected: PASS across the board — lint clean, all unit suites, all e2e suites.

- [ ] **Step 7: Commit**

```bash
git add -A
git commit -m "feat: add refresh-token rotation and logout"
```
