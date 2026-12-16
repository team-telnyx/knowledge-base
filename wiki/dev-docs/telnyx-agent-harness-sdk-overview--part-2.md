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

*Part 2 of 2 — see also: [Part 1](telnyx-agent-harness-sdk-overview--part-1.md)*

The Telnyx Agent Harness SDK wraps an Agent Runtime instance with a durable, task-based run lifecycle. It exposes run operations (run, turn, status, list, recover), persistence for runs and steps, plug-ins for middleware, scheduling and a virtual workspace, and a ports contract that isolates the harness from the raw agent storage and environment.

## On the Agent Runtime

The runtime adapter builds the ports from an `Agent` instance through a seam it owns, never reflecting over the class. Because the adapter owns the seam, hosts built from the user's own `Agent` class can still satisfy the contract without exposing protected members.
