---
title: Telnyx Stateful Actors
summary: A stateful actor is a single-threaded server that owns the state of one entity.
  The platform runs one instance per name, routes every call to it, runs methods one
  at a time, and persists writes. Covers the concept, four runtime guarantees, API
  surface (context, storage, namespace, stubs), naming and addressing, alarms, lifecycle,
  errors, and patterns.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/alarms
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/api-reference
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/api-reference/base
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/api-reference/configuration
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/api-reference/context
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/api-reference/errors
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/api-reference/namespace
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/api-reference/storage
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/api-reference/stub
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/concepts/addressing
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/concepts/execution-model
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/concepts/how-it-works
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/concepts/lifecycle
- url: https://developers.telnyx.com/docs/edge-compute/stateful-actors/guides/project-structure
updated_at: 2026-12-15T16:02:46Z
---

# Telnyx Stateful Actors

*Part 2 of 2 — see also: [Part 1](telnyx-stateful-actors--part-1.md)*

A stateful actor is a single-threaded server that owns the state of one entity. The platform runs one instance per name, routes every call to it, runs methods one at a time, and persists writes. Covers the concept, four runtime guarantees, API surface (context, storage, namespace, stubs), naming and addressing, alarms, lifecycle, errors, and patterns.

## Actor Storage

`this.ctx.storage` (`ActorStorage`) is per-key persistent storage. **A turn that returns successfully is persisted** — all writes commit atomically at end-of-turn; a turn that throws commits nothing.

```ts
interface ActorStorage {
  get<T>(key: string): Promise<T | undefined>;
  put<T>(key: string, value: T): Promise<void>;
  delete(key: string): Promise<boolean>;
  list<T>(options?: ListOptions): Promise<Map<string, T>>;
  deleteAll(): Promise<void>;  // does NOT clear the alarm
  transaction<T>(fn: (txn) => Promise<T>): Promise<T>;
  transactionSync<T>(fn: () => T): T;  // synchronous SQL transactions
  readonly sql: SqlStorage;  // per-actor embedded SQLite
  setAlarm(when: number): Promise<void>;
  getAlarm(): Promise<number | null>;
  deleteAlarm(): Promise<void>;
}
```

Key behaviors: **lazy per `get`** (no preload on activation), **read-your-writes**, **per-actor serialization** (effective ACID per instance), **codec round-trip** (JSON natives + `Date`/`Map`/`Set`/typed arrays/`BigInt`/`RegExp`; functions/circular/promises rejected with `CodecError`), and `__telnyx_` keys are reserved.

`list()` returns lexicographically ordered `Map<string, T>`. `transaction(fn)` is an atomic batch (throwing it fails the turn with `ActorOutputGateError`). `ctx.storage.sql` is synchronous embedded SQLite — see [SQL storage](https://developers.telnyx.com/docs/edge-compute/stateful-actors/guides/storage/sql). `transactionSync(fn)` runs synchronously and must not be async; a thrown `transactionSync` does not poison the turn.

## Alarms

Every actor has a **single per-instance alarm** — a one-shot timer for deferred work without an external scheduler.

| What | How |
|---|---|
| Set/replace | `await this.ctx.storage.setAlarm(when)` — ms since epoch |
| Read | `await this.ctx.storage.getAlarm()` → `number \| null` |
| Clear | `await this.ctx.storage.deleteAlarm()` |
| Alias | `await this.ctx.setAlarm(when)` |

Setting replaces the previous time. `alarm(info)` is just another method call with the same single-threaded guarantee — no lock needed.

### Delivery Contract

`AlarmInfo` has `retryCount` (0 on first delivery; increments on retry) and `isRetry` (true when `retryCount > 0`):

- **At-least-once**. Make writes idempotent — re-check state before applying effects.
- **3 retries ~1s apart.** 4 attempts total, then the alarm is deleted silently.
- **15-minute time budget** for `alarm()` (larger than the 30s method budget). Checkpoint progress and schedule the next alarm before hitting the limit.
- **`deleteAll()` does not clear the alarm.** Decommission with `deleteAlarm()` first, then `deleteAll()`.

### Patterns

- **TTL / expiry** — set alarm on creation; check and delete (or reset) on fire.
- **Retry backoff** — use alarms for flaky external calls with growing intervals.
- **Session timeout** — push the alarm out on each touch; it fires only if idle past the window.
- **Coalesced drain** — use the single alarm as a flush trigger.

## Errors

| Error | Meaning |
|---|---|
| `BlockConcurrencyTimeoutError` | `ctx.blockConcurrencyWhile` callback exceeded 30s |
| `ActorOutputGateError` | Storage write rejected after method returned; or a `transaction` callback threw |
| `ActorMethodTimeoutError` | RPC method exceeded 30s; instance is not torn down |
| `ActorFetchTimeoutError` | `fetch(req)` handler exceeded 30s |
| `CodecError` | Argument, return value, or storage value couldn't be serialized |

On the caller side, a failed stub call rejects with an `Error` whose `name` identifies the cause (`ActorMethodError`, `ActorPrivateMethodError`, `ActorUnknownMethodError`). Branch on `err.name` to distinguish.

## Lifecycle and Placement

An instance is **activated on demand**, kept warm while busy, evicted when idle, and can be restarted or relocated at any time. Only `storage` survives.

- **Activated on demand** — first call to a name brings it up.
- **Evicted when idle** — between calls, removed from memory; re-activated on next call.
- **Scales to zero** — idle instances sleep (except those with open WebSockets); first request pays a cold start. Sleeping instances don't accrue active seconds.
- **Alarms wake sleeping instances** — this is the one trigger beyond requests that wakes a scaled-to-zero instance.
- **Restarted on deploy or host failure.**

In-memory state (`this.x`) is a **cache** that vanishes on eviction/restart/relocation. `storage` is the **truth**. Load from `storage` once on activation and cache in memory; never assume the cache persists.

## How It Works

A stateful actor is a single-threaded server with durable, flush-before-ack storage, one per entity name — that the platform shards, routes, and restarts for you. Mapping from first principles:

| Mechanism | Hand-rolled in C | Stateful actor |
|---|---|---|
| Serialization | `pthread_mutex` per account | one thread per name — no lock to forget |
| Durable before reply | append + `fsync` before ack | method returns ⇒ writes flushed |
| Truth vs cache | snapshot + log on disk | `ctx.storage`; instance fields are cache |
| Reaching one account | in-process map; shard router | `idFromName(name)` → one owner |
| Parallelism | per-account locks | separate instance per name |
| Recovery | load snapshot, replay log | runtime restarts; storage durable |
| Scheduling | `timerfd` + timer wheel | `setAlarm` + `alarm()` handler |

## Related Resources

- [Shared Actors](https://developers.telnyx.com/docs/edge-compute/stateful-actors/shared-actors)
- [Bindings](https://developers.telnyx.com/docs/edge-compute/runtime/bindings)
- [KV](https://developers.telnyx.com/docs/edge-compute/kv)
- [Execution Model](https://developers.telnyx.com/docs/edge-compute/stateful-actors/concepts/execution-model)
- [How It Works](https://developers.telnyx.com/docs/edge-compute/stateful-actors/concepts/how-it-works)
- [SQL Storage](https://developers.telnyx.com/docs/edge-compute/stateful-actors/guides/storage/sql)
- [When to Use](https://developers.telnyx.com/docs/edge-compute/stateful-actors/guides/when-to-use)
