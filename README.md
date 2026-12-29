# honoddd

A practical reference implementation of a Todo REST API built with Hono, oRPC, and TypeScript, structured using Domain-Driven Design (DDD) and Onion Architecture.

English | [日本語](README.ja_JP.md)

> [!NOTE]
> This repository demonstrates how to structure a small web API with DDD and Onion Architecture. Before adapting it for production use, add authentication, authorization, observability, migration management, and operational security tailored to your environment.

## Who This Repository Is For

- Developers looking for a concrete TypeScript and Bun reference for applying DDD and Onion Architecture with Hono.
- Teams exploring how to share API contracts, Zod schemas, and generated Scalar/OpenAPI documentation across a Turborepo monorepo with oRPC.
- Engineers comparing Onion Architecture implementations across languages (see [Related Repositories](#related-repositories)).

## Tech Stack

- [Bun](https://bun.sh/) — Runtime, package management, and test runner
- [Turborepo](https://turbo.build/repo) — Monorepo task orchestration and caching
- [Hono](https://hono.dev/) — Backend HTTP framework and middleware
- [oRPC](https://orpc.unnoq.com/) — Shared API contract definitions and OpenAPI generation
- [Zod](https://zod.dev/) — Input/output schema validation
- [Drizzle ORM](https://orm.drizzle.team/) — Type-safe PostgreSQL schema and query builder
- [PGlite](https://pglite.dev/) — Embedded PostgreSQL-compatible database
- [Scalar](https://github.com/scalar/scalar) — Interactive API reference UI
- [Oxlint](https://oxc.rs/docs/guide/usage/linter.html) and [Oxfmt](https://oxc.rs/docs/guide/usage/formatter.html) — Fast linting and formatting

## Architecture

### Layers and Dependency Direction

The backend (`apps/backend`) follows Onion Architecture. Inner layers model business concepts, invariants, and application workflows without depending on frameworks or databases, while outer layers adapt those concepts to HTTP, OpenAPI, and PostgreSQL-compatible persistence. Dependencies always point inward toward the domain layer.

```text
[Outer Layers]
  API Layer (Hono / oRPC)
    -> uses packages/contract and Domain types/exceptions; calls Application Use Cases
  Infrastructure Layer (Drizzle / PGlite)
    -> implements Domain interfaces (TodoRepository, TransactionManager)
  Bootstrap (Composition Root)
    -> wires concrete Infrastructure into Use Cases and passes AppContainer to the API Layer
      |
      v  (dependencies point inward)
[Application Layer]
  Use Cases
    -> depends only on the Domain Layer; coordinates domain actions and transactions
      |
      v
[Domain Layer]
  Entities, Value Objects, Domain Exceptions, Repository & Transaction Interfaces
    -> core business model with no dependencies on frameworks or outer layers
```

| Layer / Module | Path                              | Responsibility                                                                                     | Dependencies                                                                   |
| -------------- | --------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Domain         | `apps/backend/src/domain`         | Entities, value objects, domain exceptions, repository and transaction interfaces                  | None                                                                           |
| Application    | `apps/backend/src/application`    | Single-purpose use cases and explicit transaction boundaries                                       | Domain                                                                         |
| API            | `apps/backend/src/api`            | Hono app, middleware, oRPC context/router, presenter, and error mapping                            | `@honoddd/contract`, Application (via `AppContainer`), Domain types/exceptions |
| Infrastructure | `apps/backend/src/infrastructure` | Drizzle schema, SQL migrations, PGlite client, mappers, repository and transaction implementations | Domain                                                                         |
| Bootstrap      | `apps/backend/src/bootstrap`      | Composition root (`app-container.ts`) that wires concrete infrastructure into use cases            | Application, Infrastructure                                                    |

### Workspace Layout

This repository is organized as a Bun and Turborepo monorepo:

- `apps/backend`: Hono REST API backed by oRPC handlers, Drizzle ORM, and PGlite.
- `apps/api-doc`: Scalar API reference app that serves `/openapi.json` generated from the shared oRPC contract.
- `packages/contract`: Shared oRPC contract, Zod schemas, and OpenAPI spec generator consumed by both apps.
- `packages/typescript-config`: Shared TypeScript configuration (`base.json`) extended by every workspace package.

### Directory Structure

```tree
.
|-- apps
|   |-- api-doc
|   |   `-- src
|   |       |-- app.ts
|   |       `-- index.ts
|   `-- backend
|       `-- src
|           |-- api
|           |   |-- app.ts
|           |   |-- orpc-context.ts
|           |   |-- orpc-router.ts
|           |   `-- todo-presenter.ts
|           |-- application
|           |   `-- todo
|           |       `-- usecases
|           |           |-- create-todo-usecase.ts
|           |           |-- update-todo-usecase.ts
|           |           |-- start-todo-usecase.ts
|           |           |-- complete-todo-usecase.ts
|           |           |-- find-todo-usecase.ts
|           |           |-- list-todos-usecase.ts
|           |           `-- delete-todo-usecase.ts
|           |-- domain
|           |   |-- shared
|           |   `-- todo
|           |       |-- entities
|           |       |-- repositories
|           |       `-- value-objects
|           |-- bootstrap
|           |   `-- app-container.ts
|           |-- infrastructure
|           |   `-- psql
|           |       |-- drizzle
|           |       |   |-- drizzle-database.ts
|           |       |   |-- drizzle-transaction.ts
|           |       |   |-- schemas
|           |       |   |   `-- todo-schema.ts
|           |       |   `-- todo
|           |       |       `-- repositories
|           |       |           |-- drizzle-todo-repository.ts
|           |       |           `-- todo-mapper.ts
|           |       `-- migrations
|           `-- index.ts
|-- packages
|   |-- contract
|   |   `-- src
|   |       |-- contract.ts
|   |       |-- openapi.ts
|   |       `-- schemas.ts
|   `-- typescript-config
`-- turbo.json
```

## Getting Started

### Prerequisites

- Bun 1.3.14 or a compatible version
- Node.js 24 or a compatible version (for parity with GitHub Actions)

### Install and Run

Install workspace dependencies:

```sh
bun install
```

Start both the backend API and the API documentation app together:

```sh
bun run dev
```

To run each app individually:

```sh
bun run dev:backend
bun run dev:api-doc
```

### Default URLs, Storage, and Environment Variables

By default, the apps listen on the following local URLs:

- **Backend API**: `http://localhost:3000` (health check: `GET /health`)
- **API Documentation (Scalar UI)**: `http://localhost:3001` (OpenAPI spec: `GET /openapi.json`, health check: `GET /health`)

Local PGlite data is stored in `apps/backend/.pglite` by default, and Drizzle migrations are applied automatically when the backend starts. Set `PGLITE_DATA_DIR` to store data in a different directory, or pass an explicit `new PGlite()` in tests to use an isolated in-memory database.

| Variable          | App                   | Default                                       | Purpose                                                     |
| ----------------- | --------------------- | --------------------------------------------- | ----------------------------------------------------------- |
| `PORT`            | `backend` / `api-doc` | `3000` / `3001`                               | HTTP server port                                            |
| `PGLITE_DATA_DIR` | `backend`             | `./.pglite` (`apps/backend/.pglite`)          | Local PGlite data directory                                 |
| `CORS_ORIGINS`    | `backend`             | `http://localhost:3001,http://127.0.0.1:3001` | Comma-separated list of allowed CORS origins                |
| `BACKEND_API_URL` | `api-doc`             | `http://localhost:3000`                       | Target backend URL written into the OpenAPI `servers` entry |

The root `bun run dev`, `bun run dev:backend`, and `bun run dev:api-doc` scripts start the apps through Turborepo. With this repository's `turbo.json`, Turborepo does not pass `PORT`, `PGLITE_DATA_DIR`, `CORS_ORIGINS`, or `BACKEND_API_URL` through to the apps, so setting them in the shell has no effect on those commands. To override them, start each app directly from its package directory, for example:

```sh
PORT=4000 PGLITE_DATA_DIR=./.pglite-custom bun --cwd apps/backend run dev
```

```sh
BACKEND_API_URL=http://localhost:4000 bun --cwd apps/api-doc run dev
```

A relative `PGLITE_DATA_DIR` is resolved from `apps/backend`.

### Run Validation

Run all builds, type checks, tests, linting, and format checks across the monorepo:

```sh
bun run validate
```

## REST API

With `bun run dev` running, you can explore and send requests interactively through the Scalar UI at `http://localhost:3001`, or call the backend directly at `http://localhost:3000`.

### Endpoints

| Method   | Path                   | Success Status | Description                                                                          |
| -------- | ---------------------- | -------------- | ------------------------------------------------------------------------------------ |
| `POST`   | `/todos`               | `201`          | Create a new Todo                                                                    |
| `GET`    | `/todos`               | `200`          | List Todos (optional `?status=` query: `not_started`, `in_progress`, or `completed`) |
| `GET`    | `/todos/{id}`          | `200`          | Retrieve a Todo by UUID                                                              |
| `PATCH`  | `/todos/{id}`          | `200`          | Update a Todo's `title` and/or `description`                                         |
| `DELETE` | `/todos/{id}`          | `200`          | Delete a Todo by UUID                                                                |
| `POST`   | `/todos/{id}/start`    | `200`          | Start a Todo (`not_started` -> `in_progress`)                                        |
| `POST`   | `/todos/{id}/complete` | `200`          | Complete an in-progress Todo (`in_progress` -> `completed`)                          |
| `GET`    | `/health`              | `200`          | Backend health check                                                                 |

### Examples

> [!NOTE]
> Replace `550e8400-e29b-41d4-a716-446655440000` in the examples below with the `id` returned when creating a Todo.

Create a Todo:

```sh
curl --location --request POST "http://localhost:3000/todos" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "title": "Implement DDD architecture",
    "description": "Create a sample application using Hono and oRPC"
  }'
```

List Todos (optionally append `?status=in_progress` to filter by status):

```sh
curl --location "http://localhost:3000/todos"
```

Find a Todo by ID:

```sh
curl --location "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000"
```

Start a Todo:

```sh
curl --location --request POST "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000/start"
```

Complete a Todo:

```sh
curl --location --request POST "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000/complete"
```

Update a Todo:

```sh
curl --location --request PATCH "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "title": "Updated title",
    "description": "Updated description"
  }'
```

Delete a Todo:

```sh
curl --location --request DELETE "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000"
```

## Development

### Checks and Auto-Fixes

Run tests across all workspace packages:

```sh
bun run test
```

Run TypeScript type checks:

```sh
bun run type-check
```

Run Oxlint:

```sh
bun run lint
```

Check formatting with Oxfmt:

```sh
bun run format
```

Apply automatic lint and format fixes:

```sh
bun run fix
```

### Database Migrations

Generate a new Drizzle SQL migration after editing schema files under `apps/backend/src/infrastructure/psql/drizzle/schemas`:

```sh
bun --cwd apps/backend run db:generate
```

Apply migrations explicitly to a local PGlite data directory via Drizzle Kit (the backend also applies pending migrations automatically on startup):

```sh
PGLITE_DATA_DIR=./.pglite bun --cwd apps/backend run db:migrate
```

## Implemented Practices

The sections below highlight the key design decisions in each layer and across the monorepo toolchain.

### Domain Layer

The domain layer contains entities, value objects, domain exceptions, and repository and transaction interfaces. It does not import Hono, oRPC, Drizzle, PGlite, or HTTP-specific types.

#### Entity

`Todo` is modeled as an aggregate root. It owns its identifier, state, lifecycle transitions (`not_started` -> `in_progress` -> `completed`), and persisted snapshot.

```ts
export class Todo extends Entity<TodoId> {
  static create(input: {
    description?: TodoDescription | null;
    id?: TodoId;
    now?: Date;
    title: TodoTitle;
  }): Todo {
    const now = input.now ?? new Date();

    return new Todo(
      input.id ?? TodoId.generate(),
      input.title,
      input.description ?? null,
      TodoStatus.NotStarted,
      now,
      now,
      null,
    );
  }

  start(now = new Date()): void {
    if (this.statusValue === TodoStatus.InProgress) {
      return;
    }

    if (this.statusValue === TodoStatus.Completed) {
      throw new DomainException("Completed todos cannot be restarted");
    }

    this.statusValue = TodoStatus.InProgress;
    this.touch(now);
  }
}
```

> [!TIP]
> Keep lifecycle rules on the entity that owns the lifecycle so HTTP handlers and repositories do not duplicate status transition logic.

#### Value Objects

Single-value identifiers use branded types created with `makeIdVO`. Other value objects, such as `TodoTitle` and `TodoDescription`, validate and normalize their own values (such as trimming whitespace and enforcing length limits).

```ts
export type TodoId = Brand<EntityIdValue, "TodoId">;
export const TodoId = makeIdVO("TodoId");

export const makeIdVO = <B extends string>(label: B) => {
  type Id = Brand<EntityIdValue, B>;

  return {
    parse(input: unknown): Id {
      if (typeof input !== "string") {
        throw new ValidationException(`${label} must be a string`);
      }

      return assertUuid(input, label) as Id;
    },
    generate(): Id {
      return assertUuid(crypto.randomUUID(), label) as Id;
    },
  } as const;
};
```

> [!TIP]
> Branded IDs reduce the risk of passing a plain string where a domain ID is expected, and dedicated value objects make domain validation reusable before values reach entities or repositories.

#### Repository Interface

The repository interface is defined in the domain layer, while its concrete Drizzle implementation lives in the infrastructure layer.

```ts
export interface TodoRepository {
  create(ctx: TransactionContext, todo: Todo): Promise<void>;

  update(ctx: TransactionContext, todo: Todo): Promise<void>;

  findById(ctx: TransactionContext, todoId: TodoId): Promise<Todo | null>;

  list(ctx: TransactionContext, filter?: { status?: TodoStatus }): Promise<Todo[]>;

  delete(ctx: TransactionContext, todoId: TodoId): Promise<void>;
}
```

> [!TIP]
> Use cases need the capability to persist aggregates, not a dependency on Drizzle, SQL, PGlite, or a database table shape. Defining interfaces in the domain layer keeps dependencies pointing inward.

### Application Layer

The application layer defines one use case class per application action.

#### One Use Case, One Public Method

Use case files follow names such as `create-todo-usecase.ts`, and each class exposes a single public `execute` method.

```ts
export class CreateTodoUseCase {
  constructor(
    private readonly todoRepository: TodoRepository,
    private readonly transactionManager: TransactionManager,
  ) {}

  async execute(input: CreateTodoUseCaseInput): Promise<Todo> {
    const todo = Todo.create({
      description:
        input.description === undefined || input.description === null
          ? null
          : TodoDescription.create(input.description),
      title: TodoTitle.create(input.title),
    });

    await this.transactionManager.runInTransaction((ctx) => this.todoRepository.create(ctx, todo));

    return todo;
  }
}
```

> [!TIP]
> A use case represents an application action and often defines a transaction boundary as well. Exposing a single public action per class keeps business workflows and persistence calls straightforward to test.

#### Explicit Transactions

Use cases depend on `TransactionManager` and explicitly wrap the database operations that must commit or roll back together.

```ts
export class StartTodoUseCase {
  async execute(id: string): Promise<Todo> {
    const todoId = TodoId.parse(id);

    return this.transactionManager.runInTransaction(async (ctx) => {
      const todo = await this.todoRepository.findById(ctx, todoId);

      if (todo === null) {
        throw new EntityNotFoundException("Todo", id);
      }

      todo.start();
      await this.todoRepository.update(ctx, todo);

      return todo;
    });
  }
}
```

> [!TIP]
> A transaction boundary does not always align with an entire HTTP request. When a use case calls external services or waits for an AI or third-party API response, placing the transaction explicitly inside the use case keeps database lock durations intentional and short.

### Contract Package

`packages/contract` owns the shared oRPC contract, Zod request/response schemas, and OpenAPI generator. The backend implements this contract, and the API documentation app generates its OpenAPI document from the same definition.

```ts
export const TodoSchema = z.object({
  id: z.string().uuid(),
  title: z.string().min(1).max(100),
  description: z.string().max(1000).nullable(),
  status: TodoStatusSchema,
  completedAt: z.string().datetime().nullable(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

export const contract = {
  todo: {
    create: oc
      .route({
        method: "POST",
        path: "/todos",
        successStatus: 201,
        tags: ["Todo"],
      })
      .input(CreateTodoInputSchema)
      .output(TodoSchema),
  },
};
```

> [!TIP]
> Treating the contract as a shared workspace package ensures a single source of truth. A future frontend can consume the exact same endpoint paths and payload types without re-declaring the API surface.

### API Layer

The API layer uses Hono and oRPC to adapt HTTP requests into use case calls and format responses.

#### Composition Root

`apps/backend/src/bootstrap/app-container.ts` constructs the concrete infrastructure instances and injects them into every use case, while exposing a `dispose` method for clean resource shutdown.

```ts
export function createAppContainer(options: AppContainerOptions = {}): AppContainer {
  const db = options.db ?? createDrizzleDatabase();
  const ready = options.ready ?? migrateDrizzleSchema(db);
  const todoRepository = new DrizzleTodoRepository(db, ready);
  const transactionManager = new DrizzleTransactionManager(db, ready);

  return {
    async dispose(): Promise<void> {
      await todoRepository.close();
    },
    todoUseCases: {
      createTodo: new CreateTodoUseCase(todoRepository, transactionManager),
      startTodo: new StartTodoUseCase(todoRepository, transactionManager),
      completeTodo: new CompleteTodoUseCase(todoRepository, transactionManager),
    },
  };
}
```

> [!TIP]
> Object construction is a composition concern. Centralizing it in one container keeps repository lifecycles, migration readiness, and shutdown behavior out of HTTP handlers and use cases.

#### oRPC Context and Handlers

The Hono app attaches HTTP middleware (request IDs, logging, CORS, and compression) and passes the application container and request-scoped values to oRPC handlers through context.

```ts
app.use("*", async (c, next) => {
  const context: ORPCContext = {
    container,
    requestId: c.get("requestId"),
  };

  const { matched, response } = await handler.handle(c.req.raw, {
    context,
  });

  if (matched) {
    return c.newResponse(response.body, response);
  }

  await next();
});
```

The oRPC router binds contract operations to use cases, formats domain aggregates via `presentTodo`, and maps domain exceptions (`EntityNotFoundException` -> `NOT_FOUND`, `DomainException` -> `BAD_REQUEST`) to API errors.

```ts
return os.router({
  todo: {
    start: os.todo.start.handler(({ context, input }) =>
      mapApplicationErrors(async () =>
        presentTodo(await context.container.todoUseCases.startTodo.execute(input.id)),
      ),
    ),
  },
});
```

> [!TIP]
> Hono stays a thin HTTP adapter, while oRPC receives only the context its handlers need. Request IDs and future authentication context can be added cleanly without changing use case constructors.

### Infrastructure Layer

The infrastructure layer encapsulates Drizzle ORM, PGlite, database schemas, SQL migrations, and domain-to-row mappers.

#### Drizzle Repository

`DrizzleTodoRepository` implements `TodoRepository` using Drizzle ORM and PGlite, waiting for schema migration readiness before running queries inside the supplied transaction context.

```ts
export class DrizzleTodoRepository implements TodoRepository {
  async create(ctx: TransactionContext, todo: Todo): Promise<void> {
    await this.ready;

    await this.getExecutor(ctx).insert(todoTable).values(toTodoTableInsert(todo));
  }

  async findById(ctx: TransactionContext, todoId: TodoId): Promise<Todo | null> {
    await this.ready;

    const [row] = await this.getExecutor(ctx)
      .select()
      .from(todoTable)
      .where(eq(todoTable.id, todoId))
      .limit(1);

    return row === undefined ? null : toTodo(row);
  }

  private getExecutor(ctx: TransactionContext): DrizzleExecutor {
    return getDrizzleTransaction(ctx);
  }
}
```

> [!TIP]
> PGlite provides PostgreSQL-compatible behavior without requiring a separate database server for local development or tests. Drizzle keeps table access strongly typed while database details stay confined to the infrastructure layer.

#### Mapper

`apps/backend/src/infrastructure/psql/drizzle/todo/repositories/todo-mapper.ts` converts explicitly between database rows and the `Todo` aggregate.

```ts
export function toTodo(row: TodoTableRow): Todo {
  return Todo.restore({
    completedAt: row.completedAt,
    createdAt: row.createdAt,
    description: row.description === null ? null : TodoDescription.create(row.description),
    id: TodoId.parse(row.id),
    status: row.status,
    title: TodoTitle.create(row.title),
    updatedAt: row.updatedAt,
  });
}

export function toTodoTableUpdate(todo: Todo): TodoTableUpdate {
  const snapshot = todo.snapshot();

  return {
    completedAt: snapshot.completedAt,
    description: snapshot.description?.value ?? null,
    status: snapshot.status,
    title: snapshot.title.value,
    updatedAt: snapshot.updatedAt,
  };
}
```

> [!TIP]
> Database rows are not domain objects. Explicit mappers prevent column names, nullable database fields, and ORM-specific types from leaking into use cases.

#### Schema and Migrations

Drizzle schema definitions live under `apps/backend/src/infrastructure/psql/drizzle/schemas`, and generated SQL migrations live under `apps/backend/src/infrastructure/psql/migrations`.

```ts
export const todoTable = pgTable(
  "todos",
  {
    id: text("id").primaryKey(),
    title: text("title").notNull(),
    description: text("description"),
    status: todoStatusEnum("status").notNull(),
    completedAt: timestamp("completed_at", { withTimezone: true }),
    createdAt: timestamp("created_at", { withTimezone: true }).notNull(),
    updatedAt: timestamp("updated_at", { withTimezone: true }).notNull(),
  },
  (table) => [index("todos_status_idx").on(table.status)],
);
```

```ts
export async function migrateDrizzleSchema(db: DrizzleDatabase): Promise<void> {
  await migrate(db, {
    migrationsFolder,
  });
}
```

> [!TIP]
> Because PGlite behaves like a PostgreSQL-compatible database, the same generated SQL migrations can serve as the schema history for both local embedded storage and a future PostgreSQL deployment.

#### Transaction Adapter

`DrizzleTransactionManager` hides concrete Drizzle transactions behind the domain-level `TransactionContext` interface.

```ts
export class DrizzleTransactionManager implements TransactionManager {
  async runInTransaction<T>(operation: (ctx: TransactionContext) => Promise<T>): Promise<T> {
    await this.ready;

    return this.db.transaction((tx) => operation(new DrizzleTransactionContext(tx)));
  }
}
```

> [!TIP]
> Use cases express transactional intent without importing Drizzle types. Only repository implementations unwrap the concrete transaction, and only within the infrastructure layer.

### API Documentation

`apps/api-doc` runs as a separate workspace app that serves the Scalar UI at `/` and the generated OpenAPI specification at `/openapi.json` from `packages/contract`.

```ts
app.get("/openapi.json", async (c) =>
  c.json(
    await createOpenAPISpec({
      servers: [
        {
          description: "Backend API",
          url: Bun.env.BACKEND_API_URL ?? "http://localhost:3000",
        },
      ],
    }),
  ),
);

app.get(
  "/",
  Scalar({
    orderSchemaPropertiesBy: "preserve",
    pageTitle: "Hono DDD API Reference",
    url: "/openapi.json",
  }),
);
```

> [!TIP]
> Separating API documentation into its own app lets you run, test, and deploy it independently without duplicating API definitions—it is always generated from the same contract used by the backend.

### Monorepo Tooling

This repository uses Bun workspaces and Turborepo. Each package defines its own build, type-check, and test scripts, while the root `package.json` orchestrates them across the workspace via Turbo.

```json
{
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "type-check": "turbo run type-check",
    "test": "turbo run test",
    "check": "turbo run check",
    "validate": "turbo run build check"
  },
  "packageManager": "bun@1.3.14"
}
```

Shared TypeScript compiler options (including `"types": ["bun-types"]`) live in `packages/typescript-config/base.json`, and each app or package extends it:

```json
{
  "extends": "../../packages/typescript-config/base.json",
  "include": ["src/**/*.ts"]
}
```

> [!TIP]
> Each package owns the scripts relevant to it, while the repository root validates the entire workspace graph with Turbo caching. Managing shared TypeScript settings as a workspace package avoids duplicating configuration across apps.

### Code Quality

The repository uses Oxlint and Oxfmt for fast linting and formatting checks.

```json
{
  "scripts": {
    "lint": "oxlint .",
    "lint:fix": "oxlint --fix .",
    "format": "oxfmt --check",
    "format:fix": "oxfmt ."
  }
}
```

> [!TIP]
> Fast linting and formatting minimize friction so checks can run frequently both locally and in CI.

### Supply Chain Safety

Dependency updates follow a conservative policy to reduce supply chain risk.

`bunfig.toml` sets `minimumReleaseAge` to seven days (604,800 seconds):

```toml
[install]
minimumReleaseAge = 604800
```

`.ncurc.json` configures `npm-check-updates` with a seven-day cooldown and exact pinned versions:

```json
{
  "cooldown": 7,
  "removeRange": true,
  "format": ["group"],
  "peer": true
}
```

> [!TIP]
> Waiting before adopting newly published package versions reduces exposure to short-lived compromised releases. Pinning exact versions also makes dependency diffs and security audits easier to review.

### CI

GitHub Actions (`.github/workflows/ci.yaml`) runs on pushes to `main` and `develop`, as well as on pull requests. The main job installs dependencies with a frozen lockfile, runs `bun audit`, and executes Turborepo type checks, tests, and quality checks (selecting changed packages and their dependents on pull requests via `--filter=...[$BASE_SHA]`). A separate `github_actions_security` job runs `zizmor` to audit the workflow configuration itself.

```yaml
- name: Install dependencies
  run: bun install --frozen-lockfile

- name: Audit dependencies
  run: bun audit --audit-level high

- name: Run tests and checks
  env:
    BASE_SHA: ${{ github.event.pull_request.base.sha || '' }}
    EVENT_NAME: ${{ github.event_name }}
  shell: bash
  run: |
    filter=()
    if [ "$EVENT_NAME" = "pull_request" ] && [ -n "$BASE_SHA" ]; then
      filter=("--filter=...[$BASE_SHA]")
    fi

    bun turbo run type-check test quality "${filter[@]}" --cache-dir="$HOME/.cache/turbo"
```

> [!TIP]
> Running code checks, dependency audits, and workflow security checks together in CI catches issues before changes reach shared branches.

## Related Repositories

- [iktakahiro/dddpy](https://github.com/iktakahiro/dddpy): Python DDD & Onion Architecture example
- [iktakahiro/oniongo](https://github.com/iktakahiro/oniongo): Go DDD & Onion Architecture example

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
