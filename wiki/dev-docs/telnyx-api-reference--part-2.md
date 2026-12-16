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

*Part 2 of 2 — see also: [Part 1](telnyx-api-reference--part-1.md)*

Consolidated reference to the Telnyx platform APIs, covering agent tools, AI, calling, compute, fundamentals, messaging, numbers, storage, voice, and wireless. Each section lists the major resource groups and key operations; follow the linked source docs for full endpoint details, parameters, and examples.

## Compute Networking Deep Dive

Telnyx Compute networking builds private connectivity with a hierarchy: an Organization contains **Networks**, each linking WireGuard interfaces, gateways, and Virtual Cross Connects. Within a network: **WireGuard** interfaces (max 10) with peers (max 5 each), **Tunnels** (tokens never returned on GET, rotatable), **DNS servers** (up to 10), **Network Routes** (static or next-hop tunnel routes), **Tailscale Subnet Routers** (enrolled via auth key), and **Virtual Cross Connects** to AWS/GCE cloud coverage. [Default gateways](https://developers.telnyx.com/api-reference/networks/create-default-gateway.md) direct outbound traffic, and route tables show effective routing per network.

## Enterprise & IAM (Fundamentals)

[Identity & Access Management](https://developers.telnyx.com/llms/fundamentals-full.txt): IAM roles with allow/deny statements over action IDs (supports wildcards) and conditions; role and key-scope statements; grants to users/service accounts/organization groups (max 10 roles per principal); simulated and explained decisions; access logs. Service accounts carry tokens (create/list/activate/deactivate/delete, value shown once) and federated credentials (GitHub Actions). API keys support scope statement narrowing. IAM settings gate the transition from API-key to role-based auth; the enterprise template denies `v2_api_key` requests and API-key creation. Also: SSO authentication providers (OIDC/SAML), user/org management, managed accounts, billing groups, invoices, addresses, spend limits, pricing, notifications (channels/profiles/settings/events), integration secrets, x402/machine payments, auto-recharge, and audit logs.

## Voice & Wireless

[Voice](https://developers.telnyx.com/llms/voice-full.txt): STT transcription (OpenAI-compatible), TTS (voice designs/versions, clones from design or audio upload, pronunciation dictionaries, voice watermark detection), voice designs with audio samples, and TTS voice listing by provider.

[Wireless](https://developers.telnyx.com/llms/wireless-full.txt): [SIM cards](https://developers.telnyx.com/api-reference/sim-cards/get-all-sim-cards.md) (register, purchase eSIMs, enable/disable/standby, voice on/off, public IP assignment/removal, data-usage notifications, connectivity logs, OTA updates) and SIM card orders (with preview), actions, and groups (shared settings, private wireless gateway assignment, wireless blocklist assignment). Private Wireless Gateways, traffic policy profiles (PCEF services/IP ranges/domains), wireless blocklists, mobile phone numbers and voice connections, and Wireless Detail Records (WDR) reporting.
