---
title: Telnyx Agent SDK Overview
summary: The Telnyx Agent SDK provides tools for building voice, messaging, and email
  agents on the Telnyx platform. It consists of two packages—the Agent Harness SDK
  and the Agent Runtime SDK—and offers three implementation approaches ranging from
  extending the managed harness to writing everything by hand. All agents run on the
  Telnyx Agent Runtime Platform, which provides a serverless edge compute environment.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk
updated_at: 2026-12-15T16:33:02Z
---

# Telnyx Agent SDK Overview

The Telnyx Agent SDK provides tools for building voice, messaging, and email agents on the Telnyx platform. It consists of two packages—the Agent Harness SDK and the Agent Runtime SDK—and offers three implementation approaches ranging from extending the managed harness to writing everything by hand. All agents run on the Telnyx Agent Runtime Platform, which provides a serverless edge compute environment.

The Agent SDK's surface may change between releases, and the pages in this tab mark what is not finished yet.

## One Platform

All agents are hosted on the Agent Runtime Platform, whether they are configured or implemented in code. Its abstraction model is described in the [Agent Runtime Platform](/docs/agents/runtime-platform/edge-compute-serverless), and holds for everything in this tab.

## Two Packages

The Agent SDK is split into two packages:

- **The Agent Harness SDK** (`@telnyx/agent-harness`): the harness that runs the turns. Documented in The Agent Harness SDK.
- **The Agent Runtime SDK** (`@telnyx/edge-runtime`): the runtime the harness runs on. The Agent Client SDK ships inside it as `@telnyx/edge-runtime/client`, for apps that reach an agent from outside it. Documented in The Agent Runtime SDK.

Telnyx also ships a managed harness as a reference implementation on top of these two SDKs. See Deploy the First Agent for details.

## Three Ways to Implement an Agent in Code

From the least work to the most. Whichever approach you choose, you are advised to first understand the reference architecture in Inside the Managed Harness, because every class in this tab extends or replaces a part of it.

### Extend the Managed Harness

Start with the managed harness as it is, [export the project](/docs/agents/cli/export), and customize the class. See Extending the Managed Agent.

### Bring a Framework

Bring the framework that already runs your agent—such as LangGraph or any other—or take Telnyx's own from The Agent Harness SDK—and write the glue code against the Agent Runtime SDK. See Bring Your Own Framework for glue code examples, and `the `Agent` class` in The Agent Runtime SDK for the contract it fulfils.

### Write Everything

Write the framework, the harness, and the glue code, using only the runtime SDK. See Bring Your Own Framework#write-the-loop-by-hand for the smallest such loop. This is the most work and is the right choice only when no existing framework fits.

## The Stack

Each layer is built on the one below it, and the pages of each layer show how it uses the one below.

| Layer | Package or Product | Documented in |
|---|---|---|
| Configuration | `agent.json` and the `telnyx-acp` CLI | Agent Control Plane |
| The managed harness | `@telnyx/acp` | Inside the Managed Harness |
| The harness | `@telnyx/agent-harness` | The Agent Harness SDK |
| The runtime | `@telnyx/edge-runtime` | The Agent Runtime SDK |
| The platform | [Stateful Actors](/docs/edge-compute/stateful-actors) and [Functions](/docs/edge-compute/overview) | Agent Runtime Platform |

## Integrations

The agent stack reaches into other Telnyx products during execution:

- [Inference](/docs/inference/models) serves the model the harness calls.
- Agent Memory gives the managed harness a person's summary before a turn, and keeps each exchange after it.
- [STT](/docs/voice/stt/overview) and [TTS](/docs/voice/tts/overview) carry a call's speech for the runtime's voice layer.
- The [Voice API](/docs/voice/programmable-voice/voice-api-fundamentals) answers each call with a media stream to the instance, and handles transfers and hang-ups.
- [Messaging](/docs/messaging/messages/send-message) and [Email](/docs/messaging/email/overview) bring in texts and emails via webhooks, and carry replies out.

For exhaustive details, refer to the [Agent SDK documentation](https://developers.telnyx.com/docs/agent-sdk).
