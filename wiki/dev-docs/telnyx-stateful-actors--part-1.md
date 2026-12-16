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

*Part 1 of 2 — see also: [Part 2](telnyx-stateful-actors--part-2.md)*

A stateful actor is a single-threaded server that owns the state of one entity. The platform runs one instance per name, routes every call to it, runs methods one at a time, and persists writes. Covers the concept, four runtime guarantees, API surface (context, storage, namespace, stubs), naming and addressing, alarms, lifecycle, errors, and patterns.

## What Are Stateful Actors

A **stateful actor** is a single-threaded server that owns the state of one entity — one user, one cart, one call leg, one chat room. You write it as a TypeScript class; the platform runs **one instance per name**, routes every call for that name to that instance, runs your methods **one at a time**, and **persists** what you write. Two words used precisely: the **actor** is the class you ship (`Account`); an **instance** is its per-name materialization (`idFromName("acct_123")` reaches the `acct_123` instance).

```ts
import { StatefulActor } from "@telnyx/edge-runtime";

export class Account extends StatefulActor {
  async debit(amount: number): Promise<{ ok: boolean; balance: number }> {
    const balance = (await this.ctx.storage.get<number>("balance")) ?? 0;
    if (balance < amount) return { ok: false, balance };
    await this.ctx.storage.put("balance", balance - amount);
    return { ok: true, balance: balance - amount };
  }
}
```

## Runtime Guarantees

1. **One instance per name** — `idFromName("acct_123")` routes every call to a single owner; no two hosts run it at once.
2. **One call at a time** — single-threaded dispatch. No locks, no races inside an instance.
3. **Durable before reply** — a method's result isn't returned until the writes it made are persisted.
4. **Memory is a cache** — only what you write to `storage` survives eviction or restart.

## Project Structure and Configuration

A project ships from **one module exporting two things**: the actor class and a `fetch` handler, wired together by a binding in `telnyx.toml`.

```toml
name = "account-svc"
main = "src/index.ts"
compatibility_date = "2026-05-01"

actors
binding = "ACCOUNT"    # the property on env — your handle
type    = "Account"    # the class to instantiate per name
```

| Field | Meaning |
|---|---|
| `name` | Function name |
| `main` | Entry module exporting `default { fetch }` and the actor class |
| `compatibility_date` | Runtime compatibility pin |
| `actors binding` | Property on `env` |
| `actors type` | Class name to instantiate per name |
| `actors env_vars` | Optional env vars for this actor type, read via `process.env` |

Constraints: `binding` and `type` must be identifiers without `__`; `type` ≤ 32 chars and may not start with `telnyx`. Binding names must be unique. `SECRETS` is reserved when a `secrets` block exists. An actor type's environment layers `[env_vars.shared]` → `[env_vars.actor]` → `actors env_vars` (later wins). Secrets go through `secrets` bindings, not here.

## Addressing and Naming

You name an instance to get a stub and call methods on it:

```ts
env.ACCOUNT.idFromName("acct_123")  // deterministic — same name, same instance
env.ACCOUNT.newUniqueId()           // random — mints a fresh identity
```

- **`idFromName(name)`** is deterministic: same `name` always → same instance. Pick a stable identity (CRM id, session id, room id, or phone number with leading `+` stripped). **Names** may contain ASCII letters, digits, `-`, `_`, `.`, `:`, and spaces.
- **`newUniqueId()`** mints a fresh, unguessable instance; store `stub.id` if you'll need to reach it again. **Currently fails at call time** on the platform (known issue) — mint an identity yourself and pass it to `idFromName`.

For names containing `:` or spaces, encode with the Agent SDK's `encodeAgentName` first; `.` and `..` are unaddressable; the 225-char cap is on the **escaped id**, validated by `encodeAgentName` but not by `idFromName` directly. `locationHint` is a first-touch-only placement hint.

## Actor Namespace and Stubs

`env.<BINDING>` is an `ActorNamespace`; `idFromName`/`newUniqueId` return an `ActorStub`:

```ts
interface ActorNamespace {
  idFromName(name: string, options?: IdFromNameOptions): ActorStub;
  newUniqueId(options?: IdFromNameOptions): ActorStub;
}

interface ActorStub {
  readonly id: string;
  fetch(req: Request): Promise<Response>;
  // + your subclass's public methods
}
```

`telnyx-edge types` generates typing for `env.<BINDING>` against your class. To hand-roll (needed for [shared-actor references](https://developers.telnyx.com/docs/edge-compute/stateful-actors/shared-actors)):

```ts
type AccountStub = ActorStub & Pick<Account, "debit">;
interface AccountNamespace extends ActorNamespace {
  idFromName(name: string): AccountStub;
}
interface Env { ACCOUNT: AccountNamespace }
```

## Actor Context

`this.ctx` (`ActorContext`) holds identity, storage, alarm, init, and WebSocket connections:

```ts
interface ActorContext {
  readonly id: string;             // the name passed to idFromName
  readonly storage: ActorStorage;  // per-key persistent storage
  blockConcurrencyWhile<T>(fn: () => Promise<T>): Promise<T>;  // 30s budget
  setAlarm(when: number): Promise<void>;  // alias for ctx.storage.setAlarm
  count(): number;                 // live WebSockets on this instance (sync)
  broadcast(data: string | ArrayBuffer | ArrayBufferView): number;
}
```

`ctx.blockConcurrencyWhile(fn)` gates all other calls until init finishes (30s budget; exceeds it → `BlockConcurrencyTimeoutError` + retry). `ctx.count()` and `ctx.broadcast(data)` are instance-scoped, callable from any handler.

## Base Class and Dispatch Rules

`StatefulActor` is the base class you extend. The runtime constructs instances and wires `this.ctx`/`this.env`:

```ts
export class Account extends StatefulActor {
  async debit(amount: number): Promise<{ ok: boolean; balance: number }> {
    const balance = (await this.ctx.storage.get<number>("balance")) ?? 0;
    if (balance < amount) return { ok: false, balance };
    await this.ctx.storage.put("balance", balance - amount);
    return { ok: true, balance: balance - amount };
  }
}
```

- **Public methods are RPC-callable** — declare them `async`.
- Methods starting with `_` are internal helpers, **not** RPC-exposed. TypeScript's `private` does **not** stop remote calls — use the `_` prefix.
- `fetch(req)`, `alarm(info)`, `webSocket(ws, req)`, the constructor, and base-class methods are special — not auto-RPC.
- Methods have a **30s wall-clock budget**; exceeding it fails with `ActorMethodTimeoutError`.

### Special Handlers

`fetch` overrides the default 404 response. `alarm(info)` overrides the no-op alarm handler. `webSocket(ws, req)` has **no default** — declaring it is the opt-in for sockets; an actor without it closes upgrades with `1011` (reason: `actor has no webSocket handler`):

```ts
export class Room extends StatefulActor {
  async webSocket(ws: WebSocket, req: Request): Promise<void> {
    ws.on("message", async (data, isBinary) => {
      const seq = ((await this.ctx.storage.get<number>("seq")) ?? 0) + 1;
      await this.ctx.storage.put("seq", seq);
      ws.send(JSON.stringify({ echo: String(data), seq }));
    });
  }
}
```

Register listeners **before** `webSocket()` returns; frames arriving before return are buffered and replayed. Socket events share the instance's single-threaded dispatch, each under the 30s budget. See [WebSockets](https://developers.telnyx.com/docs/edge-compute/stateful-actors/websockets) for the full contract.
