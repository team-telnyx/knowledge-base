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

*Part 1 of 3 — see also: [Part 2](telnyx-webrtc-js-sdk-developer-guide--part-2.md), [Part 3](telnyx-webrtc-js-sdk-developer-guide--part-3.md)*

Comprehensive guide to the Telnyx WebRTC JS SDK: client setup, JWT authentication, call lifecycle states, automatic reconnection and call recovery, multiple-call management, audio device switching, call quality reporting, framework integration, network configuration, and production deployment best practices.

## Overview

The **Telnyx WebRTC JS SDK** (`@telnyx/webrtc`) enables browser-based voice calling via WebRTC. It connects to `rtc.telnyx.com` over a secure WebSocket for SIP signaling and establishes peer-to-peer media sessions with automatic STUN/TURN provisioning.

## Client Setup & Authentication

Create one `TelnyxRTC` client per tab or session and **wait for the `telnyx.ready` event before placing calls**:

```javascript
import { TelnyxRTC } from '@telnyx/webrtc';

const client = new TelnyxRTC({ login_token: jwt });

client.on('telnyx.ready', () => console.log('Connected'));
client.on('telnyx.error', (e) => console.error(e.code, e.message));
client.connect();
```

Authentication methods:

| Method | Property | Use case | Lifetime |
|--------|----------|----------|----------|
| JWT | `login_token` | Production | Expires in 24h, refreshable |
| Credential | `login` + `password` | Development / Call Control | Long-lived |
| Anonymous | `anonymous_login` | AI assistant connections | No identity |

JWTs must be generated on your backend — never expose API keys in the browser. Each user needs their own Telephony Credential so they receive their own inbound calls.

### Token Refresh

If a JWT is nearing expiry the SDK emits a `TOKEN_EXPIRING_SOON` warning (code 34001). Call `client.updateToken()` to refresh without tearing down active calls.

## Connection Options (`IClientOptions`)

| Option | Default | Description |
|--------|---------|-------------|
| `keepConnectionAliveOnSocketClose` | `false` | Keep PeerConnection alive during WebSocket reconnect so media keeps flowing |
| `maxReconnectAttempts` | `10` | Auto-reconnect attempts after unexpected disconnect; `0` for unlimited |
| `hangupOnBeforeUnload` | `true` | Hang up on beforeunload. Set `false` to keep calls alive across reload; SDK flushes a final call report on `visibilitychange → hidden` via keepalive (v2.27.4+) |
| `mediaPermissionsRecovery` | — | Recover microphone permission failures on inbound calls |
| `forceRelayCandidate` | `false` | Force all media through TURN (adds 20–80ms latency) |
| `enableCallReports` | `true` | Collect WebRTC stats |
| `callReportInterval` | `5000` | Interval in ms between `telnyx.stats.frame` events |

### Keep Calls Alive Across Reload

```javascript
const client = new TelnyxRTC({
  login_token: jwt,
  hangupOnBeforeUnload: false, // SPA / soft-reload keep-alive
});
```

## Reconnection & Call Recovery

The SDK automatically reconnects when the WebSocket to `rtc.telnyx.com` drops using a randomized 2–6s delay. After `maxReconnectAttempts` (default 10) it emits the `RECONNECTION_EXHAUSTED` error.



![Reconnection state diagram](_images/reconnection-state-diagram.png)

### Keeping Calls Alive During Reconnect

Enable `keepConnectionAliveOnSocketClose: true` so the PeerConnection survives the signaling drop. Audio continues and the SDK re-attaches the call — the call ID may change, so use `recoveredCallId` to correlate:

```javascript
client.on('telnyx.notification', (notification) => {
  if (notification.type === 'callUpdate' && notification.call.recoveredCallId) {
    console.log(`Call ${notification.call.recoveredCallId} recovered as ${notification.call.id}`);
  }
});
```

Calls survive only if they were `active`, the PeerConnection stayed alive, and reconnect happened within the timeout. Calls in `ringing`/`requesting`, or with `keepConnectionAliveOnSocketClose` `false` (default), do not survive and emit a `hangup` state.

### Explicit Disconnect

To prevent auto-reconnect after an intentional session end, clear the reconnect token first:

```javascript
client.clearReconnectToken();
client.disconnect();
```

### Signaling & Media Warnings

While a call is active the SDK monitors signaling liveness and media flow. WebSocket open but signaling stalled emits `SIGNALING_RECOVERY_REQUIRED`; healthy signaling but unhealthy media emits `MEDIA_RECOVERY_REQUIRED` (ICE restart). Keep the call UI active until `telnyx.ready` or a recovered `callUpdate`.

```javascript
import { SwEvent, TELNYX_WARNING_CODES } from '@telnyx/webrtc';

client.on(SwEvent.Warning, ({ warning, callId }) => {
  switch (warning.code) {
    case TELNYX_WARNING_CODES.SIGNALING_RECOVERY_REQUIRED:
      showReconnectingBanner();
      break;
    case TELNYX_WARNING_CODES.MEDIA_RECOVERY_REQUIRED:
      showMediaReconnectingIndicator(callId);
      break;
  }
});
```

## Inbound Calls & Media Permissions Recovery

After a reconnect, the browser may need to re-acquire microphone access for inbound calls. Enable `mediaPermissionsRecovery` so a failed `getUserMedia` while answering emits a recoverable `telnyx.error` with `resume()` / `reject()` callbacks — your app can prompt the user to fix permissions before the call fails:

```javascript
import { TelnyxRTC, isMediaRecoveryErrorEvent } from '@telnyx/webrtc';

const client = new TelnyxRTC({
  login_token: jwt,
  mediaPermissionsRecovery: {
    enabled: true,
    timeout: 20000,
    onSuccess: () => console.log('Media recovered'),
    onError: (err) => console.error('Recovery failed', err),
  },
});

client.on('telnyx.error', (event) => {
  if (isMediaRecoveryErrorEvent(event)) {
    showPermissionDialog({
      onContinue: () => event.resume(),
      onCancel: () => event.reject?.(),
    });
  }
});
```

Recovery is attempted only when the initial `getUserMedia` fails while answering an inbound call.

## Call Lifecycle & States

![Call state diagram](_images/call-state-diagram.png)



```mermaid
stateDiagram-v2
    [*] --> new: newCall()
    new --> requesting: INVITE sent
    new --> ringing: INVITE received
    requesting --> ringing: 180 Ringing
    ringing --> answering: answer()
    answering --> active: Media connected
    ringing --> active: Media connected
    active --> held: hold()
    held --> active: unhold()
    active --> hangup: hangup() or remote BYE
    ringing --> hangup: reject / cancel
    requesting --> hangup: cancel / failure
    active --> recovering: Reconnection
    recovering --> active: Recovery OK
    hangup --> destroy: Cleanup
    destroy --> [*]
```

| State | Description |
|-------|-------------|
| `new` | Call object created, not dialed |
| `requesting` | Outbound INVITE sent to server |
| `ringing` | Inbound: INVITE received; Outbound: remote ringing |
| `answering` | Inbound call being answered (media negotiation) |
| `active` | Connected — media flowing |
| `held` | Call on hold |
| `hangup` | Ended (local or remote) |
| `destroy` | Call object cleaned up |
| `recovering` | Recovering after reconnection |

### Call Methods

| Method | Description |
|--------|-------------|
| `answer()` | Answer an inbound call |
| `hangup()` | End the call (async, returns Promise in 2.26+) |
| `muteAudio()` / `unmuteAudio()` | Toggle microphone |
| `hold()` / `unhold()` | Pause/resume remote audio via re-INVITE |
| `dtmf(digit)` | Send a DTMF tone |
| `sendDigits(digits)` | Send a sequence of DTMF digits |
| `sendAIConversationMessage(item)` | Send AI conversation items or subscribe to pre-playout audio |

> Only call `answer()` when the call state is `ringing`. Calling it on an already-active call creates a duplicate PeerConnection, causing one-way audio.
