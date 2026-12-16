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

*Part 2 of 2 — see also: [Part 1](telnyx-edge-compute-sql-databases--part-1.md)*

SQL Databases are standalone SQLite instances (stock SQLite 3.51.3, addressed by UUID) that live outside any edge function but are reachable from bound functions via the `env` binding plus the REST API and `telnyx-edge` CLI — all sharing one primary so writes serialize with no replica lag. Each database must be provisioned before use, reached through the env binding, CLI, or REST, and managed through versioned migrations.

## Export and Import

`export` dumps schema and/or data to `.sql` up to **4 GiB** (CLI v0.5.15+, via Cloud Storage). `import` restores dumps up to **100 MiB** (v0.5.16+):

```bash
telnyx-edge storage sqldb export links-db --remote --output ./database.sql
telnyx-edge storage sqldb import links-db --file ./database.sql
```

`--no-data`/`----no-schema` select schema-only/data-only (not both). Databases with virtual tables (e.g. FTS5) cannot export; the dump is not a point-in-time snapshot. Import validates the whole dump first, then applies in atomic batches — but the overall import is not atomic, so review state on failure. Use import for dumps larger than the ~4 MiB `execute --file` ceiling.

## Limits

| Limit | Value | Past it |
|---|---|---|
| Database size | 1 GiB | Writes fail (full-disk style) |
| Bound value | 2 MiB | `SqlParameterTooLargeError`, before run |
| Params per statement | 32,766 | SQLite variable limit |
| SQL script (REST/CLI/migrations) | ~4 MiB | 422 `stream too large`; 413 past 8 MiB |
| Rows per statement | ~4 MiB | `ResourceExhausted` error |
| Export | 4 GiB | — |
| Import | 100 MiB | — |

Values produced inside SQL (e.g. `randomblob(100000000)`) are not bound and never checked. Keep large payloads (images, archives, model weights) in [object storage](https://developers.telnyx.com/docs/cloud-storage) and bind the key. Simple statements warm-average ~10 ms; a 5,000-row read ~160 ms — page large sets instead of selecting them whole.

## Quick Start Walkthrough

1. **Create** a database and poll `get <id>` until `provision_ok`.
2. **Schema** via `execute <id> --remote --command "..."` or `--file schema.sql`.
3. **Types**: `npm install @telnyx/edge-runtime` (>= 0.9.0) then `telnyx-edge types`.
4. **Bind** in `telnyx.toml` (`[storage.sqldb.DB]` with `id`).
5. **Write** the function using imported `env` (see Runtime API example).
6. **Ship and call**: `telnyx-edge ship` prints host `https://{name}-{id}.telnyxcompute.com`.
7. **Query without deploying**: `execute <id> --remote --command "SELECT ..."`.

## Storage Surfaces Compared

| | SQL Database | [KV](https://developers.telnyx.com/docs/edge-compute/kv) | [Per-actor SQL](https://developers.telnyx.com/docs/edge-compute/stateful-actors/guides/storage/sql) |
|---|---|---|---|
| Model | Relational, full SQL | Key → opaque bytes | Relational, full SQL |
| Scope | Shared by bound functions | One global namespace | Private per actor instance |
| Reached from | Any bound function, CLI, REST | Any function, CLI, REST | One actor instance only |
| Shape | `await env.DB.prepare(...).all()` | `await env.KV.get(key)` | `ctx.storage.sql.exec(...)` — sync |
| Concurrency | One primary; serialized | Last-write-wins per key | Actor instance is the lock |
| Use for | Relational data, many readers | Key lookups, read-heavy | One entity's private state |

Per-actor SQLite is private per instance — no CLI, no REST, no cross-instance joins. A SQL database is queryable everywhere, but no caller holds it exclusively; concurrent callers interleave, and `batch()` provides atomicity rather than held locks.

## Related

- [Runtime API reference](https://developers.telnyx.com/docs/edge-compute/sqldb/reference/sql-database) — methods, type conversion, errors
- [CLI reference](https://developers.telnyx.com/docs/edge-compute/reference/cli) — full `telnyx-edge` surface
- [Edge Compute Limits](https://developers.telnyx.com/docs/edge-compute/platform/limits)
- [Stateful Actor SQL](https://developers.telnyx.com/docs/edge-compute/stateful-actors/guides/storage/sql) — private per-instance SQLite
