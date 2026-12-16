---
title: Telnyx SIP Trunking Configuration and Features
summary: Telnyx SIP trunking uses SIP Connections for inbound traffic and authentication,
  and Outbound Voice Profiles for outbound call routing. This guide covers authentication
  methods (credentials, IP-based, FQDN), caller ID policies, concurrent call limits,
  outbound voice profiles, audio quality features like jitter buffer and noise suppression,
  dynamic E911 emergency calling, external transfers, transfer caller ID, SIP URI
  calling, and third-party configuration guides.
sources:
- url: https://developers.telnyx.com/docs/voice/sip-trunking/authentication/credential-types
- url: https://developers.telnyx.com/docs/voice/sip-trunking/authentication/ip-authentication-token
- url: https://developers.telnyx.com/docs/voice/sip-trunking/authentication/tech-prefix
- url: https://developers.telnyx.com/docs/voice/sip-trunking/configuration-guides
- url: https://developers.telnyx.com/docs/voice/sip-trunking/configuration/caller-id-policy
- url: https://developers.telnyx.com/docs/voice/sip-trunking/configuration/concurrent-limits
- url: https://developers.telnyx.com/docs/voice/sip-trunking/configuration/outbound-voice-profiles
- url: https://developers.telnyx.com/docs/voice/sip-trunking/configuration/p-charge-info-header
- url: https://developers.telnyx.com/docs/voice/sip-trunking/emergency-calling-dynamic-e911
- url: https://developers.telnyx.com/docs/voice/sip-trunking/features/external-transfers
- url: https://developers.telnyx.com/docs/voice/sip-trunking/features/jitter-buffer
- url: https://developers.telnyx.com/docs/voice/sip-trunking/features/noise-suppression
- url: https://developers.telnyx.com/docs/voice/sip-trunking/features/sip-uri-calling
- url: https://developers.telnyx.com/docs/voice/sip-trunking/features/transfer-caller-id
- url: https://developers.telnyx.com/docs/voice/sip-trunking/get-started
updated_at: 2026-12-15T16:24:32Z
---

# Telnyx SIP Trunking Configuration and Features

*Part 1 of 2 — see also: [Part 2](telnyx-sip-trunking-configuration-and-features--part-2.md)*

Telnyx SIP trunking uses SIP Connections for inbound traffic and authentication, and Outbound Voice Profiles for outbound call routing. This guide covers authentication methods (credentials, IP-based, FQDN), caller ID policies, concurrent call limits, outbound voice profiles, audio quality features like jitter buffer and noise suppression, dynamic E911 emergency calling, external transfers, transfer caller ID, SIP URI calling, and third-party configuration guides.

## Overview

Telnyx SIP trunking uses SIP Connections for inbound traffic and authentication, and Outbound Voice Profiles for outbound call routing. For SIP signaling addresses, media IP ranges, and port requirements, see [sip.telnyx.com](https://sip.telnyx.com). Related topics include [IP Whitelisting](https://developers.telnyx.com/docs/voice/sip-trunking/network-configuration/ip-whitelisting) and [Routing Configuration](https://developers.telnyx.com/docs/voice/sip-trunking/routing/failover-and-retries).

## Authentication Methods

Telnyx SIP connections support multiple authentication methods based on network topology and security requirements.

| Method | Inbound | Outbound | Dynamic IP | Static IP |
|--------|---------|----------|------------|-----------|
| Credentials | ✓ | ✓ | ✓ | ✓ |
| IP + Tech prefix | ✓ | ✓ | - | ✓ |
| IP + Token | ✓ | ✓ | - | ✓ |
| IP + P-Charge-Info | ✓ | ✓ | - | ✓ |
| FQDN + Credentials | ✓ | ✓ | ✓ | ✓ |
| FQDN + IP | ✓ | ✓ | - | ✓ |

## Credential-based Authentication

Use connection username and password for SIP registration and outbound authentication via [POST /v2/credential_connections](https://developers.telnyx.com/api-reference/credential-connections/create-a-credential-connection):

```json
{ "connection_name": "my-connection", "user_name": "username", "password": "secure-password" }
```

Registration and outbound call authentication are separate:
- **Inbound**: Register the endpoint so Telnyx has a contact address for delivery. Expired registration prevents new inbound routing.
- **Outbound**: Active registration not required. Telnyx challenges with `404 Proxy Authentication Required`; the endpoint sends an authenticated INVITE.
- **Established call**: Registration loss alone does not terminate the call.

A registration status is not a call status. See [SIP Registration](https://support.telnyx.com/en/articles/4363904-sip-registration) for troubleshooting. For WebRTC applications, see [WebRTC Authentication](https://developers.telnyx.com/docs/voice/webrtc/auth/credential-connections).

## IP Authentication Token

The `X-Telnyx-Token` header distinguishes multiple SIP connections sharing the same IP address. Include in all outbound SIP INVITE requests: `X-Telnyx-Token: your-token-value`

**Token requirements:** Alphanumeric and hyphens, 12-48 characters, globally unique. Both source IP and token must match. Configure via [PATCH /v2/ip_connections/{id}](https://developers.telnyx.com/api-reference/ip-connections/update-an-ip-connection).

## Tech Prefix

A 4-digit identifier prepended to outbound calls to differentiate multiple SIP connections sharing the same IP. Dial string format: `[tech_prefix][destination_number]` (e.g., `1234` + `+18005678912` = `123418005678912`). The PBX must prepend the tech prefix to all outbound calls. Correct prefix authenticates; missing/incorrect returns `407 Proxy Authentication Required`. The value is assigned by Telnyx and visible in connection settings.

## P-Charge-Info Header

A SIP header identifying the billing number (DID) for outbound calls. Format: `P-Charge-Info: <sip:+15551234567@sip.telnyx.com>`. The value must be a valid DID on the connection in E.164 format, wrapped in SIP URI format. Use cases include multiple DIDs per connection, CDR attribution, billing tracking, and carrier-side routing. Alternatives for shared credentials include tech prefix and IP authentication token.

## Caller ID Policy

Telnyx enforces strict caller ID validation. Invalid numbers return `403 Caller Origination Number is Invalid D35`. Accepted formats depend on localization:
- **USA**: National, 11-digit, or E.164 format
- **International**: National, country-specific, or E.164
- **Cross-border**: E.164 only

Connections with Caller ID Override bypass standard validation. Telnyx checks headers in priority order: `P-Preferred-Identity`, `P-Asserted-Identity`, `Remote-Party-Id`, `FROM` (user part only). Only the highest priority present is used.

**Anonymization:** Include `Privacy: id` header. A valid origination number must still be provided. Toll-free and emergency calls cannot be anonymized. International spoofing rejected with `503`.

**Troubleshooting:**

| Error | Cause | Solution |
|-------|-------|----------|
| 403 D35 | Invalid caller ID format | Use E.164 or match localization |
| 404 | Invalid destination | Verify E.164 format |
| 503 | International spoofing | Use valid origination number |

Set localization via [PATCH /v2/credential_connections/{id}](https://developers.telnyx.com/api-reference/credential-connections/update-a-credential-connection), [PATCH /v2/fqdn_connections/{id}](https://developers.telnyx.com/api-reference/fqdn-connections/update-an-fqdn-connection), or [PATCH /v2/ip_connections/{id}](https://developers.telnyx.com/api-reference/ip-connections/update-an-ip-connection).

## Concurrent Call Limits

Concurrent call limits control maximum simultaneous outbound calls globally across all outbound voice profiles.

| Verification level | Concurrent calls |
|--------------------|------------------|
| Initial setup | 2 |
| Level 2 verification | 10 |
| Custom (support) | 10+ |

Exceeding the limit returns `403 User channel limit exceeded D1`. Implement exponential backoff (wait 2^attempt seconds: 1s, 2s, 4s).

**Monitoring:** Use [GET /v2/calls](https://developers.telnyx.com/api-reference/call-information/list-all-active-calls-for-given-connection) filtered by `status: active`, or track `call.initiated` (increment) and `call.hangup` (decrement) webhooks.

**Best practices:** Set alerts at 80% of limit, implement queueing when approaching limits, monitor peak usage, test error handling. For limits over 10 channels, contact [support@telnyx.com](mailto:support@telnyx.com) with requirements, growth trajectory, and use case.

## Outbound Voice Profiles

Outbound voice profiles control routing, billing, and rate limits. Components: Profile ID, Tags, SIP Connections, Service Plan, Channel Limit. Telnyx supports 255 destinations across 10 regions; many require Level 2 verification.

**Billing configuration:** Rate deck (calls rated by destination prefix), max destination rate (rejects calls exceeding per-minute threshold), daily spend limit (resets at 00:00 UTC).

**Call recording:** Enable for all calls or specific ANI. Format: WAV, MP3. Channels: Mono, Stereo.

## Jitter Buffer

Adaptive jitter buffering smooths packet arrival variation to reduce audio artifacts. Configuration settings:

| Setting | Default | Range |
|---|---|---|
| `enable_jitter_buffer` | `false` | — |
| `jitterbuffer_msec_min` | `60` | 40–400 ms |
| `jitterbuffer_msec_max` | `200` | 40–400 ms |

Min cannot exceed max. Configure via API for [credential connections](https://developers.telnyx.com/api-reference/credential-connections/update-a-credential-connection), [FQDN connections](https://developers.telnyx.com/api-reference/fqdn-connections/update-an-fqdn-connection), or [IP connections](https://developers.telnyx.com/api-reference/ip-connections/update-an-ip-connection). Higher values suit high-jitter networks; lower values reduce latency on stable networks. API only; portal UI coming soon.
