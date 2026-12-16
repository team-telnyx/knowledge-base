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

*Part 1 of 2 — see also: [Part 2](agent-instances-execution-and-memory-in-telnyx-agents--part-2.md)*

The Telnyx agent model runs one stateful instance per conversation that executes a single call at a time under bounded budgets, isolates instance-owned state from container-shared resources, and persists only what is written through a hierarchy of durable storage, volatile instance fields, shared container state, and long-term cross-conversation Agent Memory.

## Conversations as Instances

The conversation is the unit of state and serialization: an instance of the agent's class. The last segment of the address names it, and every call to that name, from any channel and any host, reaches the same instance with the same message log, state, and scheduled work.

| Entry Point | Conversation Address |
|---|---|
| A text | The sender's number (one instance per phone, kept across texts) |
| A call | The call's id (a new instance per call) |
| An email | `email-<thread id>` (one instance per thread) |
| The browser page | `web-<id>`, minted by the browser and kept in local storage |
| `invoke`, `chat`, `rpc` | The `--conversation` value; a `chat` without one gets a fresh `session-<id>` |

Two texts from one number land on the same instance; two calls from one phone are two instances. What joins a caller's conversations is [Agent Memory](https://developers.telnyx.com/docs/agents/memory), not the instance.

## One Call at a Time

An instance runs one method call at a time to completion before the next starts. A second text while a reply is being produced waits its turn, which is why read-modify-write patterns such as `messages.add` then `queue` are safe without locks. Different conversations run in parallel on whatever containers the platform placed them.

## Execution Rules

Four stateful-actor rules govern how code runs on an instance; a class that respects them needs no locks and gets retries from the scheduler:

1. **One call at a time per instance.** Each method runs to completion before the next starts; `messages.add` followed by `queue` can never race another call on the same conversation. Different instances run in parallel.
2. **Two budgets.** An inbound call, RPC, or webhook runs under a 30-second wall-clock budget by default — enough to record a message, not a model round-trip with tools. Queued and scheduled tasks run in the instance's alarm handler with a 15-minute budget and retry on failure up to 5 times. The turn therefore lives in a task:
   ```ts
   async receive(text: string, from: string): Promise<void> {
     await this.messages.add("user", text);
     await this.queue("process");          // returns at once; the budget is met
   }

   async process(): Promise<void> {        // minutes, retried
     // the model, the tools, the reply
   }
   ```
3. **Writes land before the caller hears back.** When a method returns, the runtime holds the response until every write it issued — to the message log, state, schedule, or SQL database — has been flushed. A caller never observes a result built on an unflushed write.
4. **Only what was written survives.** An instance may be evicted, restarted, or relocated between any two calls; its fields vanish, its storage does not. Under `dev`, calls and tasks run in one process and the budgets, retry backoff, and restart recovery are only approximated. The [Stateful Actors execution model](https://developers.telnyx.com/docs/edge-compute/stateful-actors/concepts/execution-model) states these rules for any actor.

## Isolation

An agent's instances, one per conversation, run inside containers of the agent's code. Each instance lives in exactly one container at a time: placed on first touch, possibly relocated, and addressed by name, never by location. Which instances share a container is the platform's choice, so no instance can rely on being alone or on company.

Within a container, everything is shared by the instances in it: CPU, memory, the filesystem (including the writable working directory and `/tmp`), environment variables, secrets and bindings, the code, any module-level variable, and the outbound network identity.

What each instance owns — and no other instance can see — is its storage and SQL database, its message log, event log, and scheduled tasks, its in-flight run, pending approvals, and WebSocket connections, and its turn. There is no virtual machine per conversation; isolation is logical — its own state and serialized calls. Anything that executes in a container (a shell command, a file written to `/tmp`, a module-level cache) is visible to whichever other conversations of that agent share it and is gone when the instance moves; per-conversation compute is what the sandbox on the [Tools](https://developers.telnyx.com/docs/agents/tools) roadmap is for.

| Agent Artifact | Runtime Artifact | Scope |
|---|---|---|
| The project, `agent.json` | One function, the entry point, and one actor type | The agent |
| `<conversation>` in the address | One instance of the actor type | The conversation |
| Secrets | The function's bindings | The agent, shared by every instance |
| The class and its dependencies | The actor type's code | The agent, shared by every instance |
| The memory profile | Agent Memory, outside the runtime, keyed by the profile | Across conversations |

## Lifecycle

None of this is managed by the user, and none of it loses data:

| Moment | What Happens |
|---|---|
| First touch | The first call to a name brings the instance up, wherever the platform has room, and routes the call to it. |
| Busy | The instance stays in memory between calls that follow each other closely. |
| Idle | The instance may be removed from memory to free resources; its storage stays. |
| Next call | The instance is activated again, from storage, on the same or another host. |
| Deploy or host failure | The instance is torn down and re-created from storage. |

### What Survives

Only what was written survives: the message log, the state, the scheduled tasks, and the SQL database. Instance fields such as `this.cache` are a cache that vanishes on eviction, restart, or relocation, so a class loads from storage on activation and never assumes the cache is still there.

### What Does Not Expire

A conversation has no idle timeout and no maximum lifetime. Its instance comes and goes; the conversation stays until the agent is deleted. A scheduled task set for next week fires next week, on whatever instance is activated for it. One conversation cannot be ended on its own; see [Limitations](https://developers.telnyx.com/docs/agents/deploy-and-operate#limitations).
