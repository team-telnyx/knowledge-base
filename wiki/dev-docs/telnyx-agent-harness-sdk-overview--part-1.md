---
title: Telnyx Agent Harness SDK Overview
summary: The Telnyx Agent Harness SDK wraps an Agent Runtime instance with a durable,
  task-based run lifecycle. It exposes run operations (run, turn, status, list, recover),
  persistence for runs and steps, plug-ins for middleware, scheduling and a virtual
  workspace, and a ports contract that isolates the harness from the raw agent storage
  and environment.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/list
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/recover
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/run
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/status
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/turn
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/persistence/run-ledger
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/persistence/step-context
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/plug-ins/middleware
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/plug-ins/scheduling
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/plug-ins/workspace
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/activation
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/authorization
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/clock
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/environment
updated_at: 2026-12-15T16:34:49Z
---

# Telnyx Agent Harness SDK Overview

*Part 1 of 2 — see also: [Part 2](telnyx-agent-harness-sdk-overview--part-2.md)*

The Telnyx Agent Harness SDK wraps an Agent Runtime instance with a durable, task-based run lifecycle. It exposes run operations (run, turn, status, list, recover), persistence for runs and steps, plug-ins for middleware, scheduling and a virtual workspace, and a ports contract that isolates the harness from the raw agent storage and environment.

## Core Run Operations

The harness manages a run through five operations, each a page of its own:

- run() — begins a new run.
- turn() — advances an existing run by one turn and returns a `HarnessTurnResult` with `HarnessUsage`.
- status() — reports the run's `HarnessRunStatus`.
- list() — enumerates runs via `HarnessRunListOptions`.
- recover() — re-enqueues a run's task after an interruption, leaving a single pending task.

## Run Statuses

A run passes through the values of `HARNESS_RUN_STATUSES`. `failed` runs carry a `failureCode` such as `HARNESS_STEP_LIMIT`; `canceled` runs end via `cancel()`; `outcome_unknown` marks an interruption during an in-flight tool call.

| Status | Meaning |
|---|---|
| `accepted` | Admitted, and waiting for its task. |
| `running` | Executing in a task. |
| `awaiting_approval` | Paused on a tool call that needs approval. |
| `resume_pending` | Its approvals decided, and waiting for the task that continues it. |
| `completed` | Finished, with its reply in the message log. |
| `failed` | Ended by an error, which `failureCode` classifies, such as `HARNESS_STEP_LIMIT`. |
| `canceled` | Ended by `cancel()`. |
| `outcome_unknown` | Interrupted or canceled while a tool call was under way. |

## Turn Model

Each `turn()` walks the run one step at a time: a `HarnessStep` may raise a typed error — `HarnessStepLimitError`, `HarnessProviderError`, `HarnessToolOutputError`, `HarnessCancellationError`, or `HarnessObserverError`. `HarnessProviderError` carries `HarnessProviderDiagnostics`; `turn()` itself can raise `HarnessStepLimitError`, `HarnessProviderError`, `HarnessToolOutputError`, `HarnessCancellationError`, and `HarnessObserverError`. `HarnessTurnOptions` configures a turn and `HarnessTurnResult` is what it returns.

## Persistence

The harness durably records runs and steps through the per-instance SQL port — `this.ctx.storage.sql` — isolated behind `ports.sql` (`exec`, `transactionSync`). A schema is established by `ensureHarnessDurabilitySchema()` inside one `transactionSync()`; any migration that throws rolls back whole. Tables are named with the `__telnyx_agent_harness_` prefix and share the database with the instance's own tables.

- createHarnessRunLedger() — persists runs and enqueues a task (`__telnyx_agent_harness_run`) that reaches `onTask()` and is handed to `dispatch()`. `accept()` queues the run's task only after the run's row commits; `recover()` queueing again leaves a single pending task. The ledger recognises `HarnessRunLedger`, `HarnessRunLedgerOptions`, `HarnessCheckpoint`, `HarnessInjectedCrash`, and `HarnessApprovalPause` (which suspends on an approval).
- createHarnessStepContext() — wraps a step's function in `transactionSync()`, inserting a `prepared` row then updating it to `completed` with the serialized output. Helpers include `serializeStepOutput()`, `isToolOutputSerializationFailure()`, and `HarnessStepOutputSerializationError`; options and outputs are `HarnessStepContext`, `HarnessStepContextOptions`, and `HarnessStepOptions`.

## Plug-ins

- HarnessMiddleware — `runMiddleware()` walks `HarnessMiddleware` with `HarnessTurnMiddlewareContext`, `HarnessModelStepMiddlewareContext`, `HarnessToolMiddlewareContext`, and raises `HarnessMiddlewareError`.
- createHarnessWithScheduling() — `createHarnessScheduling()` exposes `schedule()`, `listSchedules()`, `cancelSchedule()`, and reuses `dispatch()` and `recover()` from the core. Types are `HarnessSchedule`, `HarnessScheduleRequest`, `HarnessScheduleCancellation`, and `tools`.
- createVirtualWorkspace() — `createVirtualWorkspaceTools()` provides file tools, each result carrying an `origin`:

| Tool | Effect |
|---|---|
| `read_file` | Reads a file, cut at `maxOutputBytes` and then marked `truncated`. |
| `write_file` | Writes a file; with `expectedRevision`, only while at that revision. |
| `edit_file` | Replaces a single exact match, under the same guard. |
| `list_files` | Lists files in path order. |
| `find_files` | Lists files whose content contains a text. |
| `grep_files` | Returns matching lines with paths and line numbers. |
| `activate_skill` | Returns one skill's document as data (`origin: "activated-skill"`). |

Paths are relative and at most 128 bytes. A skill lives at `skills/<name>/SKETCH.md` and is never executed. Limits (`VirtualWorkspaceLimits`):

| Limit | Default | Bounds |
|---|---|---|
| `maxFileBytes` | 64 KiB | One file. |
| `maxWorkspaceBytes` | 1 MiB | Every file together. |
| `maxOutputBytes` | 16 KiB | One result, the assembled prompt included. |
| `maxResults` | 100 | Entries of one listing or search. |

Related surface: `read()`, `write()`, `edit()`, `list()`, `find()`, `grep()`, `journal()`, `discoverSkills()`, `activateSkill()`, `assemblePrompt()`, and the types `WorkspaceEntry`, `WorkspaceRead`, `WorkspaceWriteOptions`, `WorkspaceJournalEntry`, `WorkspaceSkill`, `WorkspaceSkillCatalog`, `ActivatedWorkspaceSkill`, `PromptSource`, `WorkspaceToolEntry`, `ToolVirtualWorkspace`.

## Ports

`ports` is the full `AgentHarnessPorts` v2 contract, the runtime plugged into the harness. The harness reaches storage and the scheduler only through it; the raw environment, actor context and actor storage never cross the boundary.

| Port | What it is |
|---|---|
| `identity` | The instance's id, asserted by the host and never taken from an input. |
| `activation` | An opaque token, stable for one live activation of the instance. |
| `clock` | The host's clock, used by queue and schedule operations. |
| `messages` | The message log, with `append`, `appendMany`, `all`, `last` and `count`. |
| `state` | The state, with `get`, `merge` and `replace`. |
| `events` | The event log, with `emit`, `read` and `count`. |
| `tasks` | The task scheduler, with `queue`, `schedule`, `every`, `cancel` and `list`, delivered at least once. |
| `sql` | The per-instance SQL surface, `exec` and `transactionSync`. |
| `environment` | An explicitly selected, immutable bag of bindings. Nothing crosses by default. |
| `authorization` | The gateway-attested identity and policy that approval decisions require. Optional, and approvals fail closed without it. |

Ports are built from the Agent Runtime SDK's [`Agent`](https://developers.telnyx.com/docs/agent-sdk/runtime-sdk) class. `createRuntimeAgentHarnessPorts(agent, { environmentKeys })` selects which `this.env` bindings cross into `environment`; none do unless named. For tests, `createNodeAgentHarnessPorts(options)` from `@telnyx/agent-harness/node` is an in-memory/file-backed implementation, and `defineAgentHarnessPortsContract(label, factory)` from `@telnyx/agent-harness/contract` asserts the fixed fixture identity `"contract-agent"`, clock `1_700_000_000_000`, and environment `{ MODEL: "deterministic-model" }` — it imports `vitest` as an optional peer dependency.

### ports.activation

A frozen object per `Agent` object. The runtime builds it from the `Agent` object; each activation constructs a new `Agent` object and therefore a new token, so the harness's in-memory claims on runs and steps start empty.

### ports.authorization

The `Agent` class has no public authorization member. The runtime adapter omits the port unless a provider is registered via `setAgentHarnessAuthorizationProvider()`; a registered provider is passed through as `HarnessAuthorizationPort` with `AgentHarnessAuthorizationIdentity`.

### ports.clock

Built from `host`, where `now()` calls the class's [`now()`](https://developers.telnyx.com/docs/agent-sdk/interface/now). The task scheduler reads time through the same method, so overriding `now()` sets the time for both queue and schedule operations.

### ports.environment

Holds only the bindings of `this.env` that `environmentKeys` names, selected via `host.selectEnvironment()`, exposed in a frozen object.
