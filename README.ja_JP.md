# honoddd

Hono、oRPC、TypeScript を用いて、ドメイン駆動設計（DDD）とオニオンアーキテクチャで構築した Todo REST API の実践的なリファレンス実装です。

[English](README.md) | 日本語

> [!NOTE]
> このリポジトリは、小規模な Web API を DDD とオニオンアーキテクチャで構成する方法を示すためのサンプルです。本番環境へ適用する場合は、利用環境に合わせて認証・認可、オブザーバビリティ（監視・ログ）、マイグレーション運用、セキュリティ対策などを追加してください。

## 想定読者

- TypeScript・Bun・Hono を使って、DDD とオニオンアーキテクチャを Web API に落とし込む具体例を探しているエンジニアの方
- Turborepo によるモノレポ構成で、oRPC・Zod・Scalar を組み合わせて API コントラクトと OpenAPI ドキュメントを一元管理したい開発チームの方
- 他言語でのオニオンアーキテクチャ実装と比較しながら設計を学びたい方（[関連リポジトリ](#関連リポジトリ)もご覧ください）

## 技術スタック

- [Bun](https://bun.sh/) — ランタイム、パッケージ管理、テストランナー
- [Turborepo](https://turbo.build/repo) — モノレポのタスク実行とキャッシュ管理
- [Hono](https://hono.dev/) — バックエンドの HTTP フレームワークおよびミドルウェア
- [oRPC](https://orpc.unnoq.com/) — 共有 API コントラクト定義と OpenAPI 生成
- [Zod](https://zod.dev/) — 入出力スキーマのバリデーション
- [Drizzle ORM](https://orm.drizzle.team/) — 型安全な PostgreSQL スキーマ定義とクエリビルダー
- [PGlite](https://pglite.dev/) — 組み込みの PostgreSQL 互換データベース
- [Scalar](https://github.com/scalar/scalar) — インタラクティブな API リファレンス UI
- [Oxlint](https://oxc.rs/docs/guide/usage/linter.html) / [Oxfmt](https://oxc.rs/docs/guide/usage/formatter.html) — 高速なリンター・フォーマッター

## アーキテクチャ

### レイヤー構成と依存の方向

バックエンド（`apps/backend`）ではオニオンアーキテクチャを採用しています。内側のレイヤーがビジネス概念や不変条件、アプリケーションの振る舞いをフレームワークやデータベースから独立して表現し、外側のレイヤーがそれらを HTTP・OpenAPI・PostgreSQL 互換の永続化へ適合させます。依存の方向は常に内側のドメイン層へ向かうように保っています。

```text
[外側のレイヤー]
  API 層 (Hono / oRPC)
    -> packages/contract とドメイン層の型・例外を利用し、アプリケーション層のユースケースを呼び出す
  インフラストラクチャ層 (Drizzle / PGlite)
    -> ドメイン層のインターフェース (TodoRepository / TransactionManager) を実装する
  ブートストラップ (Composition Root)
    -> インフラストラクチャの具象実装をユースケースへ注入し、AppContainer を API 層へ渡す
      |
      v  （依存の方向は常に内側へ）
[アプリケーション層]
  ユースケース
    -> ドメイン層のみに依存し、業務手順とトランザクション境界を定義する
      |
      v
[ドメイン層]
  エンティティ / 値オブジェクト / ドメイン例外 / リポジトリ・トランザクションのインターフェース
    -> 外側のレイヤーやフレームワークに一切依存しない中核モデル
```

| レイヤー / モジュール  | パス                              | 主な責務                                                                                                  | 依存先                                                                               |
| ---------------------- | --------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| ドメイン層             | `apps/backend/src/domain`         | エンティティ、値オブジェクト、ドメイン例外、リポジトリ・トランザクションのインターフェース                | なし                                                                                 |
| アプリケーション層     | `apps/backend/src/application`    | 単一責務のユースケース、明示的なトランザクション境界の制御                                                | ドメイン層                                                                           |
| API 層                 | `apps/backend/src/api`            | Hono アプリ、ミドルウェア、oRPC コンテキスト・ルーター、プレゼンター、エラー変換                          | `@honoddd/contract`、アプリケーション層（`AppContainer` 経由）、ドメイン層の型・例外 |
| インフラストラクチャ層 | `apps/backend/src/infrastructure` | Drizzle スキーマ、SQL マイグレーション、PGlite クライアント、マッパー、リポジトリ・トランザクションの実装 | ドメイン層                                                                           |
| ブートストラップ       | `apps/backend/src/bootstrap`      | 具象のインフラストラクチャをユースケースへ組み立てるコンポジションルート（`app-container.ts`）            | アプリケーション層、インフラストラクチャ層                                           |

### ワークスペース構成

このリポジトリは Bun ワークスペースと Turborepo によるモノレポとして構成しています。

- `apps/backend`: oRPC ハンドラー、Drizzle ORM、PGlite で構成する Hono REST API
- `apps/api-doc`: 共有 oRPC コントラクトから `/openapi.json` を生成して配信する Scalar API リファレンスアプリ
- `packages/contract`: 両アプリから参照する共有 oRPC コントラクト、Zod スキーマ、OpenAPI 生成ロジック
- `packages/typescript-config`: 各ワークスペースパッケージが継承する共通の TypeScript 設定（`base.json`）

### ディレクトリ構成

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

## セットアップ

### 前提条件

- Bun 1.3.14 または互換バージョン
- Node.js 24 または互換バージョン（GitHub Actions の実行環境と揃える場合）

### インストールと起動

ワークスペース全体の依存関係をインストールします。

```sh
bun install
```

バックエンド API と API ドキュメントアプリをまとめて起動します。

```sh
bun run dev
```

各アプリを個別に起動したい場合は、次のコマンドを使用します。

```sh
bun run dev:backend
bun run dev:api-doc
```

### デフォルトの URL・ストレージ・環境変数

各アプリはデフォルトで次のローカル URL で起動します。

- **バックエンド API**: `http://localhost:3000`（ヘルスチェック: `GET /health`）
- **API ドキュメント（Scalar UI）**: `http://localhost:3001`（OpenAPI 定義: `GET /openapi.json`、ヘルスチェック: `GET /health`）

ローカルの PGlite データはデフォルトで `apps/backend/.pglite` に保存され、バックエンド起動時に Drizzle マイグレーションが自動で適用されます。保存先を変更したい場合は環境変数 `PGLITE_DATA_DIR` を設定してください。テストでは `new PGlite()` を明示的に渡すことで、独立したインメモリデータベースを利用できます。

| 環境変数          | 対象アプリ            | デフォルト値                                  | 用途                                            |
| ----------------- | --------------------- | --------------------------------------------- | ----------------------------------------------- |
| `PORT`            | `backend` / `api-doc` | `3000` / `3001`                               | HTTP サーバーの待ち受けポート                   |
| `PGLITE_DATA_DIR` | `backend`             | `./.pglite`（`apps/backend/.pglite`）         | ローカル PGlite のデータ保存ディレクトリ        |
| `CORS_ORIGINS`    | `backend`             | `http://localhost:3001,http://127.0.0.1:3001` | CORS で許可するオリジン（カンマ区切り）         |
| `BACKEND_API_URL` | `api-doc`             | `http://localhost:3000`                       | OpenAPI の `servers` に出力するバックエンド URL |

ルートの `bun run dev`、`bun run dev:backend`、`bun run dev:api-doc` は、Turborepo を介してアプリを起動します。このリポジトリの `turbo.json` では、Turborepo が `PORT`、`PGLITE_DATA_DIR`、`CORS_ORIGINS`、`BACKEND_API_URL` をアプリに渡さないため、シェルでこれらの環境変数を設定しても上記のコマンドには反映されません。値を変更したい場合は、各パッケージのディレクトリから直接起動してください。例:

```sh
PORT=4000 PGLITE_DATA_DIR=./.pglite-custom bun --cwd apps/backend run dev
```

```sh
BACKEND_API_URL=http://localhost:4000 bun --cwd apps/api-doc run dev
```

`PGLITE_DATA_DIR` に相対パスを指定した場合は、`apps/backend` からの相対パスとして解決されます。

### 全体の検証を実行する

ビルド、型チェック、テスト、リント、フォーマットチェックをワークスペース全体でまとめて実行します。

```sh
bun run validate
```

## REST API

`bun run dev` でアプリを起動した状態であれば、`http://localhost:3001` の Scalar UI から画面上でリクエストを試せるほか、`http://localhost:3000` へ直接 HTTP リクエストを送信できます。

### エンドポイント一覧

| メソッド | パス                   | 成功ステータス | 説明                                                                                                   |
| -------- | ---------------------- | -------------- | ------------------------------------------------------------------------------------------------------ |
| `POST`   | `/todos`               | `201`          | Todo を新規作成する                                                                                    |
| `GET`    | `/todos`               | `200`          | Todo 一覧を取得する（任意クエリ `?status=` で `not_started` / `in_progress` / `completed` を指定可能） |
| `GET`    | `/todos/{id}`          | `200`          | 指定した UUID の Todo を取得する                                                                       |
| `PATCH`  | `/todos/{id}`          | `200`          | Todo の `title` や `description` を更新する                                                            |
| `DELETE` | `/todos/{id}`          | `200`          | 指定した UUID の Todo を削除する                                                                       |
| `POST`   | `/todos/{id}/start`    | `200`          | Todo を開始する（`not_started` -> `in_progress`）                                                      |
| `POST`   | `/todos/{id}/complete` | `200`          | 進行中の Todo を完了する（`in_progress` -> `completed`）                                               |
| `GET`    | `/health`              | `200`          | バックエンドのヘルスチェック                                                                           |

### リクエスト例

> [!NOTE]
> 以下の例に含まれる `550e8400-e29b-41d4-a716-446655440000` はサンプル用の UUID です。実際に試す際は、Todo 作成時に返された `id` に置き換えてご利用ください。

Todo を作成します。

```sh
curl --location --request POST "http://localhost:3000/todos" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "title": "Implement DDD architecture",
    "description": "Create a sample application using Hono and oRPC"
  }'
```

Todo 一覧を取得します（ステータスで絞り込む場合は `?status=in_progress` のように指定できます）。

```sh
curl --location "http://localhost:3000/todos"
```

ID を指定して Todo を取得します。

```sh
curl --location "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000"
```

Todo を開始します。

```sh
curl --location --request POST "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000/start"
```

Todo を完了します。

```sh
curl --location --request POST "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000/complete"
```

Todo を更新します。

```sh
curl --location --request PATCH "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000" \
  --header "Content-Type: application/json" \
  --data-raw '{
    "title": "Updated title",
    "description": "Updated description"
  }'
```

Todo を削除します。

```sh
curl --location --request DELETE "http://localhost:3000/todos/550e8400-e29b-41d4-a716-446655440000"
```

## 開発コマンド

### テスト・静的解析・自動修正

ワークスペース全体のテストを実行します。

```sh
bun run test
```

TypeScript の型チェックを実行します。

```sh
bun run type-check
```

Oxlint によるリントを実行します。

```sh
bun run lint
```

Oxfmt によるフォーマットチェックを実行します。

```sh
bun run format
```

リントおよびフォーマットの自動修正を実行します。

```sh
bun run fix
```

### データベースマイグレーション

`apps/backend/src/infrastructure/psql/drizzle/schemas` 配下のスキーマファイルを編集したあと、Drizzle の SQL マイグレーションを生成します。

```sh
bun --cwd apps/backend run db:generate
```

Drizzle Kit を使ってローカルの PGlite データディレクトリへ明示的にマイグレーションを適用します（通常はバックエンド起動時にも未適用のマイグレーションが自動で実行されます）。

```sh
PGLITE_DATA_DIR=./.pglite bun --cwd apps/backend run db:migrate
```

## 設計ポイントと実践しているプラクティス

ここからは、各レイヤーおよびモノレポ運用における具体的な設計ポイントを紹介します。

### ドメイン層

ドメイン層には、エンティティ、値オブジェクト、ドメイン例外、リポジトリおよびトランザクションのインターフェースを配置します。Hono、oRPC、Drizzle、PGlite や HTTP 固有の型は一切インポートしません。

#### エンティティ

`Todo` は集約ルート（Aggregate Root）として設計しています。ID、状態、ライフサイクル遷移（`not_started` -> `in_progress` -> `completed`）、永続化用のスナップショットをエンティティ自身が管理します。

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
> ライフサイクルのルールは、それを所有するエンティティ自身に持たせることで見通しが良くなります。HTTP ハンドラーやリポジトリに状態遷移の条件が重複するのを防げます。

#### 値オブジェクト（Value Object）

単一値の識別子には、`makeIdVO` で生成するブランド型（branded type）を用いています。また、`TodoTitle` や `TodoDescription` などの値オブジェクトは、前後の空白除去や文字数制限といった検証・正規化を自身で行います。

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
> ブランド付き ID を使うことで、単なる文字列を誤ってドメイン ID として渡してしまうリスクを減らせます。値オブジェクトとして切り出しておくと、エンティティやリポジトリへ渡る前のドメインバリデーションも再利用しやすくなります。

#### リポジトリインターフェース

リポジトリインターフェースはドメイン層に定義し、Drizzle による具象実装はインフラストラクチャ層に配置します。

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
> ユースケースが必要とするのは集約を永続化する能力であり、Drizzle や SQL、PGlite、テーブル構造そのものへの依存ではありません。インターフェースをドメイン層に置くことで、依存の方向を内側に保てます。

### アプリケーション層

アプリケーション層には、アプリケーションの操作単位ごとにユースケースクラスを配置します。

#### 1 ユースケース・1 パブリックメソッド

ファイル名は `create-todo-usecase.ts` のように操作単位で分け、1 つのユースケースクラスには公開メソッドとして `execute` のみを持たせています。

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
> ユースケースはアプリケーションの操作単位であり、多くの場合トランザクションの境界にもなります。公開操作を 1 つに絞ることで、業務手順や永続化呼び出しをシンプルにテストできます。

#### 明示的なトランザクション境界

ユースケースは `TransactionManager` に依存し、まとめてコミットまたはロールバックしたいデータベース操作を明示的に囲みます。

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
> トランザクションの範囲は必ずしも HTTP リクエスト全体と一致するとは限りません。ユースケース内で外部サービスや AI / サードパーティ API の応答を待つ場合でも、ユースケース内でトランザクション境界を明示しておけば、データベースのロック時間を意図どおり短く保てます。

### コントラクトパッケージ

`packages/contract` は、API ルート、リクエスト／レスポンスの Zod スキーマ、OpenAPI 生成処理を一元管理します。バックエンドはこのコントラクトを実装し、API ドキュメントアプリも同じ定義から OpenAPI ドキュメントを生成します。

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
> コントラクトを共有ワークスペースパッケージとして切り出しておくと、API 定義の信頼できる情報源（Single Source of Truth）を一箇所に保てます。将来フロントエンドを追加する際も、エンドポイントのパスやペイロードの型を再定義せずに同じ API 仕様を利用できます。

### API 層

API 層では Hono と oRPC を用い、HTTP リクエストをユースケース呼び出しへ変換してレスポンスを返却します。

#### コンポジションルート（Composition Root）

`apps/backend/src/bootstrap/app-container.ts` で具象のインフラストラクチャを生成して各ユースケースへ注入し、終了時のクリーンアップを行う `dispose` メソッドもまとめて提供します。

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
> オブジェクトの生成と組み立てはコンポジションの責務です。コンテナに集約しておくことで、リポジトリのライフサイクル、マイグレーション完了待ち、シャットダウン処理をハンドラーやユースケースから分離できます。

#### oRPC コンテキストとハンドラー

Hono アプリはリクエスト ID、ロギング、CORS、圧縮といった HTTP ミドルウェアを設定したうえで、アプリケーションコンテナとリクエスト単位の値を oRPC コンテキストとしてハンドラーへ渡します。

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

oRPC ルーターはコントラクトの各操作をユースケースに対応づけ、`presentTodo` でレスポンス形式へ変換するとともに、ドメイン例外（`EntityNotFoundException` -> `NOT_FOUND`、`DomainException` -> `BAD_REQUEST`）を API エラーへ変換します。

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
> Hono の役割を薄い HTTP アダプターに留め、oRPC ハンドラーが必要とする値だけをコンテキスト経由で渡しています。これにより、リクエスト ID や将来の認証コンテキストなどを、ユースケースのコンストラクタを変更せずに拡張できます。

### インフラストラクチャ層

インフラストラクチャ層には、Drizzle ORM、PGlite、テーブルスキーマ、SQL マイグレーション、およびドメインとの変換を行うマッパーを配置します。

#### Drizzle リポジトリ

`DrizzleTodoRepository` は Drizzle ORM と PGlite を用いて `TodoRepository` を実装します。マイグレーションの完了を待ったうえで、受け取ったトランザクションコンテキストを通じてクエリを実行します。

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
> PGlite を採用することで、ローカル開発やテスト時に外部のデータベースサーバーを用意せずとも PostgreSQL 互換の挙動を得られます。Drizzle による型安全なテーブル操作の詳細も、インフラストラクチャ層の内側に閉じ込められます。

#### マッパー

`apps/backend/src/infrastructure/psql/drizzle/todo/repositories/todo-mapper.ts` は、データベースの行データと `Todo` 集約を明示的に相互変換します。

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
> データベースの行データはドメインオブジェクトではありません。明示的なマッパーを設けることで、カラム名や nullable なフィールド、ORM 固有の型がユースケースへ漏れ出すのを防げます。

#### スキーマとマイグレーション

Drizzle のスキーマ定義は `apps/backend/src/infrastructure/psql/drizzle/schemas` に、生成された SQL マイグレーションは `apps/backend/src/infrastructure/psql/migrations` に配置しています。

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
> PGlite は PostgreSQL 互換のデータベースとして動作するため、生成された SQL マイグレーションをスキーマ履歴として管理しておけば、ローカルの組み込みストレージと将来の PostgreSQL 環境で同じ履歴を共有できます。

#### トランザクションアダプター

`DrizzleTransactionManager` は、具象の Drizzle トランザクションをドメイン層の `TransactionContext` インターフェースの背後に隠蔽します。

```ts
export class DrizzleTransactionManager implements TransactionManager {
  async runInTransaction<T>(operation: (ctx: TransactionContext) => Promise<T>): Promise<T> {
    await this.ready;

    return this.db.transaction((tx) => operation(new DrizzleTransactionContext(tx)));
  }
}
```

> [!TIP]
> ユースケースは Drizzle の型をインポートすることなくトランザクションの意図を表現できます。具象のトランザクションを取り出すのは、インフラストラクチャ層にあるリポジトリ実装だけです。

### API ドキュメント

`apps/api-doc` は独立したワークスペースアプリとして切り出しており、`/` で Scalar UI を、`/openapi.json` で `packages/contract` から生成した OpenAPI 仕様を配信します。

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
> API ドキュメントを別アプリとして分離しておくことで、起動・テスト・デプロイを独立して行いながら、API 定義そのものは二重管理せずに済みます。ドキュメントは常にバックエンドと同じコントラクトから生成されます。

### モノレポ構成とツール

このリポジトリは Bun ワークスペースと Turborepo を使用しています。各パッケージが自身のビルド・型チェック・テスト用のスクリプトを持ち、ルートの `package.json` が Turbo 経由でワークスペース全体を一括実行します。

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

共通の TypeScript コンパイラオプション（`"types": ["bun-types"]` を含む）は `packages/typescript-config/base.json` に集約し、各アプリ・パッケージから継承しています。

```json
{
  "extends": "../../packages/typescript-config/base.json",
  "include": ["src/**/*.ts"]
}
```

> [!TIP]
> 各パッケージが必要なスクリプトを自律的に持ちつつ、ルートからは Turbo のキャッシュと依存グラフを活用して全体を検証できます。TypeScript 設定もワークスペースパッケージとして管理することで、アプリごとの重複を防げます。

### コード品質

コード品質の維持には、高速な Oxlint と Oxfmt を採用しています。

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
> リントとフォーマットの実行が高速であるほど心理的・時間的な負担が減り、ローカル開発でも CI でも頻繁にチェックを回しやすくなります。

### サプライチェーンセキュリティ

サプライチェーンリスクを抑えるため、依存関係の更新は保守的なポリシーで運用しています。

`bunfig.toml` では、`minimumReleaseAge` を 7 日間（604,800 秒）に設定しています。

```toml
[install]
minimumReleaseAge = 604800
```

`.ncurc.json` でも、`npm-check-updates` に 7 日間のクールダウンと固定バージョン指定（`removeRange: true`）を設定しています。

```json
{
  "cooldown": 7,
  "removeRange": true,
  "format": ["group"],
  "peer": true
}
```

> [!TIP]
> 公開直後のパッケージバージョンをすぐに取り込まないことで、短期間だけ流通する悪意あるリリースの影響を受けにくくなります。また、バージョンを厳密に固定しておくと、依存関係の差分確認やセキュリティ監査も行いやすくなります。

### CI

GitHub Actions（`.github/workflows/ci.yaml`）は、`main` と `develop` ブランチへの push および pull request をトリガーに実行されます。メインのジョブではロックファイルを固定した依存関係インストールと `bun audit` を行ったうえで、Turborepo による型チェック・テスト・品質チェックを実行します（pull request 時は `--filter=...[$BASE_SHA]` により変更の影響範囲に絞って実行します）。さらに、独立した `github_actions_security` ジョブで `zizmor` を実行し、ワークフロー定義自体のセキュリティも検証しています。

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
> コードの検証、依存関係の監査、ワークフロー定義のセキュリティチェックを CI でまとめて実行することで、共有ブランチへ変更が入る前に問題を検知できます。

## 関連リポジトリ

- [iktakahiro/dddpy](https://github.com/iktakahiro/dddpy): Python による DDD / オニオンアーキテクチャの実装例
- [iktakahiro/oniongo](https://github.com/iktakahiro/oniongo): Go による DDD / オニオンアーキテクチャの実装例

## ライセンス

このプロジェクトは MIT License のもとで公開されています。詳細は [LICENSE](LICENSE) を参照してください。
