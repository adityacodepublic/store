# store

Practice REST API backend for S3-based file storage and user-to-user sharing, built with **Bun** (`Bun.s3`, `Bun.sql`), **TypeScript**, **Hono**, **PostgreSQL**, **Zod**, and **Clerk** webhooks (**Svix**).

Built in March 2025 as a learning project to practice presigned S3 upload/download flows, relational PostgreSQL modeling, request validation, and verified webhook syncing without an ORM or external AWS SDK.

## Features

- **Presigned S3 URLs** ([src/s3/index.ts](src/s3/index.ts)) — generates 60-second presigned `PUT` (upload) and `GET` (download) URLs via `Bun.s3`, with extension-based MIME `Content-Type` mapping and per-user object key namespacing (`<user_id>/<key>`).
- **PostgreSQL relational schema** ([src/db/file.ts](src/db/file.ts), [src/db/user.ts](src/db/user.ts)) — parameterized `Bun.sql` queries with `ON CONFLICT ... DO UPDATE` upserts and `JOIN` queries across `users`, `files`, and `share` (with `ON DELETE CASCADE` foreign keys and a unique `(from_user_id, to_user_id, file_key)` constraint).
- **Schema validation** — JSON payloads validated at the route boundary with **Zod** and `@hono/zod-validator`.
- **Clerk webhook sync** ([src/routes/userEvent/index.ts](src/routes/userEvent/index.ts)) — verifies `svix-id`, `svix-timestamp`, and `svix-signature` headers via **Svix** before syncing `user.created`, `user.updated`, and `user.deleted` events into PostgreSQL.

## API endpoints

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/file/upload` | Generate a presigned S3 `PUT` URL with inferred `Content-Type` |
| `POST` | `/file/upload/confirm` | Upsert uploaded file metadata (`key`, `size`, `doc_type`, `user_id`) in PostgreSQL |
| `POST` | `/file/get` | Generate a presigned S3 `GET` download URL |
| `DELETE` | `/file/delete` | Delete an object from S3 and remove its metadata row |
| `POST` | `/file/share` | Grant another user access to a file |
| `POST` | `/file/share/remove` | Revoke a file share |
| `POST` | `/db/getMyFiles` | List files owned by a `user_id` |
| `POST` | `/db/getSharedToMe` | List files shared with a `user_id` |
| `POST` | `/db/getSharedFromMe` | List files shared by a `user_id` |
| `GET` | `/db/tables` | List user tables in PostgreSQL |
| `POST` | `/api/webhooks` | Svix-verified Clerk webhook handler |

## Quick start

Configure environment variables for `Bun.s3`, `Bun.sql` (e.g. `DATABASE_URL`), and Clerk webhook verification (`SIGNING_SECRET`), create the `users`, `files`, and `share` tables (see [src/db/readme.md](src/db/readme.md)), then run:

```bash
bun install
bun run dev
# starts Hono hot-reload server on http://localhost:3000
```

## Notes

Because this is a practice project, a few rough edges remain: route-level auth middleware is not wired on `/file/*` or `/db/*`, `shareFile` / `removeShare` / `getSharedToMe` are missing `await`, and the `files` DDL in [src/db/readme.md](src/db/readme.md) has a misplaced line break.
