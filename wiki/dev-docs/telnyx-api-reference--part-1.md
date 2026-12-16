---
title: Telnyx API Reference
summary: Consolidated reference to the Telnyx platform APIs, covering agent tools,
  AI, calling, compute, fundamentals, messaging, numbers, storage, voice, and wireless.
  Each section lists the major resource groups and key operations; follow the linked
  source docs for full endpoint details, parameters, and examples.
sources:
- url: https://developers.telnyx.com/llms/agent-tools-full.txt
- url: https://developers.telnyx.com/llms/ai-full.txt
- url: https://developers.telnyx.com/llms/calling-full.txt
- url: https://developers.telnyx.com/llms/compute-full.txt
- url: https://developers.telnyx.com/llms/fundamentals-full.txt
- url: https://developers.telnyx.com/llms/messaging-full.txt
- url: https://developers.telnyx.com/llms/numbers-full.txt
- url: https://developers.telnyx.com/llms/other-apis-full.txt
- url: https://developers.telnyx.com/llms/storage-full.txt
- url: https://developers.telnyx.com/llms/voice-full.txt
- url: https://developers.telnyx.com/llms/wireless-full.txt
updated_at: 2026-12-15T16:02:51Z
---

# Telnyx API Reference

*Part 1 of 2 — see also: [Part 2](telnyx-api-reference--part-2.md)*

Consolidated reference to the Telnyx platform APIs, covering agent tools, AI, calling, compute, fundamentals, messaging, numbers, storage, voice, and wireless. Each section lists the major resource groups and key operations; follow the linked source docs for full endpoint details, parameters, and examples.

## Overview

The Telnyx API is organized into product-area reference groups. This page consolidates the endpoint groups scraped from the Telnyx docs into a single overview so you can navigate the major capabilities and jump to the detailed reference for each. API base URLs, authentication (API keys / IAM), idempotency, pagination, and error formats are common across groups — see the source docs for conventions.

## Agent Tools

Stateful agent memory and reasoning primitives built around **namespaces** (max three per org, `default` included; a fourth returns `403`; `default` cannot be deleted), **profiles**, **sources**, and **settings**. Ingest a session's messages or remember a single fact, then recall a profile's memories ranked by relevance (with a `score`), or fetch a precomputed profile summary for the start of a session. Writes are async: both `ingest` and `remember` return an `operation_id` whose status is polled via "Status of a write" before a memory becomes recallable. Related resources: Sources and Profiles support listing, reading one, and forgetting. Full detail: [Agent Tools API Reference](https://developers.telnyx.com/llms/agent-tools-full.txt).

## AI & Inference

OpenAI-compatible chat completions and embeddings, plus an Anthropic-compatible messages endpoint usable with the official SDKs by pointing them at Telnyx Inference. Includes `moonshotai/Kimi-*` and other SOTA open-source LLMs hosted on Telnyx GPUs. Additional AI surfaces: an [AI Gateway](https://developers.telnyx.com/llms/ai-full.txt) for token-key spend/token-group accounting, decision models (TypeSafe-compatible), conversation histories, assistants (with versions, canary deploy, scheduled events, tests, tags, tools), avatars, community STT engines, missions with runs/plans/events, and a full AI test suite (test agents, personalities, metrics, evaluator scenarios, scheduled test jobs). Also see Web Search and Contents for retrieval, and Research for async deep research with citations.

## Calling & Voice

Call Control applications (webhook endpoints and settings), live call information and dial metrics, and a rich set of [Call Commands](https://developers.telnyx.com/api-reference/call-commands): dial, answer, bridge, gather (DTMF / AI / audio / speak), play audio, speak text, transfer, hold/unhold, mute, recording start/stop/pause/resume, transcription start/stop, streaming start/stop, SIP Refer, SIPREC, noise suppression, forking, enqueue/remove-from-queue, payment collection, and AI Assistant lifecycle (start/join/stop, add messages) plus Conversation Relay. Conferences add create/list/retrieve/end, participant management, recording, media, and DTMF. [Callbacks](https://developers.telnyx.com/llms/calling-full.txt) cover call, conference, TeXML, machine detection, deepfake, and SIPREC events. Also: Pay connectors, SIPREC connectors, TeXML applications and REST commands, SIP/FQDN/UAC credential connections, outbound voice profiles, Dialogflow integration, external (Operator Connect) connections, call recordings & transcriptions, media storage, credentials and access tokens, push credentials, Voice SDK stats, and number lookup/verify.

## Compute

Telnyx Compute hosts serverless [functions](https://developers.telnyx.com/llms/compute-full.txt) (logs, metrics, revisions, shipping) and stateful actors, plus isolated Linux [sandboxes](https://developers.telnyx.com/api-reference/sandboxes/create-a-sandbox.md) (GPU-backed, `queued`→`preparing`→`scheduled`→`ready`) with exec, file, log, and metrics APIs and GPU type catalog. Networking primitives include private [Networks](https://developers.telnyx.com/api-reference/networks/create-a-network.md), network routes, DNS servers (up to 10 CAs trusted per instance for outbound HTTPS), WireGuard interfaces/peers (10 interfaces, 5 peers per interface), tunnels with rotateable tokens, Tailscale subnet routers, and Virtual Cross Connects to AWS/GCE. A sandbox access check gates the invite-only preview.

## AI Gateway (Token Governance)

Independent of the AI products, the [AI Gateway](https://developers.telnyx.com/llms/ai-full.txt) on the Telnyx Inference product provides token-key and token-group management (CRUD with scope statements, rotation), granular spend events, spend and usage summaries (`llm_token_gateway.usage.read` V2 action), and durable usage exports — governed separately from invoice truth and BYOK provider charges.

## Missions

Agentic workflow framework: define a **mission** (goal plus tools, knowledge bases, and MCP servers), then execute **runs** composed of a **plan** of steps and an audit trail of **events** (log/get/list). Runs can be started, paused, resumed, cancelled, and updated, with the plan created and extended step-by-step. Telnyx AI agents (voice/messaging) can be linked to a run; knowledge bases and scoped MCP servers/tools are attached per mission. Status is polled via run details. Full reference: [Missions API](https://developers.telnyx.com/api-reference/missions/start-a-run.md).

## Messaging, RCS, and WhatsApp

[Messages](https://developers.telnyx.com/llms/messaging-full.txt): send SMS/MMS via phone numbers, number pools, short codes, long codes, and alphanumeric sender IDs; cancel scheduled sends. [WhatsApp](https://developers.telnyx.com/api-reference/whatsapp-messaging/send-a-whatsapp-message.md): messages, business accounts (WABA settings), phone numbers (verification, business profile, calling, conversation windows), message templates, and embedded signup. [RCS](https://developers.telnyx.com/api-reference/rcs/send-an-rcs-message.md): brands/agents with lifecycle submission and launch, carrier approvals, test devices, capabilities checks, and deeplinks. Underlying config: messaging profiles, short codes, hosted numbers, number settings (bulk updates, voice settings), verification requests, 10DLC campaigns/brands with external vetting and appeals, shared campaigns, phone-number-campaign assignment, email messaging (drafts, threads, domains, DNS, webhooks, validations, suppressions, templates, unsubscribe groups, events, dedicated IPs and pools), and fax (applications and commands with TeXML callbacks).

## Numbers & Porting

Inventory search across [countries and number types](https://developers.telnyx.com/llms/numbers-full.txt), number reservations and orders (including advanced, inexplicit, and block orders), requirement groups for regulatory compliance (with action-requirement fulfillment like Australia mobile ID), porting orders (submit, cancel, FOC dates, LOA configurations and previews, additional documents, requirements, verification codes, comments) and port-out requests with rejection codes. Also: CSV downloads, bulk operations (delete/update emergency/batch), regulatory requirements, customer service records (CSR), phone number configurations (voice/emergency/bundle settings, ownership verification), number blocks background jobs, bundles and user bundles, voicemail, voice channels, dynamic emergency addresses/endpoints, and [Verify](https://developers.telnyx.com/api-reference/verify/trigger-sms-verification.md) profiles/channels (call, flash, SMS, WhatsApp).

## Storage

[Presigned object URLs](https://developers.telnyx.com/llms/storage-full.txt) (timed GET/PUT, S3-style), bucket SSL certificates for CDN use, bucket usage and API-usage reporting, and data migration from S3. Serverless data stores: **KV namespaces** (async provisioning to `provision_ok`) and their keys (set/get/list/delete, up to 1 MiB values, verbatim content-type), **CloudFS filesystems** (cursor-paginated, synchronous provisioning, metadata-token rotation), and **SQL databases** (async provisioning, parameterized `?`-bound queries, DDL returns no rows, async deletion).
