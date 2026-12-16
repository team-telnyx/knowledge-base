---
title: Telnyx WebRTC JS SDK Developer Guide
summary: 'Comprehensive guide to the Telnyx WebRTC JS SDK: client setup, JWT authentication,
  call lifecycle states, automatic reconnection and call recovery, multiple-call management,
  audio device switching, call quality reporting, framework integration, network configuration,
  and production deployment best practices.'
sources:
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/handle-reconnection
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/integrate-with-frameworks
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/manage-multiple-calls
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/monitor-call-quality
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/production-best-practices
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/switch-audio-devices
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/reference/call
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/reference/icalloptions
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/reference/iclientoptions
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/reference/inotification
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/reference/sw-events
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/reference/telnyxrtc
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/tutorials/build-call-center-agent
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/tutorials/make-your-first-call
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk
updated_at: 2026-12-15T16:44:07Z
---

# Telnyx WebRTC JS SDK Developer Guide

*Part 2 of 3 — see also: [Part 1](telnyx-webrtc-js-sdk-developer-guide--part-1.md), [Part 3](telnyx-webrtc-js-sdk-developer-guide--part-3.md)*

Comprehensive guide to the Telnyx WebRTC JS SDK: client setup, JWT authentication, call lifecycle states, automatic reconnection and call recovery, multiple-call management, audio device switching, call quality reporting, framework integration, network configuration, and production deployment best practices.

## Managing Multiple Calls

![Multiple call state diagram](_images/multi-call-diagram.png)



A single `TelnyxRTC` client can host multiple simultaneous calls, each with its own `id`, `direction`, `state`, `RTCPeerConnection`, and media element. The SDK does **not** recommend two fully active calls at once — prefer accepting and holding an inbound call while finishing the active one.

### Per-call Media Elements (v2.27.4+)

Assign a distinct `remoteElement` per call so concurrent calls play through independent `<audio>` elements. Sharing an element emits a `SHARED_REMOTE_ELEMENT_OVERWRITE` warning (33011):

```javascript
const callA = client.newCall({ destinationNumber: '+12345678900', remoteElement: elA });
const callB = client.newCall({ destinationNumber: '+19876543210', remoteElement: elB });

// Inbound:
client.on('telnyx.notification', (notification) => {
  if (notification.call.state === 'ringing' && notification.call.direction === 'inbound') {
    notification.call.answer({ remoteElement: elB });
  }
});
```

Omitting per-call params falls back to the session-level `client.remoteElement` (backward compatible).

### Call Waiting & Warnings

| Code | Name | When |
|------|------|------|
| 33010 | `MULTIPLE_ACTIVE_CALLS_DETECTED` | A new call started while another is active |
| 33011 | `SHARED_REMOTE_ELEMENT_OVERWRITE` | Two calls sharing the same `remoteElement` |
| 33007 | `DUPLICATE_INBOUND_ANSWER` | Same callID answered twice |

When a second inbound call arrives while one is active, hold the first then answer the second with its own element. Track calls by `call.id`; IDs may change after reconnection (see `recoveredCallId` in the Reconnection section).

### Transfer

Attended transfer: create a consult leg to the target number, then once active call `callA.transfer(callB)`. Server-dialed consult legs answered on distinct call IDs work correctly in v2.27.4+ because the duplicate-answer guard is scoped per call ID.

## Device Management

The SDK uses the browser `MediaDevices` API. Device labels are only available after microphone permission is granted.

- **Enumerate:** `navigator.mediaDevices.enumerateDevices()`
- **Select input:** pass a pre-obtained `localStream` via `getUserMedia({ audio: { deviceId: { exact } } })` at call creation
- **Switch mid-call:** `sender.replaceTrack(newTrack)` on `call.peerConnection.getSenders()` — no renegotiation required, seamless switch
- **Speaker output:** `audioElement.setSinkId(deviceId)` (not supported in Safari)
- **Detect changes:** `navigator.mediaDevices.addEventListener('devicechange', ...)`

Don't confuse muting with device management — `call.muteAudio()` stops sending audio; switching devices changes the input source.

## Call Quality & Reports

Call reports are enabled by default (`enableCallReports: true`).

- `telnyx.stats.frame` — periodic stats: `rtt`, `jitter`, `packetLoss`, `bytesSent`, `bytesReceived`, `audioLevel`, `timestamp`
- `telnyx.stats.report` — end-of-call summary: `callId`, `duration`, `avgRtt`
- `telnyx.warning` — structured warnings: `LOW_LOCAL_AUDIO`, `ICE_CANDIDATE_PAIR_CHANGED`

| Metric | Good | Fair | Poor |
|--------|------|------|------|
| RTT | < 150ms | 150–300ms | > 300ms |
| Jitter | < 20ms | 20–50ms | > 50ms |
| Packet Loss | < 1% | 1–3% | > 3% |

```javascript
client.on('telnyx.stats.frame', (stats) => {
  let quality = 'excellent';
  if (stats.rtt > 300 || stats.packetLoss > 3) quality = 'poor';
  else if (stats.rtt > 150 || stats.packetLoss > 1) quality = 'fair';
  updateQualityIndicator(quality);
});

client.on('telnyx.stats.report', (report) => {
  console.log(`Call ${report.callId} ended, ${report.duration}s, avg RTT ${report.avgRtt}ms`);
});
```

For SDK 2.25.20+, historical reports are also available via HTTP API. See [Monitor Call Quality](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/monitor-call-quality) for the full schema and diagnostics.

## Framework Integration

The SDK works with any JavaScript framework. Key patterns for React, Next.js, Vue, and Angular:

- **React:** use `@telnyx/react-client` hooks/context, or manage a `TelnyxRTC` instance inside a `useEffect` with cleanup on unmount
- **Next.js:** use dynamic imports with `ssr: false` — the SDK uses browser APIs unavailable at server-side render time
- **Vue:** composable wrapping `ref` and `onUnmounted`
- **Angular:** injectable service implementing `OnDestroy`

Always `disconnect()` the client on component unmount or page unload. See Framework Integration for full templates.

## Network Configuration

Allowlist these domains on your firewall:

| Domain | Port | Protocol | Purpose |
|--------|------|----------|---------|
| `rtc.telnyx.com` | 443 | WebSocket/TLS | Signaling |
| `stun.telnyx.com` | 3478 | UDP | STUN (ICE) |
| `turn.telnyx.com` | 3478 | UDP | TURN relay |
| `turn.telnyx.com` | 3478 | TCP | TURN fallback |
| `turn2.telnyx.com` | 443 | TLS | TURN over TLS (restrictive networks, v2.27.4+) |
| `api.telnyx.com` | 443 | HTTPS | REST API |

Don't force relay (`forceRelayCandidate`) unless corporate policy requires it — it adds latency.

## Error Handling

Listen for `telnyx.error` and inspect `error.code` / `error.message`. Common scenarios:

- **Rapid reconnection loops** — usually an expired JWT or revoked credential. Verify the token is valid and the credential exists in the Portal.
- **`RECONNECTION_EXHAUSTED`** — auto-reconnect hit `maxReconnectAttempts`. Offer a manual "Reconnect" button calling `client.connect()`.
- **Calls die after network change** (Wi-Fi → cellular) — WebRTC ICE candidates are tied to the old network. The SDK attempts ICE restart but may not always succeed.

Show user-friendly messages — never raw error strings. See [Error Handling](https://developers.telnyx.com/docs/development/webrtc/js-sdk/reference/sw-events) for the full code reference.

## Production Best Practices

- JWT generated on backend; API key never in browser
- One credential per user
- Single `TelnyxRTC` instance per tab; `disconnect()` on unload
- `hangupOnBeforeUnload` configured for your use case (`true` default; `false` for SPA keep-alive)
- `enableCallReports: true` with monitoring for RTT, jitter, packet loss, MOS
- `telnyx.warning` and `telnyx.error` handlers in place
- Firewall allows all Telnyx domains and ports
- Reconnection UI shown during `reconnecting` / `telnyx.socket.close`
- Distinct `remoteElement` per call for concurrent scenarios
- Call references cleaned up on `destroyed` state

Full details: [Best Practices](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/production-best-practices).

## API References

TelnyxRTC Class — client constructor, methods (`connect`, `disconnect`, `newCall`, `clearReconnectToken`), connection state properties

IClientOptions — full client configuration: auth, region, ICE, call reports, media recovery

Call Class — per-call control (`answer`, `hangup`, `hold`, `mute`, `dtmf`) and state machine

ICallOptions — per-call options (`destinationNumber`, `audio`, `customHeaders`, `remoteElement`, ICE, codecs)

INotification — notification types (`callUpdate`, `userMediaError`, `peerConnectionFailedError`)

Switch/Server Events — raw server-side signaling event reference

## Tutorials

- [Make Your First Call](https://developers.telnyx.com/docs/development/webrtc/js-sdk/tutorials/make-your-first-call) — 5-minute quickstart
- [Build a Call Center Agent](https://developers.telnyx.com/docs/development/webrtc/js-sdk/tutorials/build-call-center-agent) — agent dashboard with hold/mute/timer
- [Demo App](https://github.com/team-telnyx/webrtc-demo-js) — full React reference application
