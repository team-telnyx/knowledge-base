---
title: Agent Harness Ports and Browser Tools
summary: Reference for the Agent Harness ports (events, identity, messages, sql, state,
  tasks, version) built by the runtime adapter from the protected host members of
  the Agent class, plus the browserTools() suite for driving Agent Browser within
  a harness run.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/events
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/identity
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/messages
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/sql
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/state
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/tasks
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/version
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/tools/browser
updated_at: 2026-12-15T16:34:35Z
---

# Agent Harness Ports and Browser Tools

*Part 1 of 2 — see also: [Part 2](agent-harness-ports-and-browser-tools--part-2.md)*

Reference for the Agent Harness ports (events, identity, messages, sql, state, tasks, version) built by the runtime adapter from the protected host members of the Agent class, plus the browserTools() suite for driving Agent Browser within a harness run.

## Overview

[The runtime adapter](/docs/agent-sdk/harness-sdk/adapters/runtime#on-the-agent-runtime) builds each port from `host`, which carries the protected members of the `Agent` class. Every port is exposed as an `Object.freeze`-d object so the agent cannot mutate its surface. Ports are read-only views over the runtime SDK's own state and methods.

## Events Port

```ts
const events = Object.freeze({
  emit: (type, payload) => host.events.emit(type, payload),
  read: (afterSeq, limit) => host.events.read(afterSeq, limit),
  count: () => host.events.count(),
});
```

- `emit()` calls [`this.events.emit()`](/docs/agent-sdk/interface/events#emit), assigning the event's `seq` and writing its row in one commit.
- `read()` calls [`this.events.read()`](/docs/agent-sdk/interface/events#read). `afterSeq` is exclusive; only retained events are returned.
- `count()` calls [`this.events.count()`](/docs/agent-sdk/interface/events#count) — the number of events ever emitted, including those already pruned.
- [`StoredEvent`](/docs/agent-sdk/interface/events#storedevent) is the runtime SDK's own type.

## Identity Port

```ts
identity: Object.freeze({ id: host.id }),
```

- `id` is [`this.ctx.id`](/docs/agent-sdk/interface/ctx), the id the Agent Runtime assigned to the instance.

## Messages Port

```ts
const last = ((count) => count === undefined ? host.messages.last() : host.messages.last(count));
const messages = Object.freeze({
  append: (message) => host.messages.append(message),
  appendMany: (batch) => host.messages.appendMany(batch),
  all: () => host.messages.all(),
  last,
  count: () => host.messages.count(),
});
```

- `append()` calls [`this.messages.append()`](/docs/agent-sdk/interface/messages#append), assigning the message's `seq` and writing its row in one commit.
- `appendMany()` calls [`this.messages.appendMany()`](/docs/agent-sdk/interface/messages#appendmany), committing the whole batch together.
- `all()` calls [`this.messages.all()`](/docs/agent-sdk/interface/messages#all), returning the whole history in order.
- `last()` calls [`this.messages.last()`](/docs/agent-sdk/interface/messages#last), with the count when given.
- `count()` calls [`this.messages.count()`](/docs/agent-sdk/interface/messages#count). The log is append-only, so the count is also the `seq` of the last message.
- [`AgentMessage`](/docs/agent-sdk/interface/messages#agentmessage) and [`StoredMessage`](/docs/agent-sdk/interface/messages#storedmessage) are the runtime SDK's own types.

## SQL Port

```ts
sql: Object.freeze({
  exec(query, ...bindings) { return host.sql.exec(query, ...bindings); },
  transactionSync(fn) { return host.transactionSync(fn); },
}),
```

- `exec()` calls `exec()` on [`this.ctx.storage.sql`](/docs/agent-sdk/interface/ctx) — the instance's own SQLite database. It rejects transaction-control statements such as `BEGIN`.
- `transactionSync()` calls `this.ctx.storage.transactionSync()`. If its function throws, every statement the function ran is rolled back.

## State Port

```ts
const state = Object.freeze({
  get: () => host.getState(),
  merge: (patch) => host.mergeState(patch),
  replace: (next) => host.replaceState(next),
});
```

- `get()` calls [`getState()`](/docs/agent-sdk/interface/getState). Until state is written, it returns [`initialState()`](/docs/agent-sdk/interface/initialState).
- `merge()` calls [`setState()`](/docs/agent-sdk/interface/setState), which `host` carries as `mergeState`. The patch follows RFC 7396, so `null` deletes a key.
- `replace()` calls [`replaceState()`](/docs/agent-sdk/interface/replaceState). Nothing of the previous state survives.
- `merge()` and `replace()` run the class's [`onStateChanged()`](/docs/agent-sdk/interface/onStateChanged) after the write commits.

## Tasks Port

```ts
const tasks = Object.freeze({
  delivery: "at-least-once",
  queue: async (method, payload, scheduleOptions) => host.queue(method, payload, scheduleOptions),
  schedule: async (delaySeconds, method, payload, scheduleOptions) => host.schedule(delaySeconds, method, payload, scheduleOptions),
  every: async (intervalSeconds, method, payload, scheduleOptions) => host.every(intervalSeconds, method, payload, scheduleOptions),
  cancel: (id) => host.cancelSchedule(id),
  list: () => host.listSchedules(),
});
```

- `queue()` calls [`queue()`](/docs/agent-sdk/interface/queue) — a task due at once.
- `schedule()` calls [`schedule()`](/docs/agent-sdk/interface/schedule) — a task due after a delay.
- `every()` calls [`every()`](/docs/agent-sdk/interface/every) — a task recurring at an interval.
- `cancel()` calls [`cancelSchedule()`](/docs/agent-sdk/interface/cancelSchedule), removing a pending task.
- `list()` calls [`listSchedules()`](/docs/agent-sdk/interface/listSchedules), returning a [`TaskRecord`](/docs/agent-sdk/interface/listSchedules#taskrecord) for every pending task.
- With a stable `id` in [`ScheduleOptions`](/docs/agent-sdk/interface/schedule#scheduleoptions), a call to `queue()`, `schedule()` or `every()` replaces the pending task with that id.
- `delivery` declares the scheduler's own guarantee: a task survives crashes and restarts and can be delivered more than once.
- The harness's task names begin with `__telnyx_agent_harness_` and name no method of the class, so they reach [`onTask()`](/docs/agent-sdk/interface/onTask) — its default does nothing and counts the task as delivered.

## Version Port

```ts
import { AGENT_HARNESS_PORTS_VERSION } from "./ports.js";
// …
version: AGENT_HARNESS_PORTS_VERSION,
```

`version` is taken from the constant `AGENT_HARNESS_PORTS_VERSION`. No member of the `Agent` class is involved.
