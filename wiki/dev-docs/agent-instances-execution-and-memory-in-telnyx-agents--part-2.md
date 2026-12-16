---
title: Agent Instances, Execution, and Memory in Telnyx Agents
summary: The Telnyx agent model runs one stateful instance per conversation that executes
  a single call at a time under bounded budgets, isolates instance-owned state from
  container-shared resources, and persists only what is written through a hierarchy
  of durable storage, volatile instance fields, shared container state, and long-term
  cross-conversation Agent Memory.
sources:
- url: https://developers.telnyx.com/docs/agents/model/agents-and-conversations
- url: https://developers.telnyx.com/docs/agents/model/execution-model
- url: https://developers.telnyx.com/docs/agents/model/isolation
- url: https://developers.telnyx.com/docs/agents/model/lifecycle
- url: https://developers.telnyx.com/docs/agents/model/memory-model
updated_at: 2026-12-15T16:38:14Z
---

# Agent Instances, Execution, and Memory in Telnyx Agents

*Part 2 of 2 — see also: [Part 1](agent-instances-execution-and-memory-in-telnyx-agents--part-1.md)*

The Telnyx agent model runs one stateful instance per conversation that executes a single call at a time under bounded budgets, isolates instance-owned state from container-shared resources, and persists only what is written through a hierarchy of durable storage, volatile instance fields, shared container state, and long-term cross-conversation Agent Memory.

## Memory Model

The instance, container, and Agent Memory form a three-level hierarchy:

| Memory | Scope | Lifetime | Examples |
|---|---|---|---|
| Storage | The instance | Until the agent is deleted | The message log, the state, the scheduled tasks, the SQL database |
| Instance fields | The instance, while activated | Until eviction, restart or relocation | `this.cache`, anything on `this` that is not storage |
| The container | Every instance placed in it | Until the container is replaced | The filesystem, `/tmp`, module-level variables |

**Storage is the truth.** The message log (`this.messages`), the state (`setState` and `getState`, which merge-patch), the schedule (`queue`, `schedule`, `every`), and the instance's SQL database are written before a call returns and reloaded when the instance next activates, on whatever host that is. Each instance has its own; no instance can read another's.

**Instance fields are a cache.** They are the fastest memory and the least reliable: an instance can be evicted between any two calls. The pattern is to load from storage on activation and never assume the cache is still there.

**The container is neither.** Its filesystem and module-level variables are shared by whichever instances happen to be placed in it, and are gone when an instance moves. Nothing an instance relies on belongs there, and nothing one conversation should hide from another belongs there either; see [Isolation](https://developers.telnyx.com/docs/agents/model/isolation).

Long-term memory across conversations is not any of these. It is [Agent Memory](https://developers.telnyx.com/docs/agents/memory), outside the runtime, keyed by the profile (the caller's number on calls and texts, the sender's address on email, the conversation's name otherwise), read when the instance activates and written after each turn that replied, or at hang-up on a call on the direct engine.
