---
title: 'Telnyx Voice API Guide: AI Assistants, AMD, Deepfake Detection, Conferencing,
  and Call Routing'
summary: A consolidated reference for building voice applications with the Telnyx
  Voice API (Call Control and TeXML), covering AI assistant attachment, answering
  machine and deepfake detection, conversation relay, conferencing, IVRs, call tracking,
  command reliability, and account restrictions.
sources:
- url: https://developers.telnyx.com/docs/voice/programmable-voice/ai-assistant-start
- url: https://developers.telnyx.com/docs/voice/programmable-voice/answering-machine-detection
- url: https://developers.telnyx.com/docs/voice/programmable-voice/call-center
- url: https://developers.telnyx.com/docs/voice/programmable-voice/call-tracking
- url: https://developers.telnyx.com/docs/voice/programmable-voice/command-retries
- url: https://developers.telnyx.com/docs/voice/programmable-voice/conferencing-demo
- url: https://developers.telnyx.com/docs/voice/programmable-voice/conversation-relay
- url: https://developers.telnyx.com/docs/voice/programmable-voice/custom-voicemail-greeting
- url: https://developers.telnyx.com/docs/voice/programmable-voice/deepfake-detection
- url: https://developers.telnyx.com/docs/voice/programmable-voice/dial-metrics
- url: https://developers.telnyx.com/docs/voice/programmable-voice/dialogflow-es
- url: https://developers.telnyx.com/docs/voice/programmable-voice/dials-per-second-limit
- url: https://developers.telnyx.com/docs/voice/programmable-voice/gather-using-ai
- url: https://developers.telnyx.com/docs/voice/programmable-voice/ivr-demo
- url: https://developers.telnyx.com/docs/voice/programmable-voice/l1-accounts-restirctions
updated_at: 2026-12-15T16:21:59Z
---

# Telnyx Voice API Guide: AI Assistants, AMD, Deepfake Detection, Conferencing, and Call Routing

*Part 2 of 2 — see also: [Part 1](telnyx-voice-api-guide-ai-assistants-amd-deepfake-detection-conferencing-and-call-routing--part-1.md)*

A consolidated reference for building voice applications with the Telnyx Voice API (Call Control and TeXML), covering AI assistant attachment, answering machine and deepfake detection, conversation relay, conferencing, IVRs, call tracking, command reliability, and account restrictions.

## IVR and Gather Using AI

**Gather Using AI** collects structured data from callers. For Voice API: `POST /v2/calls/{call_control_id}/actions/gather_using_ai` with a `greeting`, a JSON-schema `parameters` object (with `properties`, `types`, and `required`), `voice`, and optional `message_history`. For TeXML: the `<AIGather>` verb with nested `<Greeting>`, `<Voice>`, `<Parameters>` (CDATA JSON schema), and `<MessageHistory>`. Improve transcription quality with noise suppression (`suppression_start`/`suppression_stop` or `<Start><Suppression>`).

A classic find-me/follow-me IVR answers inbound calls, dials an agent with a `client_state` marker, presents gathered DTMF options (accept/reject), bridges or hangs up based on selection, and optionally records on-demand (digit `*`) and sends SMS/email notifications on `call.recording.saved`.

## Call Tracking

Build a tracking app that searches and orders numbers by area code (`availablePhoneNumbers.list`), binds them to forwarding numbers, answers inbound calls, transfers to the destination (`call.transfer`), and logs hangup events (`call.hangup`) for analytics. Store bindings and call metadata (`start_time`, `end_time`, duration, CNAM) in your database. Frontends can list bindings and calls via GET routes.

## Command Reliability: Retries, Rate Limits, and Metrics

- **Command retries**: send a unique `command_id` (UUIDv4) with commands; retry immediately on 5XX errors and on latency >500 ms. Avoid the 500 ms rule for synchronous commands like `streaming_start` and answer/dial requests carrying `stream_url`. Webhooks can be duplicated — dedupe idempotently.

- **Dials Per Second (DPS) limit**: default 30 dials/sec, enforced per region over fixed 5-second windows (`30 × 5 = 150`). Applies to Voice API Dial, TeXML `<Dial>`, and the TeXML REST API. Exceeding returns HTTP 429 with code 90103. Pace outbound dials below the limit and retry with backoff. Request higher limits via support; increases do not affect concurrent call limits.

- **Dial metrics** (`/v2/dial_metrics`): in development, returns per-region dial counts (`total`, `accepted`, `rejected` by `dps_limit`/`hourly_limit`/`daily_limit`), `average_dps`, `peak_dps`, and `dps_limit`. Granularity `second` (5 s buckets, 48 h), `minute`/`hour` (30 d). Missing buckets = zero dials. Group by region and compare each series with its own limit — do not sum regions.

## Voicemail and Account Restrictions

**Custom voicemail greeting**: upload audio via the [Media Storage API](https://developers.telnyx.com/docs/cloud-storage/api-reference/bucket-operations/create-bucket) to obtain a `media_name`, then set it on the number's voicemail settings with `greeting.mode: "custom_greeting"` and matching `media_name`. Revert to default by setting `mode: "default"`. Voicemail must be enabled on the number for greetings to play.

**L1 account restrictions**: accounts with L1 verification have machine-speak commands pre-pended with a disclosure message, a max of 100 outbound calls/day, and 10 outbound calls/hour.

## Next Steps

- [AI Assistant API](https://developers.telnyx.com/api-reference/assistants/create-an-assistant) and [No-code assistant guide](https://developers.telnyx.com/docs/inference/ai-assistants/no-code-voice-assistant)
- [Voice API getting started](https://developers.telnyx.com/docs/voice/programmable-voice/get-started)
- [Call commands reference](https://developers.telnyx.com/api-reference/call-commands/dial) and [Answer call reference](https://developers.telnyx.com/api-reference/call-commands/answer-call)
- [TeXML verbs](https://developers.telnyx.com/docs/voice/programmable-voice/texml-twiml-compatibility)
- [Receiving webhooks](https://developers.telnyx.com/docs/voice/programmable-voice/receiving-webhooks)

Sample apps and tutorials are available on the [Telnyx GitHub](https://github.com/team-telnyx), covering call center, IVR, conferencing, and call tracking in Python, Node, PHP, and Ruby.
