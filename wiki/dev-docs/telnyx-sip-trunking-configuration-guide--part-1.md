---
title: Telnyx SIP Trunking Configuration Guide
summary: A comprehensive reference for configuring, securing, routing, and troubleshooting
  Telnyx SIP trunks including FQDN connections, TLS/SRTP, IP whitelisting, STUN/TURN,
  media routing, failover, GPT-Live and LiveKit integrations, and SIP response codes.
sources:
- url: https://developers.telnyx.com/docs/voice/sip-trunking/gpt-live-configuration-guide
- url: https://developers.telnyx.com/docs/voice/sip-trunking/livekit-configuration-guide
- url: https://developers.telnyx.com/docs/voice/sip-trunking/network-configuration/ip-whitelisting
- url: https://developers.telnyx.com/docs/voice/sip-trunking/network-configuration/stun-turn-servers
- url: https://developers.telnyx.com/docs/voice/sip-trunking/routing/anchorsite-configuration
- url: https://developers.telnyx.com/docs/voice/sip-trunking/routing/failover-and-retries
- url: https://developers.telnyx.com/docs/voice/sip-trunking/routing/round-robin-routing
- url: https://developers.telnyx.com/docs/voice/sip-trunking/tls-requirements
- url: https://developers.telnyx.com/docs/voice/sip-trunking/troubleshooting/response-codes
updated_at: 2026-12-15T16:24:05Z
---

# Telnyx SIP Trunking Configuration Guide

*Part 1 of 3 — see also: [Part 2](telnyx-sip-trunking-configuration-guide--part-2.md), [Part 3](telnyx-sip-trunking-configuration-guide--part-3.md)*

A comprehensive reference for configuring, securing, routing, and troubleshooting Telnyx SIP trunks including FQDN connections, TLS/SRTP, IP whitelisting, STUN/TURN, media routing, failover, GPT-Live and LiveKit integrations, and SIP response codes.

## Overview

Telnyx SIP trunking connects phone numbers to external SIP destinations—AI voice services (GPT-Live), real-time media platforms (LiveKit), PBXs, or carrier networks. This page consolidates network security, media routing, call control, integration specifics, and response-code diagnostics for SIP trunk configuration.

## TLS and Encryption

Telnyx requires **TLS 1.2 or higher** for all SIP signaling and API connections. TLS 1.0 and 1.1 are unsupported. Affected domains include `sip.telnyx.com` and regional variants (`sip.telnyx.eu`, `sip.telnyx.com.au`, `sip.telnyx.ca`), `api.telnyx.com`, `sms.telnyx.com`, and `lrnlookup.telnyx.com`. Configure SIP clients, PBXs, and SBCs to negotiate TLS 1.2+. For API clients, use current HTTP/TLS libraries that default to TLS 1.2+.

For call media, enable **SRTP Mandatory** alongside TLS. TLS protects signaling; SRTP protects audio. Enabling TLS alone is insufficient.

## Network Configuration

### Port Requirements

| Service | Ports | Protocol | Direction |
|---------|-------|----------|-----------|
| SIP signaling | 5060 | UDP/TCP | — |
| SIP signaling (TLS) | 5061 | TCP | Inbound |
| RTP media | 16384-32768 | UDP | Bidirectional |
| Webhooks | 443 | TCP | Inbound |
| STUN | 3478 | UDP | Outbound |
| TURN | 3478 | UDP/TCP | Outbound |

### IP Whitelisting

Whitelist the following CIDR blocks for webhook delivery, WebSocket streams, and AI service callbacks:

**Webhook IPs:**

| Region | CIDR Block |
|--------|------------|
| US-Central (CH1) | `192.76.120.128/29` |
| US-East (DC2) | `192.76.120.136/29` |
| US-West (SV1) | `192.76.120.144/29` |
| London (LD6) | `185.246.41.0/29` |
| Frankfurt (FR5) | `185.246.41.8/28` |
| Amsterdam (AM6) | `185.246.41.16/29` |
| Sydney (SY1) | `103.115.244.0/29` |
| Singapore (SG1) | `103.115.244.8/29` |

**AI Services IPs (US):**
| CIDR Block | Service |
|------------|---------|
| `64.16.239.0/24` | AI voice services |

For current SIP signaling addresses, media IP ranges, and supported regional FQDNs, see [sip.telnyx.com](https://sip.telnyx.com).

### STUN/TURN for NAT Traversal

Use STUN/TURN when the SIP client is behind a firewall or NAT, on a private network, unable to receive inbound connections, or experiencing one-way audio.

| Type | Endpoint | Port | Protocol |
|------|----------|------|----------|
| STUN | `stun.telnyx.com` | 3478 | UDP |
| TURN | `turn.telnyx.com` | 3478 | UDP/TCP |

Standard STUN config: `stun.telnyx.com:3478`. TURN requires credentials—contact [Telnyx support](https://telnyx.com/support). When using STUN/TURN, ensure at least one of these ICE candidate types is available: `srflx` (STUN), `relay` (TURN), or `prflx` (peer reflexive).

## Creating SIP Connections

### FQDN Connections

In Mission Control Portal, navigate to **Voice > SIP Trunking** and add a SIP Connection. Select **FQDN** as the connection type.

Under **Authentication and routing**, add an FQDN entry:

| Setting | Value |
|---|---|
| DNS record type | `A` |
| FQDN | Destination hostname (e.g., `sip.api.openai.com` for GPT-Live, `sip.telnyx.com` for LiveKit) |
| Port | `5061` (TLS) |

### TLS and SRTP Setup

- Set **Encrypted media** to **SRTP Mandatory**.
- Set the inbound **SIP transport protocol** to **TLS**.

Verify SRTP negotiation and two-way audio on the destination-facing leg.

### Codec Selection

Enable at least one codec supported by both Telnyx and the destination. The SIP offer/answer selects the negotiated codec. Supported codecs:

- **Opus**—wideband audio
- **PCMU/PCMA**—narrowband compatibility

For direct SIP integrations, do not configure Media Streaming linear16 codecs—the SDP-negotiated codec is used.

### Number Assignment

Assign the SIP connection to a voice-capable Telnyx number under **Numbers → My Numbers**. Set the number's **Voice** settings as required by the destination (e.g., set **Translated Number** to the OpenAI project ID including `proj_` prefix for GPT-Live).

The GPT-Live SIP destination follows this pattern:
```
sip:proj_YOUR_PROJECT_ID@sip.api.openai.com:5061;transport=tls
```

## Media Routing (AnchorSite)

AnchorSite determines which Telnyx Point of Presence (PoP) handles media routing for SIP calls.

**Latency mode**—automatically selects the optimal PoP based on ICMP ping latency. Requires IP/FQDN authentication (whitelist Telnyx media IPs for ICMP) or credential authentication (include username in `Contact` or `X-Telnyx-Username` header).

**Manual mode**—explicitly select a PoP for predictable routing. Available PoPs include: Chicago, IL; Ashburn, VA; San Jose, CA; Toronto, Canada; Montreal, Canada; Vancouver, Canada; London, UK; Amsterdam, Netherlands; Frankfurt, Germany; Sydney, Australia; Dubai, UAE; Mumbai, IN; Chennai, IN.

Configure via [PATCH /v2/ip_connections/{id}]:
```json
{ "anchorsite_override": "latency" }
```

If the selected PoP is unavailable (maintenance, outage), calls automatically reroute through the next available PoP.

## Call Routing and Failover

### Signaling IP Failover

Telnyx uses two geographically redundant signaling IPs per region:

| Region | Primary (IP1) | Secondary (IP2) |
|--------|---------------|-----------------|
| US | `192.76.120.10` | `64.16.250.10` |
| EU | `5.172.39.10` | `5.172.39.25` |
| Canada | `193.108.220.10` | `193.108.220.25` |
| Australia | `103.135.104.10` | `103.135.104.25` |

On failure of IP1, Telnyx retries through IP2. For multiple routes, it attempts all routes via IP1 first, then re-attempts all via IP2.

### Response Codes That Trigger Failover

| Code | Meaning |
|------|---------|
| `408` | Request Timeout |
| `480` | Temporarily Unavailable |
| `503` | Service Unavailable |
| `504` | Server Timeout |
| Transport error | Network/TCP failure |

Codes that do **not** trigger failover (call considered connected): `180`, `200`, `404`, `486`, `603`.

### Round Robin Routing

Distributes inbound calls sequentially across all configured IP addresses. Each call goes to the next IP in rotation regardless of active call load. Configure via:
```json
{ "default_routing_method": "round-robin" }
```

For sequential routing (default), use:
```json
{ "default_routing_method": "sequential" }
```

### Call Forward on Failure

When enabled, calls that fail on all SIP routes forward to PSTN (up to 10 termination carriers). Configure via:
```json
{ "call_forwarding": { "forwarding_type": "on_failure" } }
```

### DNS Configuration

**SRV records (recommended):**
```
_sip._udp.example.com. 3600 IN SRV 10 10 5060 sip.telnyx.com.
```
Regional domains: `sip.telnyx.com` (US), `sip-eu.telnyx.com` (EU).
