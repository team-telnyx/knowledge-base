---
title: Telnyx Agent SDK Interface Reference
summary: A reference guide to the Telnyx Agent SDK interface methods, including agent
  lifecycle, event handling, scheduling, state management, and runtime utilities.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/interface/alarm
- url: https://developers.telnyx.com/docs/agent-sdk/interface/attachments
- url: https://developers.telnyx.com/docs/agent-sdk/interface/authorize
- url: https://developers.telnyx.com/docs/agent-sdk/interface/cancelSchedule
- url: https://developers.telnyx.com/docs/agent-sdk/interface/children
- url: https://developers.telnyx.com/docs/agent-sdk/interface/connectionEngine
- url: https://developers.telnyx.com/docs/agent-sdk/interface/constructor
- url: https://developers.telnyx.com/docs/agent-sdk/interface/ctx
- url: https://developers.telnyx.com/docs/agent-sdk/interface/despawn
- url: https://developers.telnyx.com/docs/agent-sdk/interface/destroy
- url: https://developers.telnyx.com/docs/agent-sdk/interface/env
- url: https://developers.telnyx.com/docs/agent-sdk/interface/events
- url: https://developers.telnyx.com/docs/agent-sdk/interface/every
- url: https://developers.telnyx.com/docs/agent-sdk/interface/fetch
- url: https://developers.telnyx.com/docs/agent-sdk/interface/getState
updated_at: 2026-12-15T16:35:11Z
---

# Telnyx Agent SDK Interface Reference

A reference guide to the Telnyx Agent SDK interface methods, including agent lifecycle, event handling, scheduling, state management, and runtime utilities.

## Overview

The Telnyx Agent SDK provides a set of interfaces for building managed agents. This page consolidates documentation for key interface methods and components.

## Agent Lifecycle Methods

- `alarm()` — Triggers an alarm signal for the agent.
- `authorize()` — Handles authorization logic. The `Agent` subclass default defers to the host's `authorize` when set, and grants `["read", "rpc"]` without one. See The Streams for more details.
- `cancelSchedule()` — Cancels a previously scheduled task.
- `despawn()` — Removes the agent from the active context.
- `destroy()` — Cleans up resources and terminates the agent.
- `every()` — Registers a recurring action.

## Constructor

`constructor()` initializes an agent with type parameters:

| Parameter | Constraint | Default | Meaning |
|---|---|---|---|
| `E` | `extends Env` | `Env` | Bindings typed as `this.env`. |
| `State` | `extends Record<string, unknown>` | `Record<string, unknown>` | Shape of persistent state. |

Accepts an `AgentOptions` object.

## State Management

- `getState()` — Retrieves current persistent state.
- `env` — Typed access to environment bindings.

## Event Handling

The `events` interface includes:

- `emit()` — Emits a new event.
- `read()` — Reads events from the log.
- `count()` — Counts stored events.
- `new EventLog()` — Creates an event log instance.

Related types: `StoredEvent`, `EventLogOptions`.

## Runtime Utilities

- `children()` — Returns child references (`ChildRef`).
- `connectionEngine` — Manages connection-level logic.
- `ctx` — Provides agent context during execution.
- `fetch()` — Performs HTTP requests within the agent.

## Attachments

`attachments` defines the `AgentAttachments` interface for handling file or data attachments.

## Example Snippet

```typescript
const agent = new Agent<{ State: Record<string, unknown> }>();
await agent.every("myTask", () => { /* recurring logic */ });
```

For full API details, see the [Telnyx Agent SDK documentation](https://developers.telnyx.com/docs/agent-sdk/interface).
