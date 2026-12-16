---
title: Telnyx WebRTC JS SDK Guide
summary: Comprehensive reference for the Telnyx WebRTC JavaScript SDK covering authentication,
  call state lifecycle, ICE/TURN connectivity, signaling, network requirements, error
  handling, debugging, and iOS SDK documentation pointers.
sources:
- url: https://developers.telnyx.com/docs/development/webrtc/ios-sdk/push-notification/troubleshooting
- url: https://developers.telnyx.com/docs/development/webrtc/ios-sdk/stats
- url: https://developers.telnyx.com/docs/development/webrtc/ios-sdk/structs/tx-call-info
- url: https://developers.telnyx.com/docs/development/webrtc/ios-sdk/structs/tx-config
- url: https://developers.telnyx.com/docs/development/webrtc/ios-sdk/structs/tx-push-config
- url: https://developers.telnyx.com/docs/development/webrtc/ios-sdk/structs/tx-push-ip-config
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/changelog
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/explanation/authentication-architecture
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/explanation/call-state-lifecycle
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/explanation/ice-and-turn
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/explanation/webrtc-signaling
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/authenticating-your-app
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/configure-network-firewall
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/debug-call-issues
- url: https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/error-handling
updated_at: 2026-12-15T16:43:58Z
---

# Telnyx WebRTC JS SDK Guide

*Part 2 of 2 — see also: [Part 1](telnyx-webrtc-js-sdk-guide--part-1.md)*

Comprehensive reference for the Telnyx WebRTC JavaScript SDK covering authentication, call state lifecycle, ICE/TURN connectivity, signaling, network requirements, error handling, debugging, and iOS SDK documentation pointers.

## Error & Warning Handling

Three event channels: `telnyx.error` (fatal/blocking), `telnyx.warning` (non-fatal, degraded state), `telnyx.notification` (call lifecycle). Use `telnyx.ready` to know when authenticated and ready.

### Fatal Errors (Require App Action)

| Code | Name | Recommended Handling |
|------|------|---------------------|
| 48501 | `SESSION_NOT_REATTACHED` | Server lost call after reconnect — terminate local call, notify user, start new call |
| 46001 | `LOGIN_FAILED` | Auth rejected — re-authenticate with `client.login({ creds: { login_token: newToken } })` |
| 46002 | `INVALID_CREDENTIALS` | Client-side validation — fix params, re-authenticate via `client.login()` |
| 45003 | `RECONNECTION_EXHAUSTED` | Auto-reconnect gave up (default 10 attempts) — `disconnect()` then `connect()`, or recreate client |
| 42001 | `MEDIA_MICROPHONE_PERMISSION_DENIED` | Prompt for mic permission; with `mediaPermissionsRecovery.enabled`, use `resume()`/`reject()` callbacks |
| 42002 | `MEDIA_DEVICE_NOT_FOUND` | Check microphone connected and `deviceId` valid |
| 42003 | `MEDIA_GET_USER_MEDIA_FAILED` | Close other apps using mic, retry |
| 44002 | `INVALID_CALL_PARAMETERS` | Fix missing/invalid params (e.g. `destinationNumber`) before retry |

Always check `isMediaRecoveryErrorEvent(event)` first when handling `telnyx.error` — recovery events carry `resume()` and `reject()` helpers.

### Key Warnings

| Code | Name | Action |
|------|------|--------|
| 34001 | `TOKEN_EXPIRING_SOON` | Refresh JWT (~120s warning window) |
| 33004 | `PEER_CONNECTION_FAILED` | Show reconnecting UI; SDK may attempt ICE restart |
| 36003 | `SIGNALING_RECOVERY_REQUIRED` | Show interruption; SDK reconnects + reattaches active calls |
| 36004 | `MEDIA_RECOVERY_REQUIRED` | Show media reconnect; SDK ICE-restarts without reconnecting socket |
| 33005 | `ONLY_HOST_ICE_CANDIDATES` | Check STUN/TURN config — call may fail off-LAN |
| 33006 | `ANSWER_WHILE_PEER_ACTIVE` | Ensure `answer()` called once per call |
| 33007 | `DUPLICATE_INBOUND_ANSWER` | Scoped per callID since v2.27.4; keep single TelnyxRTC instance |
| 33010 | `MULTIPLE_ACTIVE_CALLS_DETECTED` | Verify intentional (call waiting/transfer); hang up previous if not |
| 33011 | `SHARED_REMOTE_ELEMENT_OVERWRITE` | Assign distinct `remoteElement` per call |

### Reconnection Behavior

`autoReconnect` enabled by default. Exponential backoff with jitter (1s→2s→4s→8s→16s, capped 30s). Resets only on `REGED`. Set `maxReconnectAttempts: 0` for unlimited attempts. Use `client.clearReconnectToken()` to break sticky reconnection to the same B2BUA-RTC instance. For `keepConnectionAliveOnSocketClose: true`, active peer connections are preserved during signaling reconnect.

[Full error handling guide](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/error-handling)

## Debugging & Call Quality

Four data collection methods:

1. **Call Reports** — Production monitoring (RTT, jitter, packet loss, ICE state, audio levels). Enable with `enableCallReports: true` and `callReportInterval: 5000`.
2. **Debug Reports** — Deep troubleshooting (full WebRTC stats, SDP, ICE candidates, timestamps). Enable with `debug: true, debugOutput: 'file'`.
3. **Console Debug** — Development logging via `debug: true` (default console output).
4. **Debug Visualizer** — Graphical analysis at `https://webrtc-debug.telnyx.com/` via `debugOutput: 'socket'`.

### Common Issues Diagnosis

- **One-way audio:** Check `ice_data.transport.dtls_state === "connected"`. If `bytesSent > 0` but `bytesReceived = 0`, check remote firewall. If `dtls_state: "connecting"` with `ice_state: "connected"`, DTLS handshake is failing.
- **Choppy audio:** Jitter >50ms, packet loss >3%, RTT >300ms indicate network congestion.
- **Echo:** Use headphones; ensure single audio element per call.

```javascript
const client = new TelnyxRTC({
  login_token: jwt,
  enableCallReports: true,
  callReportInterval: 5000,
  debug: true,
  mediaPermissionsRecovery: { enabled: true, timeout: 10000 },
});
```

[Full debug guide](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/debug-call-issues) | [Call quality monitoring](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/monitor-call-quality)

## iOS SDK Reference

The Telnyx WebRTC iOS SDK documentation pages exist for:

- [Troubleshooting](https://developers.telnyx.com/docs/development/webrtc/ios-sdk/push-notification/troubleshooting)
- [WebRTC Stats](https://developers.telnyx.com/docs/development/webrtc/ios-sdk/stats)
- [TXCallInfo](https://developers.telnyx.com/docs/development/webrtc/ios-sdk/structs/tx-call-info)
- [TXConfig](https://developers.telnyx.com/docs/development/webrtc/ios-sdk/structs/tx-config)
- [TXPushConfig](https://developers.telnyx.com/docs/development/webrtc/ios-sdk/structs/tx-push-config)
- [TXPushIPConfig](https://developers.telnyx.com/docs/development/webrtc/ios-sdk/structs/tx-push-ip-config)

These pages currently serve as titles with limited extracted content. Refer to the linked source URLs for full iOS SDK details.

## Version Notes

- **v2.25.20+:** Trickle ICE default enabled.
- **v2.25.25:** Structured error/warning system (`TELNYX_ERROR_CODES`, `TELNYX_WARNING_CODES`, `TelnyxError`) introduced.
- **v2.26.4+:** `clearReconnectToken()` and `skipLastVoiceSdkId` options available.
- **v2.27.4+:** `TELNYX_ICE_SERVERS` catalog, `TELNYX_TURNS_TCP_443`, per-callID duplicate answer blocking in `DUPLICATE_INBOUND_ANSWER` warning.

See the [JS SDK changelog](https://developers.telnyx.com/docs/development/webrtc/js-sdk/changelog) for full version history.

## See Also

- [Authenticating Your App](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/authenticating-your-app) — Full code examples for all three auth methods
- [IClientOptions](https://developers.telnyx.com/docs/development/webrtc/js-sdk/reference/iclientoptions) — Client configuration reference
- [TelnyxRTC Class](https://developers.telnyx.com/docs/development/webrtc/js-sdk/reference/telnyxrtc) — SDK API reference
- [Handle Reconnection](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/handle-reconnection) — Reconnection flow details
- [Manage Multiple Calls](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/manage-multiple-calls) — Hold/resume patterns
