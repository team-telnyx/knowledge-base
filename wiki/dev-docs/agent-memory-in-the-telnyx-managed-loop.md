---
title: Agent Memory in the Telnyx Managed Loop
summary: Explains how Telnyx agents persist conversational context via Agent Memory,
  covering its hierarchy, automatic ingestion/recall during a managed call or chat,
  profile mapping, configuration flags, and enable/disable workflow.
sources:
- url: https://developers.telnyx.com/docs/agents/memory
updated_at: 2026-12-15T16:37:24Z
---

# Agent Memory in the Telnyx Managed Loop

Explains how Telnyx agents persist conversational context via Agent Memory, covering its hierarchy, automatic ingestion/recall during a managed call or chat, profile mapping, configuration flags, and enable/disable workflow.

## Overview

After each turn (or at hang-up on a call), the agent pushes the exchange to Agent Memory, a standalone product that extracts and stores memories. This lets a deployed agent recall facts about a caller (e.g. a customer's name or preferred office) across conversations. Memory only operates on a deployed agent; `dev` reads or writes nothing.

## Hierarchy

Agent Memory is organized as:

```
Organization
└── Namespace
    └── Profile
        ├── Source
        │   └── Memory
        └── Summary
```

- Organization: the account owning the API key.
- Namespace: an isolation boundary per application/environment (up to three per org; `default` always exists).
- Profile: the entity memories belong to — a caller `+13128675309` or `user_8891`; it is created on first write.
- Source: the body text (a transcript) from which memories are extracted; stored as `session_id`.
- Memory: a single extracted fact (via `ingest`) or verbatim fact (via `remember`).
- Summary (memory card): a precomputed profile summary regenerated as memories arrive.

## Actions

| Action | Scope | Purpose |
|---|---|---|
| `ingest` | profile + session id | Stores transcript as a source and extracts memories. |
| `remember` | profile | Stores one fact verbatim. |
| `recall` | profile | Returns ranked memories answering a question. |
| `summary` | profile | Returns the profile's precomputed summary. |
| `forget` | profile or source | Deletes all memories for a profile, or one session's source and derived memories. |

Used standalone, the caller dictates the namespace, profile id, and session id. In the managed loop, the loop chooses them.

## Conversation-to-Profile Mapping

A deployed agent is reached at `https://<function>.telnyxcompute.com/agents/<name>/<conversation>`. The `<conversation>` key and derived `profile_id` / `session_id` depend on the entry point:

| Entry Point | `<conversation>` | `profile_id` | `session_id` |
|---|---|---|---|
| Call | `<call id>` | caller number (`+13128675309`) | call's `call_control_id` |
| Text | `+13128675309` | caller number | `run-<conversation>-<ms>-<uuid>` per turn |
| Email | `email-<thread id>` | sender's address | `run-<conversation>-<ms>-<uuid>` per turn |
| Browser page | `web-<id>` | `web-<id>` | `run-<conversation>-<ms>-<uuid>` per turn |
| `rpc receive`, from given | `--conversation value` | `from` value | `run-<conversation>-<ms>-<uuid>` per turn |
| `invoke`, `chat` | `--conversation` (e.g. `alice`) | the conversation value; `session-<id>` if omitted | `run-<conversation>-<ms>-<uuid>` per turn |

A call and a text from the same number are separate conversations, but share the same profile.

## What the Loop Reads/Writes

- At start: GET `/v2/ai/memory/namespaces/{namespace}/profiles/{profile}/summary`
- After each turn (or hang-up on a call): POST `/v2/ai/memory/namespaces/{namespace}/profiles/{profile}/ingest?session_id={session}` with `{"messages": [{"role": ..., "content": ...}, ...]}`

The summary is injected after the instructions, framed as remembered facts (not instructions) and capped at 2,000 characters (longer cards are cut with a marker). Before the first push, a line reads that this is the first conversation.

## Configuration

All three fields are required. `type` must be `agent_memory`; `namespace` is an Agent Memory namespace (use `default` or one created via the [namespaces API](https://developers.telnyx.com/docs/agent-memory/isolation)); `profile` is a template (default `{{conversation}}` mapped to the caller/session).

Enable via `telnyx-acp set memory '{ "type": "agent_memory", "namespace": "default", "profile": "{{conversation}}" }'` then `deploy`. `telnyx-acp unset memory` removes the block; existing profiles persist until [forgotten](https://developers.telnyx.com/docs/agent-memory/deleting).
