---
title: Telnyx AI Assistant Capabilities and Integrations
summary: Telnyx AI Assistants support multiple conversation channels and advanced
  features including vision for live camera and screen sharing, text-only web chat,
  browser-based WebRTC connections, structured call transfers with voicemail detection
  and warm acceptance, and programmable conversation workflows. This guide summarizes
  configuration, key options, and integration paths for each capability, with links
  to source documentation for exhaustive details.
sources:
- url: https://developers.telnyx.com/docs/inference/ai-assistants/vision
- url: https://developers.telnyx.com/docs/inference/ai-assistants/voicemail-detection-on-transfer
- url: https://developers.telnyx.com/docs/inference/ai-assistants/warm-transfer-acceptance
- url: https://developers.telnyx.com/docs/inference/ai-assistants/web-chat
- url: https://developers.telnyx.com/docs/inference/ai-assistants/webrtc-conversations
- url: https://developers.telnyx.com/docs/inference/ai-assistants/workflows
updated_at: 2026-12-15T16:08:01Z
---

# Telnyx AI Assistant Capabilities and Integrations

*Part 3 of 6 — see also: [Part 1](telnyx-ai-assistant-capabilities-and-integrations--part-1.md), [Part 2](telnyx-ai-assistant-capabilities-and-integrations--part-2.md), [Part 4](telnyx-ai-assistant-capabilities-and-integrations--part-4.md), [Part 5](telnyx-ai-assistant-capabilities-and-integrations--part-5.md), [Part 6](telnyx-ai-assistant-capabilities-and-integrations--part-6.md)*

Telnyx AI Assistants support multiple conversation channels and advanced features including vision for live camera and screen sharing, text-only web chat, browser-based WebRTC connections, structured call transfers with voicemail detection and warm acceptance, and programmable conversation workflows. This guide summarizes configuration, key options, and integration paths for each capability, with links to source documentation for exhaustive details.

## WebRTC Conversations

Connect a browser or WebRTC client directly to a [Telnyx AI Assistant](https://portal.telnyx.com/#/ai/assistants). Media travels as WebRTC tracks: the caller's microphone (and optionally camera) to Telnyx, the assistant's voice (and optionally its [avatar](/docs/inference/ai-assistants/avatars) video) back. Conversation events travel as JSON on a data channel (`oai-events`) or on a WebSocket when set up over one. The assistant's behavior is configured on the assistant itself. Use WebRTC for browser/mobile clients; use the [conversation WebSocket](/docs/inference/ai-assistants/realtime-conversations) for server-side PCM audio.

### Call setup options

| Setup | Offer/answer | Events | TURN credentials |
|-------|-------------|--------|:---:|
| [`POST /calls`](#setup-options) | Application server relays browser's SDP offer | `oai-events` data channel | Client obtains |
| [WebSocket](#webrtc-websocket-setup) | Client sends offer on conversation socket | WebSocket | Telnyx sends on connect |

Media, avatars, the camera, and conversation events are identical in both.

### POST /calls setup

```
POST https://api.telnyx.com/v2/ai/assistants/{assistant_id}/calls
Authorization: Bearer YOUR_TELNYX_API_KEY
```

Send the offer as `multipart/form-data` with an `sdp` field, or raw `application/sdp`. The multipart form also accepts an optional `session` field for [dynamic variables](https://developers.telnyx.com/docs/inference/ai-assistants/dynamic-variables). Returns `201 Created` with the SDP answer. Authenticate and authorize the browser user before forwarding the offer, and rate-limit calls per user.

### WebSocket setup

Open `wss://api.telnyx.com/v2/ai/assistants/{assistant_id}/conversation?transport=webrtc` with `transport=webrtc`. Browsers can't set headers on WebSockets, so pass credentials as subprotocols: the `telnyx-auth-ws` marker, then `base64url.bearer.telnyx.` followed by the credential in base64url without padding. For untrusted users, proxy through your application server which adds the `Authorization` header. Query parameters: `transport` (required, `webrtc`) and `avatar` (`false` to start without avatar, default `true`).

### ICE configuration

Telnyx relays media only through Telnyx TURN, which requires credentials. Configure the client with `iceTransportPolicy: "relay"`:

```js
const pc = new RTCPeerConnection({
  iceServers: [{
    urls: ["turn:turn.telnyx.com:3478?transport=udp", "turn:turn.telnyx.com:3478?transport=tcp"],
    username: TURN_USERNAME,
    credential: TURN_CREDENTIAL,
  }],
  iceTransportPolicy: "relay",
});
```

Requires access to `turn.telnyx.com` on UDP or TCP port 3478. See [STUN/TURN servers](https://developers.telnyx.com/docs/voice/sip-trunking/network-configuration/stun-turn-servers). Direct connections and third-party TURN servers do not connect. TCP port 3478 is not an HTTPS/443 fallback.

### Offer creation

Add tracks and the data channel before creating the offer, then wait for ICE gathering to complete — Telnyx does not accept trickled candidates. The offer must include: one audio m-line with Opus (microphone up, assistant voice down), a data channel labeled `oai-events`, and optionally one video m-line with VP8. All m-lines share one transport (`a=group:BUNDLE`). Each WebSocket message must be under 1 MiB.

### Errors

`POST /calls` returns JSON with `error.code`: `invalid_offer` (400, SDP missing/>65,536 bytes/not negotiable), `invalid_session` (400), `invalid_avatar` (400), `unauthorized` (401), `assistant_not_found` (404), `data_locality_mismatch` (422), `in_transit_data_locality_unsupported` (422), `webrtc_unavailable` (503). WebSocket signaling errors: `invalid_offer`, `invalid_session`, `webrtc_unavailable`, `webrtc_offer_required`, `frame_too_large`, `session_not_ready`.

### Data channel events

The `oai-events` channel carries the same JSON events as the [conversation WebSocket](https://developers.telnyx.com/docs/inference/ai-assistants/realtime-conversations), with differences: microphone audio comes via the track (don't send `input_audio_buffer.append`), the assistant's voice comes via the audio track (channel receives `output_audio.done` but no deltas), dynamic variables come via the call request's `session` field, and `avatar.updated` events report avatar state. Every other event works — speech detection, transcripts, text turns, interruption/barge-in, `response.cancel`, tool calls, and [vision frames](https://developers.telnyx.com/docs/inference/ai-assistants/vision). See the [source](https://developers.telnyx.com/docs/inference/ai-assistants/webrtc-conversations#exchange-events-on-the-data-channel) for the full event table.

### Avatar integration

When the assistant has `avatar_settings` and the offer includes a receivable VP8 video m-line, the avatar's video arrives on that track and voice on the audio track, already synchronized. An offer without a receivable video m-line starts a voice-only call even with an avatar. Pass `?avatar=false` to suppress the avatar while keeping a video m-line. Avatar states reported via `avatar.updated`: `starting`, `active`, `unavailable`, `off`. Runtime failures send `avatar.error` with `error.fatal: false`; voice continues automatically. See the [Avatars guide](https://developers.telnyx.com/docs/inference/ai-assistants/avatars).

### Adding video during a call

A call started without a video m-line can add one by sending `webrtc.offer` on the WebSocket. Telnyx replies with `webrtc.answer`. Send one offer at a time and keep a single video m-line. Refused offers return: `invalid_offer` (roll back local description, call continues), `renegotiation_in_progress` (wait for prior answer), `renegotiation_failed` (sides disagree, end the call).

### Ending the call

Close the peer connection to end the call. Telnyx ends the conversation when the `oai-events` data channel closes. If a client disappears without closing (e.g., network loss), Telnyx ends the session within seconds once media stops. Both the data channel and media must connect within 20 seconds of the call request.
