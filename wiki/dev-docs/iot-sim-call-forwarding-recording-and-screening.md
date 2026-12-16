---
title: IoT SIM Call Forwarding, Recording and Screening
summary: Configuration guide for IoT SIM inbound call forwarding, inbound and outbound
  call recording, and inbound call screening (caller reputation plus SHAKEN/STIR)
  on Telnyx Mobile Voice Connections. Most settings are applied via PATCH /mobile_phone_numbers/{id}
  on the number, with outbound recording set on the Outbound Voice Profile instead.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/call-forwarding-recording
updated_at: 2026-12-15T16:11:52Z
---

# IoT SIM Call Forwarding, Recording and Screening

Configuration guide for IoT SIM inbound call forwarding, inbound and outbound call recording, and inbound call screening (caller reputation plus SHAKEN/STIR) on Telnyx Mobile Voice Connections. Most settings are applied via PATCH /mobile_phone_numbers/{id} on the number, with outbound recording set on the Outbound Voice Profile instead.

## Call Forwarding

Inbound calls to IoT SIMs arrive as VoLTE calls (IMS). The Mobile Voice Connection is the Telnyx-side SIP assignment that carries the call into call control (webhooks and routing) — it is not the path to the handset. Set the `call_forwarding` object on the number to divert calls.

| Type | Behavior |
|:-----|:---------|
| `always` | All calls forward immediately; the device never rings |
| `on-failure` | Forward when the call fails to complete |

Forwarding matches the SIP trunking numbers feature: `forwards_to` accepts a +E.164 number (landline or mobile).

## Call Recording

Set `call_recording` to record inbound calls. Outbound recording is configured on the Outbound Voice Profile attached to the SIM's Mobile Voice Connection rather than on the number. Recordings are available through the standard Telnyx Recordings API — same storage, retrieval, and webhooks as Call Control recordings.

## Inbound Call Screening

Automatically blocks or flags inbound calls based on caller reputation and SHAKEN/STIR attestation. Free on any number.

### How it works

| Factor | Description |
|:-------|:------------|
| Number Reputation | Cross-references caller identity against CallerAPI, Nomorbo, and YouMail databases |
| Number Validation | Checks whether the originating number is valid and exists |
| SHAKEN/STIR Attestation | Validates Caller ID authenticity; screens calls with Attestation C (unauthenticated) or Invalid (certificate error) |

### Handling modes

| Mode | Behavior |
|:-----|:---------|
| Flag | Call connects but presents "SPAM LIKELY" in the From and P-Asserted-ID headers; a custom SIP header carries the status for your routing logic |
| Reject | Call is blocked at the network level and never reaches your infrastructure |

### Enabling call screening

Via the Mission Control Portal:

1. Log in to the [Mission Control Portal](https://portal.telnyx.com).
2. Open **My Numbers**, select a number, and click **Edit**.
3. Under the **Voice** tab, enable **Inbound Call Screening** and choose Flag or Reject.

Via the API: send a `PATCH /mobile_phone_numbers/{id}` request setting the `inbound_call_screening` field (see [Update a Mobile Phone Number](https://developers.telnyx.com/api-reference/mobile-phone-numbers/update-a-mobile-phone-number)).

### Webhook integration

Enable webhooks to receive the `call_screening_result` field in the `call.initiated` webhook payload. Number reputation screening applies to US and Canada calls; SHAKEN/STIR screening applies to North America.

## Other Settings

| Setting | Description |
|:--------|:------------|
| `noise_suppression` | AI noise reduction for loud environments |

## Example configuration

| Object | Field | Type | Value |
|:-----|:------|:-----|:------|
| `call_forwarding` | `call_forwarding_enabled` | boolean | `true` |
| `call_forwarding` | `forwarding_type` | string | `always` |
| `call_forwarding` | `forwards_to` | string | `+15551234567` |
| `call_recording` | `inbound_call_recording_enabled` | boolean | `true` |
| `call_recording` | `inbound_call_recording_channels` | string | `single` |
| `call_recording` | `inbound_call_recording_format` | string | `wav` |
| (root) | `noise_suppression` | boolean | `true` |
