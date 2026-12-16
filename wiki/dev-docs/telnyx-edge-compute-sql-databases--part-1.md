---
title: Telnyx Edge Compute SQL Databases
summary: SQL Databases are standalone SQLite instances (stock SQLite 3.51.3, addressed
  by UUID) that live outside any edge function but are reachable from bound functions
  via the `env` binding plus the REST API and `telnyx-edge` CLI — all sharing one
  primary so writes serialize with no replica lag. Each database must be provisioned
  before use, reached through the env binding, CLI, or REST, and managed through versioned
  migrations.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/sqldb
- url: https://developers.telnyx.com/docs/edge-compute/sqldb/cli
- url: https://developers.telnyx.com/docs/edge-compute/sqldb/concepts/how-sqldb-works
- url: https://developers.telnyx.com/docs/edge-compute/sqldb/limits
- url: https://developers.telnyx.com/docs/edge-compute/sqldb/migrations
- url: https://developers.telnyx.com/docs/edge-compute/sqldb/quick-start
- url: https://developers.telnyx.com/docs/edge-compute/sqldb/reference
- url: https://developers.telnyx.com/docs/edge-compute/sqldb/reference/sql-database
updated_at: 2026-12-15T16:02:17Z
---

# Telnyx Edge Compute SQL Databases

*Part 1 of 2 — see also: [Part 2](telnyx-edge-compute-sql-databases--part-2.md)*

SQL Databases are standalone SQLite instances (stock SQLite 3.51.3, addressed by UUID) that live outside any edge function but are reachable from bound functions via the `env` binding plus the REST API and `telnyx-edge` CLI — all sharing one primary so writes serialize with no replica lag. Each database must be provisioned before use, reached through the env binding, CLI, or REST, and managed through versioned migrations.

## Overview

A SQL Database is a standalone SQLite instance — stock SQLite 3.51.3 in production — addressed by UUID and living outside any edge function, yet reachable from bound functions via the `env` binding, plus the REST API and `telnyx-edge` CLI. There is no server to size and nothing to deploy per database. Every access path reaches the same data through one primary, so writes are serialized and there is no replica lag.

```toml
[storage.sqldb.DB]
id = "0198c2c5-8f1e-7a3d-9b21-6e4a0d5f1c88"  # id only — binding by name is rejected
```

## Creating and Provisioning

Create with the CLI or REST API (or direct HTTP) and bind by id:

```bash
telnyx-edge storage sqldb create --name links-db
curl -X POST https://api.telnyx.com/v2/storage/sqldbs \
  -H "Authorization: Bearer $TELNYX_API_KEY" -d '{"name": "my-app-db"}'
```

`create` returns `status: pending` immediately; provisioning finishes in 2–11 seconds (a poll loop, not inline). Issue a query while `pending` and the service returns HTTP 409 `Database is not ready`. Poll `get <database-id>` until `provision_ok` rather than sleeping a fixed interval. The **UUID is the only durable handle**. Names match `^[a-z0-9-]{1,255}$`, are unique per organization, and deleting a database frees the name for a new empty database with a different id. Foreign keys are on and enforced (a `REFERENCES` violation fails the statement).

## Two Access Paths, One Primary

| Aspect | `env` binding | REST API and CLI |
|---|---|---|
| Where | Edge function (TypeScript) | Anywhere, any language |
| Auth | Runtime-injected; no key in code | `TELNYX_API_KEY` bearer |
| Shape | `env.DB.prepare(sql).bind(...).all()` | `POST /v2/storage/sqldbs/{id}/actions/query` |
| Use for | Reads/writes on the request path | Schema, migrations, inspection — values via `params`/`--param` |

Both run against the same primary — a row written by a function is returned by the very next `sqldb execute`, and a table created by the CLI is visible to the next request. This makes schema management work before any code ships: create, apply migrations, then deploy.

## Sharing Across Functions and Isolation

Any number of functions can bind the same id; the binding name is a local alias, so one function uses `DB` and another binds the same id as `SHARED`. Coordination is database work: agree on a schema, own it in migrations, and use `batch()` for atomic sequences. Isolation is platform-enforced:
- **DB to DB:** two bindings are separate databases — `env.DB` cannot see `env.DB2`'s tables (`no such table`); no cross-database joins.
- **Org to org:** a database belongs to its creating org; another org's id returns 404 (indistinguishable from nonexistent).

## Runtime API (env binding)

Bind to the imported `env`, not the second argument of `fetch(req, env)` — that argument does not carry storage bindings and `env.DB` is `undefined` at runtime:

```ts
import { env } from "@telnyx/edge-runtime";

export default {
  async fetch(request: Request): Promise<Response> {
    const { results } = await env.DB
      .prepare("SELECT url FROM links WHERE slug = ?")
      .bind(new URL(request.url).pathname.slice(1))
      .all<{ url: string }>();
    return results.length
      ? Response.redirect(results[0].url, 302)
      : new Response("not found", { status: 404 });
  },
};
```

Run `telnyx-edge types` after editing the manifest to generate `telnyx-env.d.ts` (requires `@telnyx/edge-runtime >= 0.9.0`, which first exports `SqlDatabase`). It runs fully offline.

**Key methods:** `prepare(query)` is synchronous and reusable. `bind(...))` returns a new statement (never mutates) and always binds user input. `all()`/`run()` are identical, returning `{ results, success, meta }`. `first()` returns one row or `null` (or a bare value with a column name). `raw()` returns value-arrays; `{ columnNames: true }` prepends a header. `batch([...])` is atomic — all commit or none. `exec(query)` runs a raw script with no bound params, returning `{ count, duration }`.

```ts
const [debited] = await env.DB.batch<{ cents: number }>([
  env.DB.prepare("UPDATE accounts SET cents = cents - ? WHERE id = ? RETURNING cents").bind(500, "a"),
  env.DB.prepare("UPDATE accounts SET cents = cents + ? WHERE id = ?").bind(500, "b"),
]);
```

### Type Conversion

| JS value | Bound as | Read back |
|---|---|---|
| `number` | REAL affinity | `number` |
| `string` | TEXT | `string` |
| `null`/`undefined` | NULL | `null` |
| `ArrayBuffer` | BLOB | `ArrayBuffer` / byte array over REST |
| `boolean`, `bigint`, object, typed array | throws | — |

Store booleans as `0`/`1` and binary as an `ArrayBuffer` (`bytes.buffer`, not the view). A bound number has REAL affinity — it still stores as integer in an `INTEGER` column. Reading an integer over 2^53−1 throws `RangeError`; store large ids and nanosecond timestamps as `TEXT`.

### Reading Writes and Errors

`meta` reports `duration`, `rows_read`, `rows_written`, `last_row_id`, `changes` — but describes the last statement on the shared connection. **Prefer `RETURNING`** for anything you branch on, since it survives concurrency. Every failure rejects with a plain `Error` (no typed class, no error codes); `error.message` is a transport string with the SQLite text embedded — match on the substring. Explicit `BEGIN`/`COMMIT`/`ROLLBACK`/`SAVEPOINT` fail with `SqlTransactionControlError`; use `batch()` instead.

## CLI Reference

`storage sqldb` needs **CLI v0.3.0+**; `export` needs v0.5.0+; local SQLDB (Docker-backed, isolated from deployed data) needs v0.5.12+. Local commands write a short-lived Docker container and never touch production data.

```bash
telnyx-edge storage sqldb list          # --page, --page-size (1–250), newest first
telnyx-edge storage sqldb create --name links-db
telnyx-edge storage sqldb get <id>
telnyx-edge storage sqldb delete <id>   # no name; --yes skips confirmation for CI
```

`create` returns `pending` then `provision_ok`; a `409` is returned while provisioning. `delete` asks to confirm (CI without a terminal errors out) and makes data unreachable through every path — not a guaranteed byte erase; remove the `[storage.sqldb]` block and redeploy dependents.

### Running SQL (`execute`)

Choose exactly one of `--remote` or `--local`, and one of `--command`/`-c` or `--file`/`-f`:

```bash
telnyx-edge storage sqldb execute links-db --remote \
  --command "CREATE TABLE links (id INTEGER PRIMARY KEY, slug TEXT UNIQUE, url TEXT NOT NULL)"
telnyx-edge storage sqldb execute links-db --remote --file ./schema.sql
```

Bind values with `--param` (always a string) or `--param-json` (parses `42`, `true`, `null`, `"text"`); the count must equal the `?` placeholders or the call rejects with `422`. Never combine params with `--file`. BLOBs round-trip as JSON byte arrays (`[9, 8, 7]`); write binary with SQL hex literals (`X'090807'`). A multi-statement script returns the last statement's rows. The whole script must fit under the **~4 MiB** request ceiling (422 `stream too large`, 413 past 8 MiB). `--json` writes to **stderr**.

## Migrations

Numbered `.sql` files tracked in a `sqldb_migrations` table inside the database. `create` is offline; `list` and `apply` take `--remote` or `--local`:

```bash
telnyx-edge storage sqldb migrations create links-db create_links   # → migrations/links_db/0001_create_links.sql
telnyx-edge storage sqldb migrations apply links-db --remote
```

Files are `0001_`, `0002_`… in `migrations/<database>` (non-alphanumerics collapsed to `_`). `apply` submits each file as one script with the recording `INSERT` — each file is **atomic** (a failure rolls it back), but the batch is not: if the 3rd of 5 fails, the first two stay applied. Recover by fixing forward and re-running. **Never edit an applied migration.** Prefer idempotent statements (`CREATE TABLE IF NOT EXISTS`, `INSERT OR IGNORE`). Run migrations from one place; the local ledger under `.telnyx/sqldb/` is separate from the remote one.
