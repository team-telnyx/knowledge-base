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

*Part 2 of 3 — see also: [Part 1](telnyx-sip-trunking-configuration-guide--part-1.md), [Part 3](telnyx-sip-trunking-configuration-guide--part-3.md)*

A comprehensive reference for configuring, securing, routing, and troubleshooting Telnyx SIP trunks including FQDN connections, TLS/SRTP, IP whitelisting, STUN/TURN, media routing, failover, GPT-Live and LiveKit integrations, and SIP response codes.

## GPT-Live Integration

Route inbound calls from a Telnyx number directly to OpenAI GPT-Live over encrypted SIP. The GPT-Live SIP contract uses different events, identifiers, and endpoints than Realtime—do not mix the two.

**Key details:**
- Model: `gpt-live-1` with `OpenAI-Alpha: quicksilver=v3` header
- Incoming-call webhook: `live.transport.incoming` (subscribe to this; legacy `live.call.incoming` only for draining existing deployments)
- Session identifier from webhook: `data.session_id` (never substitute SIP Call-ID)
- Call controls: `/v1/live/sessions/{session_id}/{accept,reject,refer,hangup}`
- Sideband attachment: `wss://api.openai.com/v1/live/sessions/{session_id}/attach`
- Transfer target: application-controlled `TRANSFER_TARGET_URI` (model cannot construct arbitrary destinations)

Assign the Telnyx number to an FQDN SIP connection pointing to `sip.api.openai.com:5061` over TLS/SRTP. Set **Translated Number** to the OpenAI project ID.

The sideband application (Python/FastAPI) receives webhooks at `/webhooks/openai`, verifies the Standard Webhooks signature (`webhook-id`, `webhook-timestamp`, `webhook-signature` headers), applies caller admission, accepts/rejects the session, attaches over the sideband WebSocket, handles delegated tool calls, and initiates transfers/hangups.

Use **Responses delegation** for order lookup and transfer tools. Tool definitions belong under `session.delegation.responses`. Submit function results via `response.item.create` with matching `call_id`, then send a single `response.create` to continue. The `delegation_id` is for correlation only and is submitted back only on `session.commentary.append`.

## LiveKit Integration

Configure a SIP trunk between Telnyx and LiveKit for two-way voice.

**Telnyx setup:** Create an FQDN SIP connection to your LiveKit SIP URI. Configure credential authentication (username/password) under **Outbound Calls Authentication**. Assign the connection to voice numbers.

**LiveKit setup:** Create inbound and outbound SIP trunks using the LiveKit CLI (`lk sip inbound create`, `lk sip outbound create`). The outbound trunk address should be `sip.telnyx.com` (or your voice app subdomain).

**Custom X-Headers:** To ensure proper routing, have your app set `X-Telnyx-Username: <username>` on outbound SIP INVITEs. This forces credential-based authentication and prevents accidental IP-based matching in shared/cloud environments. Configure in the LiveKit trunk JSON:
```json
{
  "trunk": {
    "address": "sip.telnyx.com",
    "authUsername": "<your_telnyx_username>",
    "authPassword": "<your_telnyx_password>",
    "headers_to_attributes": {
      "X-Telnyx-Username": "authUsername"
    }
  }
}
```

## Response Codes Reference

### D-Series (4XX — Account & Configuration)

| Code | SIP Status | Description | Resolution |
|------|------------|-------------|------------|
| D1 | 403 | Concurrent outbound calls exceed global limit | Reduce active calls or increase limit |
| D10-D17 | 403 | Connection/profile/account disabled | Verify SIP connection and voice profile are active |
| D18 | 404 | SIP connection inactive | Enable the SIP connection |
| D19 | 404 | Account blocked (billing) | Review account balance and payment method |
| D2 | 403 | Outbound profile concurrent call limit | Reduce calls or increase profile limit |
| D21 | 480 | No destination/forwarding number | Verify destination number is valid and active |
| D22 | 403 | Channel limit exceeded | Check channel allocations |
| D24 | 403 | Rate per minute exceeds maximum | Adjust rate limits in outbound voice profile |
| D25-D29 | 403 | Authentication/credential validation failed | Verify SIP credentials |
| D3 | 403 | Connection concurrent call limit | Reduce active calls or increase connection limit |
| D30-D31 | 403 | Invalid SIP URI or subdomain | Verify URI format and subdomain |
| D35 | 403 | Invalid caller ID format | Use E.164 format (e.g., +12125551234) |
| D36 | 403 | Using unowned DID as caller ID | Use only assigned numbers |
| D38 | 403 | No outbound voice profile assigned | Assign an outbound voice profile |
| D40 | 404 | Destination exists but no route | Verify destination and routing |
| D41 | 403 | Dialed prefix forbidden | Contact support to enable |
| D42 | 405 | SIP REFER not allowed | Enable call transfer in connection settings |
| D5 | 486 | Legacy channel billing limit | Review channel billing settings |
| D51 | 403 | Non-Telnyx number not verified | Use Verified Numbers API |
| D56 | 486 | Global channel billing limit | Contact support |
| D57 | 403 | HD voice disabled for number | Enable HD voice in number settings |
| D60-D61 | 403 | Account tier requires verified numbers | Upgrade tier or verify numbers |
| D7 | 403 | No outbound voice profile assigned | Assign an outbound voice profile |
| D8 | 404 | Missing E911 caller ID | Configure E911 caller ID |
| D9 | 403 | International destination rate limit | Review rate limits or contact support |

### P-Series (Protocol Violations)

| Code | SIP Status | Description | Resolution |
|------|------------|-------------|------------|
| P01 | 403 | Invalid Request-URI | Use correct contact header |
| P02 | 403 | CANCEL without matching INVITE | Only cancel active INVITE transactions |
| P04 | 403 | REGISTER with To tag | Remove To tag from REGISTER |
| P05-P06 | 403 | CPS limit or message size exceeded | Reduce call rate or message size |
| P18 | 403 | Empty destination in Request-URI | Include valid destination in SIP headers |
| P51 | 403 | Contact header exceeds 512 bytes | Reduce contact header length |
| P81-P83 | 403 | Username validation issues | Verify SIP username format |
| P93 | 403 | Hop count exceeded | Check for routing loops |

### R-Series (Registration & Authentication)

| Code | SIP Status | Description | Resolution |
|------|------------|-------------|------------|
| R14 | 403 | Empty authentication username | Provide valid SIP username |
| R16-R18 | 403 | Invalid/short/mismatched username | Use alphanumeric username matching credentials |
| R47 | 403 | Multiple Contact addresses in REGISTER | Register one contact per request |
| RG1 | 480 | User not registered | Register SIP client before making calls |

### PE/T/B-Series (Routing & Media)

| Code | SIP Status | Description | Resolution |
|------|------------|-------------|------------|
| PE1-PE6 | 503 | No routes found | Verify destination is reachable |
| TV1 | 503 | Downstream carrier termination issue | Retry or use alternative routing |
| TM1 | 403 | No rates for destination prefix | Contact support about coverage |
| B3 | 488 | SRTP mismatch - encrypted media expected | Enable SRTP or disable in connection |

### 488 Not Acceptable Media

Media negotiation failures:
| Scenario | Resolution |
|----------|------------|
| Private IP in SDP | Use public IP addresses |
| T.38 fax mismatch | Verify T.38 settings match |
| IPv6 media addresses | Use IPv4 (not supported) |
| Unsupported codecs | Use G.711, G.722, G.729, or Opus |
| SDP encryption conflicts | Ensure consistent SRTP settings |
