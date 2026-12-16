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

*Part 2 of 2 — see also: [Part 1](telnyx-sip-trunking-configuration-and-features--part-1.md)*

Telnyx SIP trunking uses SIP Connections for inbound traffic and authentication, and Outbound Voice Profiles for outbound call routing. This guide covers authentication methods (credentials, IP-based, FQDN), caller ID policies, concurrent call limits, outbound voice profiles, audio quality features like jitter buffer and noise suppression, dynamic E911 emergency calling, external transfers, transfer caller ID, SIP URI calling, and third-party configuration guides.

## Noise Suppression

Noise suppression removes background noise from audio streams. Configurable at connection level (overrides number-level) or individual phone number level.

**Supported engines:**

| Engine | Best for |
|--------|----------|
| Denoiser | Default for most calls |
| DeepFilterNet | Telephony and WebRTC |
| Krisp Viva Tel Lite | Telephony with speaker isolation |
| Krisp Viva Pro | Close-microphone WebRTC |
| Krisp Viva SS | Smart speakers, far-field mics |
| AI-coustics Quail | AI and speech recognition |

**Direction options:** `inbound`, `outbound`, `both`, `disabled`. Works with G.711, G.722, Opus. Each direction processed and billed independently; adds < 20ms latency. Configure at [connection level](https://developers.telnyx.com/api-reference/ip-connections/update-an-ip-connection) or [number level](https://developers.telnyx.com/api-reference/phone-number-configurations/update-a-phone-number-with-voice-settings).

## Dynamic E911

Dynamic E911 delivers location information to PSAPs during emergency calls. Two methods: API-based addresses (fixed locations) and GPS coordinates (PIDF-LO for mobile/IoT).

**Microsoft Teams:** Before using PIDF-LO or geolocation for Teams 911, open a support ticket with each phone number and SIP connection ID.

### API-based Addresses

Pre-provide addresses and endpoints via [POST /v2/dynamic_emergency_addresses](https://developers.telnyx.com/api-reference/dynamic-emergency-addresses/create-a-dynamic-emergency-address) and [POST /v2/dynamic_emergency_endpoints](https://developers.telnyx.com/api-reference/dynamic-emergency-endpoints/create-a-dynamic-emergency-endpoint). Response includes `id`, `sip_geolocation_id`, and `status` (`pending` during validation, `activated` when ready).

**SIP INVITE headers:** `From` (endpoint callback number in E.164), `P-Asserted-Identity` (`sip_from_id`), `Geolocation` (`sip_geolocation_id`). Recommend pre-provisioning persistent addresses. Calls before full activation route to a national emergency call center.

### GPS Coordinates (PIDF-LO)

Latitude (-90 to +90), Longitude (-180 to +180), 6-8 decimal places. Telnyx supports LIS and ASSIST methods. PIDF-LO requires: `<pos>` with latitude then longitude, `srsName` = `urn:ogc:def:crs:EPSG::4326`, `<timestamp>` in ISO 8601 as child of `<tuple>`.

### Testing

Dial `933` in US/Canada. Test service does not dispatch emergency services. Confirm announcement reads back callback number and address with active routing.

## External Transfers

External transfers move inbound PSTN calls to external destinations preserving caller identity.

**Call flow:** Caller A → Telnyx number B → SIP endpoint → transfer to C → Telnyx outbound (A → C)

**Validation:** Active inbound call must exist; outbound leg must include `Diversion: <sip:+12125551234@sip.telnyx.com>` header. Transfers rejected for unmatched calls or missing/invalid Diversion header.

### Transfer Types

- **Blind transfer**: REFER without consultation
- **Attended transfer**: Hold, dial destination, announce, REFER

**Blind transfer confirmation:** The `confirm_blind_transfer` setting controls NOTIFY timing. With confirmation enabled, NOTIFY waits for destination answer. Read SIP status in NOTIFY body, not the `202 Accepted` response. Rejected transfers keep the original call connected with confirmation enabled.

### Programmable Voice

[Transfer command](https://developers.telnyx.com/api-reference/call-commands/transfer-call): `{ "to": "+13035559876", "from": "+12125551234" }`

[Dial with bridge](https://developers.telnyx.com/api-reference/call-commands/dial): Use `link_to` and `bridge_intent` parameters. TeXML `<Dial>` verb also supported.

**Troubleshooting:** Verify active inbound call, correct Diversion header, voice profile allows destination, destination in E.164 format.

## Transfer Caller ID

Set `transfer_caller_id` on a SIP connection to select the numeric caller ID for the outbound leg of a REFER transfer. Supported on Credential, IP, and FQDN connections (not UAC or Programmable Voice).

| Value | Party whose number is used | Default |
| --- | --- | --- |
| `from-transferee` | The party being transferred | ✓ |
| `from-transferor` | The party initiating the transfer | |

This is a top-level connection property. Configure via [PATCH /v2/credential_connections/{id}](https://developers.telnyx.com/api-reference/credential-connections/update-a-credential-connection), [PATCH /v2/fqdn_connections/{id}](https://developers.telnyx.com/api-reference/fqdn-connections/update-an-fqdn-connection), or [PATCH /v2/ip_connections/{id}](https://developers.telnyx.com/api-reference/ip-connections/update-an-ip-connection). Omitting the field preserves the stored value.

In an inbound scenario (external A calls B; B transfers A to C), `from-transferee` sends A's number, `from-transferor` sends B's number. In outbound (system A calls B; A transfers B to C), `from-transferee` sends B's number, `from-transferor` sends A's number. This is a persistent connection preference, not a per-REFER override.

## SIP URI Calling

SIP URI calling enables inbound calls to a SIP username (`username@sip.telnyx.com`), eliminating the need for a traditional phone number.

**Prerequisites:** Active credential-based SIP connection with registered device. Disabled by default.

**Username requirements:** Must begin with a non-numeric character (prevents spoofing). Valid: `support@sip.telnyx.com`. Invalid: `123456@sip.telnyx.com`.

**Access control modes:** `disabled` (default), `unrestricted` (anyone on internet), `internal` (same account only). Configure via [PATCH /v2/ip_connections/{id}](https://developers.telnyx.com/api-reference/ip-connections/update-an-ip-connection) with `sip_uri_calling_preference`.

**Billing:** Telnyx connections use standard rate deck pricing. External sources with `unrestricted` access billed at $0.002/minute to connection owner.

**Troubleshooting:** Verify feature enabled, username starts with non-numeric, access control permits source, endpoint registered, firewall allows SIP traffic.

## Configuration Guides

Telnyx provides configuration guides for connecting SIP infrastructure to Elastic SIP Trunks. Due to version variations, settings may differ. These are general guidelines requiring familiarity with your network and SIP infrastructure.

Telnyx cannot support third-party products directly. Contact manufacturers for PBX/SBC assistance. Guides cover 3CX, Asterisk, Cisco, FreePBX, FreeSWITCH, Grandstream, Mitel, Snom, Sangoma, and many others—all qualified for secure trunking. See the [Configuration Guides](https://developers.telnyx.com/docs/voice/sip-trunking/configuration-guides) page for the full vendor listing.

## Network Configuration

For SIP signaling addresses, media IP ranges, and port requirements, see [sip.telnyx.com](https://sip.telnyx.com).
