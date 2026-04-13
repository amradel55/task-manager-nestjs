# CLAUDE.md — Task Manager NestJS

This file provides AI assistants with the context needed to understand, navigate, and contribute to this codebase effectively.

---

## Project Overview

A RESTful task management API built with **NestJS** and **TypeORM** backed by **MySQL**. It supports multi-user workflows where tasks are organized into stages (e.g. todo, in progress, done) and pipelines (e.g. sprint columns). Authentication is handled via JWT + Passport.

**Stack:**
- Framework: NestJS 8 (Express platform)
- ORM: TypeORM 0.2.x with MySQL 8
- Auth: Passport.js — local strategy (login) + JWT strategy (protected routes)
- Password hashing: bcrypt
- Port: `8000`
- Global API prefix: `/api`

---

## Repository Layout

```
task-manager-nestjs/
├── src/
│   ├── app.module.ts          # Root module — wires all feature modules
│   ├── app.controller.ts      # Hosts POST /api/login
│   ├── main.ts                # Bootstrap: global prefix, CORS, port 8000
│   │
│   ├── auth/                  # JWT + Passport auth
│   │   ├── auth.module.ts
│   │   ├── auth.service.ts    # login() → returns { access_token, user }
│   │   ├── constants.ts       # JWT secret (hardcoded — see Known Issues)
│   │   ├── jwt-auth.guard.ts  # Guard used on all protected routes
│   │   ├── jwt.strategy.ts    # Validates Bearer tokens
│   │   ├── local-auth.guard.ts
│   │   └── local.strategy.ts  # Validates username+password on login
│   │
│   ├── users/                 # User entity, CRUD, password handling
│   ├── tasks/                 # Task entity and CRUD
│   ├── workflows/             # Workflow entity + stage management
│   ├── pipline/               # Pipeline entity (note: intentional typo in folder/class names)
│   ├── statges/               # Stage entity (note: intentional typo in folder/class names)
│   │
│   ├── db/
│   │   └── migrations/
│   │       └── 1646496940299-schemaMigration.ts   # Only migration; creates all 5 tables + seeds
│   └── seeds/
│       └── CreateUsers.ts
│
├── test/
│   ├── app.e2e-spec.ts        # Single e2e test (GET /)
│   └── jest-e2e.json
│
├── ormconfig.ts               # TypeORM config (MySQL, migrations path)
├── docker-compose.yml         # api + mysql services
├── Dockerfile                 # Node 17.3, exposes 8000
├── nest-cli.json
├── tsconfig.json / tsconfig.build.json
└── .eslintrc.js / .prettierrc
```

---

## Module Breakdown

### AppModule (`src/app.module.ts`)
Root module. Imports TypeORM (via `ormconfig.ts`) and all six feature modules: `UsersModule`, `AuthModule`, `TasksModule`, `WorkflowsModule`, `PiplineModule`, `StatgesModule`.

### AuthModule (`src/auth/`)
- `LocalStrategy` — used on `POST /api/login`; calls `UsersService.findUserWithPass()` and compares bcrypt hash
- `JwtStrategy` — validates Bearer token; injects `{ userId, username }` into request
- `AuthService.login()` — issues a signed JWT (1h expiry) and returns user info

### UsersModule (`src/users/`)
- `UsersService.findUserWithPass()` — uses QueryBuilder to explicitly select the password column (it is hidden by default with `select: false`)
- Password is hashed with `bcrypt.hash()` inside `UsersController.register()` before saving
- Supports finding users by workflow, by pipeline (with tasks joined), or by ID

### TasksModule (`src/tasks/`)
- Tasks belong to a `User`, a `Statge`, and a `Pipline`
- `color` and `description` are free-form strings; `date` is auto-set via `@CreateDateColumn`
- Update is a partial update — only provided fields are overwritten

### WorkflowsModule (`src/workflows/`)
- A Workflow owns Users, Stages, and Pipelines
- `updateStatges()` creates a new Stage and associates it with an existing Workflow

### PiplineModule (`src/pipline/`)
- Pipelines belong to a Workflow
- Queried by `workflow_id`

### StatgesModule (`src/statges/`)
- Stages belong to a Workflow
- Used to represent task status columns (e.g. todo, in progress, test, done)

---

## Naming Conventions (Important)

The codebase uses two persistent typos that are **intentional at this point** — all references (entities, tables, modules, routes) are consistent with these spellings. Do not rename them without a coordinated migration.

| Intended name | Actual name used in code |
|---|---|
| Pipeline | `Pipline` (class, folder, table, routes) |
| Stages | `Statge` / `Statges` (class, folder, table, routes) |

When adding code related to pipelines or stages, use the existing spelling to stay consistent.

---

## API Endpoints

All routes are prefixed with `/api`.

### Authentication
| Method | Path | Guard | Description |
|--------|------|-------|-------------|
| POST | `/api/login` | LocalAuthGuard | Returns `{ access_token, user }` |

### Users (`/api/users`)
| Method | Path | Guard | Description |
|--------|------|-------|-------------|
| POST | `/api/users/register` | None | Register new user (hashes password) |
| GET | `/api/users/:id` | JWT | Get user by ID |
| GET | `/api/users/workflow/:workflow_id` | JWT | All users in a workflow |
| GET | `/api/users/pipeline/:pipeline_id` | JWT | Users with tasks in a pipeline |

### Tasks (`/api/tasks`)
| Method | Path | Guard | Body fields |
|--------|------|-------|-------------|
| POST | `/api/tasks/create` | JWT | `title, pipeline, description, color, statge, user` |
| PATCH | `/api/tasks/:id` | JWT | `title, description, color, statge, user` |
| DELETE | `/api/tasks/:id` | JWT | — |

### Workflows (`/api/workflows`)
| Method | Path | Guard | Body fields |
|--------|------|-------|-------------|
| POST | `/api/workflows/create` | None | `name, users, statges` |
| GET | `/api/workflows/:id` | JWT | — |
| PATCH | `/api/workflows/addStatge/:id` | JWT | `statge` |

### Pipelines (`/api/pipline`)
| Method | Path | Guard | Body fields |
|--------|------|-------|-------------|
| POST | `/api/pipline/create` | JWT | `name, workflow_id` |
| GET | `/api/pipline/:workflow_id` | JWT | — |
| DELETE | `/api/pipline/:id` | JWT | — |

### Stages (`/api/statges`)
| Method | Path | Guard | Description |
|--------|------|-------|-------------|
| GET | `/api/statges/:workflow_id` | JWT | Get stages for a workflow |
| DELETE | `/api/statges/:id` | JWT | Delete a stage |

---

## Data Model

```
Workflow
  ├── has many Users
  ├── has many Statges (stages)
  └── has many Piplines (pipelines)

Task
  ├── belongs to User
  ├── belongs to Statge
  └── belongs to Pipline
```

**Entities:**
- `User`: `id, name, user_name (unique), password (select:false), workflow`
- `Workflow`: `id, name`
- `Task`: `id, name, date (auto), description, color, statge, user, pipeline`
- `Statge`: `id, name, workflow, tasks[]`
- `Pipline`: `id, name, workflow, tasks[]`

---

## Database

- **Engine:** MySQL 8
- **Database name:** `taskManager_db`
- **ORM:** TypeORM 0.2.x (legacy API — uses `findOne(id)` not `findOneBy({ id })`)
- **Synchronize:** disabled — always use migrations
- **Migrations path:** `dist/src/db/migrations/*.js` (compiled output)
- **Migration CLI:** `src/db/migrations/` (source)

### Running Migrations

```bash
npm run migration:run       # Build + run all pending migrations
npm run migration:generate -- -n MigrationName  # Generate a new migration
```

The single existing migration (`1646496940299-schemaMigration.ts`) creates all tables and seeds a default workflow, user, stages, and pipeline.

### Database Seeding

```bash
npm run seed:run
```

Uses `typeorm-seeding` and the `faker` library. Seed files live in `src/seeds/`.

---

## Development Workflows

### Local Setup (without Docker)

1. Ensure MySQL is running at `127.0.0.1:3306` with user `root` / password `password`
2. Create database: `CREATE DATABASE taskManager_db;`
3. Install dependencies: `npm install`
4. Run migrations: `npm run migration:run`
5. Start dev server: `npm run start:dev`

Server listens on `http://localhost:8000`. All routes are under `/api`.

### Local Setup (with Docker)

```bash
docker-compose up --build
```

Note: The `docker-compose.yml` has two known bugs — the key `enviroment` is misspelled (should be `environment`) and the MySQL `MYSQL_ROOT_PASSWORD` variable is missing. Fix these if using Docker in CI.

### Available Scripts

| Script | Purpose |
|--------|---------|
| `npm run start:dev` | Dev server with file watch |
| `npm run start:prod` | Run compiled dist |
| `npm run build` | Compile TypeScript |
| `npm run lint` | ESLint with autofix |
| `npm run format` | Prettier |
| `npm run test` | Unit tests (Jest) |
| `npm run test:cov` | Coverage report |
| `npm run test:e2e` | E2E tests |
| `npm run migration:run` | Run DB migrations |
| `npm run migration:generate -- -n <Name>` | Generate migration |

---

## Testing

**Framework:** Jest 27 + ts-jest  
**Unit test root:** `src/` (files matching `*.spec.ts`)  
**E2E test root:** `test/` (files matching `*.e2e-spec.ts`)

### Current State
Most spec files are minimal stubs that only assert the service is defined. There are no comprehensive unit tests or meaningful e2e tests yet. The e2e test checks `GET /` which does not exist (the root is `/api`).

### Writing Tests

Follow the NestJS `@nestjs/testing` pattern:

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { TasksService } from './tasks.service';
import { getRepositoryToken } from '@nestjs/typeorm';
import { Task } from './task.entity';

describe('TasksService', () => {
  let service: TasksService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        TasksService,
        {
          provide: getRepositoryToken(Task),
          useValue: { find: jest.fn(), findOne: jest.fn(), save: jest.fn(), delete: jest.fn() },
        },
      ],
    }).compile();

    service = module.get<TasksService>(TasksService);
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });
});
```

---

## TypeScript Configuration

- **Target:** ES2017
- **Module:** CommonJS
- **Strict mode:** OFF — `strictNullChecks: false`, `noImplicitAny: false`
- **Decorators:** enabled (`experimentalDecorators`, `emitDecoratorMetadata`)
- **Build excludes:** `node_modules`, `test`, `dist`, `**/*.spec.ts`

Because strict mode is off, TypeScript will not catch many common errors. Be explicit with types in new code, and avoid relying on implicit `any`.

---

## Code Style

- **Formatter:** Prettier — single quotes, trailing commas everywhere
- **Linter:** ESLint with `@typescript-eslint` — explicit return types and `any` rules are relaxed
- Run `npm run format` and `npm run lint` before committing

---

## Known Issues / Technical Debt

| Issue | Location | Notes |
|-------|----------|-------|
| Hardcoded JWT secret | `src/auth/constants.ts` | Replace with env var before production |
| Hardcoded DB credentials | `ormconfig.ts` | Should read from `process.env` |
| CORS allows all origins | `src/main.ts` | Restrict to known frontend origins |
| `docker-compose.yml` has `enviroment` typo | Root | Fix to `environment` |
| `docker-compose.yml` missing `MYSQL_ROOT_PASSWORD` | Root | Required by MySQL image |
| Dockerfile runs migrations before `npm install` | `Dockerfile` | Steps are out of order |
| Typos in module names (`pipline`, `statge`) | Throughout | Consistent but misspelled — coordinate before fixing |
| No `.env.example` | Root | Add to document required environment variables |
| Unused import (`Pipe` from `stream`) | `tasks.service.ts:6` | Dead import |
| E2E test checks non-existent route | `test/app.e2e-spec.ts` | Should use `/api` prefix |
| `password` column update in `UsersService.update()` | `users.service.ts:36` | Does not re-hash the password |

---

## Authentication Flow

1. **Login:** `POST /api/login` with `{ username, password }` in body
   - `LocalAuthGuard` → `LocalStrategy.validate()` → `UsersService.findUserWithPass()` + `bcrypt.compareSync()`
   - On success: `AuthService.login()` signs JWT → returns `{ access_token, user }`

2. **Authenticated request:** include `Authorization: Bearer <token>` header
   - `JwtAuthGuard` → `JwtStrategy.validate()` → injects `{ userId, username }` into `req.user`

3. **Token expiry:** 1 hour

---

## Adding a New Feature Module

Use the NestJS CLI to scaffold:

```bash
npx nest g module <name>
npx nest g service <name>
npx nest g controller <name>
```

Then:
1. Create `<name>.entity.ts` with TypeORM decorators
2. Register the entity in the module via `TypeOrmModule.forFeature([Entity])`
3. Import the module in `app.module.ts`
4. Generate a migration: `npm run migration:generate -- -n AddEntityName`

---

## Git Branch

Active development branch: `claude/add-claude-documentation-zCrDF`  
Stable branch: `main`
