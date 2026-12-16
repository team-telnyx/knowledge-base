---
title: Telnyx Agent Harness SDK
summary: The Telnyx Agent Harness SDK provides a framework for building AI agents
  with persistent state, tool execution, and channel integration. It abstracts the
  runtime through a ports contract, supports discrete-message channels like email,
  and manages agent turns, runs, and approvals.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/adapters/contract
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/adapters/node
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/adapters/runtime
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/channels/email-adapter
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/channels/in-memory-ledger
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/channels/router
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/channels/sms-reference-adapter
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/create-harness
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/accept
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/approvals
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/begin
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/cancel
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/dispatch
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/harness/get
updated_at: 2026-12-15T16:35:24Z
---

# Telnyx Agent Harness SDK

The Telnyx Agent Harness SDK provides a framework for building AI agents with persistent state, tool execution, and channel integration. It abstracts the runtime through a ports contract, supports discrete-message channels like email, and manages agent turns, runs, and approvals.

## Overview
The `@telnyx/agent-harness` package enables the creation of AI agents that manage their own turn-taking, state, and tool usage. It operates independently of the specific runtime, relying on a **Ports Contract** that defines the interface between the harness and the host environment. The current stable version is `0.1.0-beta.3`, requiring Node 22.13+ and depending on `@telnyx/edge-runtime`.

## Package Exports
The SDK is distributed across several sub-packages:
- `@telnyx/agent-harness`: Core exports including `createHarness`, the ports contract, and the runtime adapter.
- `@telnyx/agent-harness/node`: A plain-Node ports adapter for testing, featuring in-memory or file-backed SQLite storage.
- `@telnyx/agent-harness/contract`: The executable ports contract (v2) for validating host adapters.
- `@telnyx/agent-harness/tools`: Built-in tool sets, such as `browserTools()`, which provide web browser capabilities via the Agent Browser API.
- `@telnyx/agent-harness/channels`: Channel adapters for live providers, notably `emailChannel()`.

## Architecture: Ports and Adapters
The harness never touches the runtime directly. It defines requirements through the **Ports Contract**. The `createRuntimeAgentHarnessPorts()` function builds these ports from an `Agent` instance in the Telnyx Runtime SDK.

Key ports include:
- `messages`: Access to agent message history.
- `state`: Get/set/replace operations for agent state.
- `events`: Event logging.
- `tasks`: Scheduling and queueing capabilities.
- `sql`: Direct access to the instance's SQLite database.
- `identity`: The agent's unique ID.
- `clock`: Current time provider.
- `environment`: Restricted access to environment variables.
- `authorization`: Handles approval policies and identity verification.

## Building a Harness: createHarness()
The `createHarness()` function initializes a harness from a specification object (`spec`).

### Key Spec Fields
- `ports`: The ports contract implementation.
- `model` / `models`: Defines the AI model(s) to use. Supports dynamic selection per turn.
- `tools`: A map of tools keyed by name. Tools must be ordinary functions with an `execute` method. Tools requiring approval (`needsApproval: true`) can only run within persistent runs.
- `instructions`: The static system prompt for the model.
- `output`: An AI SDK output definition for parsing the final model response.
- `limits`: Bounds the number of model steps per turn (default behavior throws `HarnessStepLimitError` if exceeded).
- `middleware`: Wrappers for `turn`, `modelStep`, or `tool` phases.

### Runtime Configuration
At the start of each turn, the harness reads the `__telnyx_agent_harness` key from the agent's state. This allows dynamic overriding of `model`, `output`, `instructions`, `tools`, and `limits` for that specific turn.

## Turn and Run Management
- **`turn()`**: Executes a single input through the model and tools. It is ephemeral and does not support tools that require approval.
- **`accept()`**: Admits an input as a **persistent run**. It uses an idempotency key to prevent duplicates. Returns a run ID and allows for later execution and recovery.
- **`get()`**: Retrieves the status and details of a run.
- **`cancel()`**: Cancels a pending or running execution.
- **`dispatch()`**: Triggers the execution of a run.

## Approvals
For tools marked with `needsApproval: true`, the harness pauses execution and requests approval.
- **`approvals.inspect()`**: Checks the status of a pending approval.
- **`approvals.grant()`**: Approves the tool call.
- **`approvals.deny()`**: Denies the tool call.

Approval statuses include `pending`, `granted`, `denied`, `expired`, and `consumed`. Each decision is validated against the `authorization` port to ensure the caller has the necessary permissions (e.g., `agent_harness.approvals.grant`).

## Channels
The SDK provides a generic contract for discrete-message channels, with a built-in adapter for Email.

### Email Channel Adapter
`emailChannel()` creates an adapter for handling `email.received` webhooks.
- **Inbound**: Parses incoming email payloads, extracting text from the body or thread history. It identifies the inbox and ensures the email matches the configured `inboxId` and `address`.
- **Outbound**: Replies to emails using the `POST /email_inboxes/{inbox}/messages/{message}/actions/reply` endpoint.
- **Idempotency**: Uses the email's Message-ID or envelope ID to deduplicate redelivered webhooks via the `InMemoryChannelLedger`.

The `createChannelRouter()` function manages these adapters, handling authorization policies and routing inbound messages to the harness.

## References
- [Source Documentation](https://developers.telnyx.com/docs/agent-sdk/harness-sdk)
