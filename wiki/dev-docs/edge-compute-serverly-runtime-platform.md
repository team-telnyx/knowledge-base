---
title: Edge Compute Serverly Runtime Platform
summary: The Telnyx Edge Compute Serverless runtime deploys one function per agent,
  hosts one isolated instance per conversation, and provides framework-agnostic, voice-native
  compute with persistence across evictions and background task support.
sources:
- url: https://developers.telnyx.com/docs/agents/runtime-platform/edge-compute-serverless
updated_at: 2026-12-15T16:38:09Z
---

# Edge Compute Serverly Runtime Platform

The Telnyx Edge Compute Serverless runtime deploys one function per agent, hosts one isolated instance per conversation, and provides framework-agnostic, voice-native compute with persistence across evictions and background task support.

## One Project, One Function

`deploy` registers a single function named after the agent and ships the agent as its actor type. The function answers at `https://<name>-<function id, first 10 characters>.telnyxcompute.com`; the agent is mounted under it at `/agents/<name>/<conversation>`, and the function's webhooks are where calls and texts arrive. The first `deploy` builds the function (typically taking about a minute); every `deploy` after that is a new revision, covered under [versions](https://developers.telnyx.com/docs/agents/cli/versions).

## One Conversation, One Instance

A conversation is one instance of the actor type, named by the last segment of its address. The platform places an instance on first touch in whichever container of the agent's code has room, keeps it warm while busy, evicts it when idle, and may relocate it. The message log, state and scheduled tasks are written to storage before a call returns, so an instance that moves or restarts resumes where it left off. Calls to one instance run one at a time; instances run in parallel. The model is reached through the function's binding to the Telnyx inference endpoint, and Agent Memory, messaging and Call Control are accessed the same way using the account's credential with no key in the code. A third-party model (`openai/*``, `anthropic/*``, `google/*``, `groq/*`) requires your provider key as a secret, such as `OPENAI_API_KEY`. The [Abstraction Model](https://developers.telnyx.com/docs/agents/model/agents-and-conversations) takes each of these apart.

## Runtime Platform Characteristics

Framework agnostic: the runtime can accommodate any framework or none at all; the user only needs to write glue code against the runtime SDK.
Model flexibility: the runtime supports BYOK for third-party hosted models and natively hosted open-weight frontier models.
Conversation isolation: each conversation is its own instance with its own state and one call at a time; compute is shared per agent, as [Isolation](https://developers.telnyx.com/docs/agents/model/isolation) describes.
Persistence across invocations: conversation state survives instance eviction.
Background tasks: work queued or scheduled on a conversation runs after the request returns, is retried on failure, and survives restarts.
Protocol support: every conversation of a configuration agent answers at one address over three transports—WebSocket, Server-Sent Events and RPC. A code-based class serves what it implements.
Voice native: STT and TTS models are natively hosted and supported; users do not need to stitch together third-party providers for voice agents.
