---
title: Telnyx WebRTC Voice SDK Guide
summary: The Telnyx WebRTC Voice SDKs enable applications to instantiate and control
  call legs via rtc.telnyx.com, which translates WebRTC signaling to SIP. This guide
  covers architecture, authentication, client lifecycle, call flows for web and mobile,
  push notifications, and migration from Twilio.
sources:
- url: https://developers.telnyx.com/docs/voice/webrtc/architecture
- url: https://developers.telnyx.com/docs/voice/webrtc/auth/credential-connections
- url: https://developers.telnyx.com/docs/voice/webrtc/auth/jwt
- url: https://developers.telnyx.com/docs/voice/webrtc/auth/telephony-credentials
- url: https://developers.telnyx.com/docs/voice/webrtc/fundamentals
- url: https://developers.telnyx.com/docs/voice/webrtc/js-sdk/anatomy
- url: https://developers.telnyx.com/docs/voice/webrtc/js-sdk/demo-app
- url: https://developers.telnyx.com/docs/voice/webrtc/make-a-call-to-a-mobile-app
- url: https://developers.telnyx.com/docs/voice/webrtc/make-a-call-to-a-web-browser
- url: https://developers.telnyx.com/docs/voice/webrtc/making-demo-call
- url: https://developers.telnyx.com/docs/voice/webrtc/migration-from-twilio
- url: https://developers.telnyx.com/docs/voice/webrtc/push-notifications
- url: https://developers.telnyx.com/docs/voice/webrtc/push-notifications/android
- url: https://developers.telnyx.com/docs/voice/webrtc/push-notifications/debugging
- url: https://developers.telnyx.com/docs/voice/webrtc/push-notifications/flutter
updated_at: 2026-12-15T16:26:21Z
---

# Telnyx WebRTC Voice SDK Guide

*Part 1 of 2 — see also: [Part 2](telnyx-webrtc-voice-sdk-guide--part-2.md)*

The Telnyx WebRTC Voice SDKs enable applications to instantiate and control call legs via rtc.telnyx.com, which translates WebRTC signaling to SIP. This guide covers architecture, authentication, client lifecycle, call flows for web and mobile, push notifications, and migration from Twilio.

## Overview and Architecture

The Telnyx WebRTC Voice SDK enables client-side applications to instantiate and control a Telnyx call leg. The SDK itself cannot make calls alone — `rtc.telnyx.com` acts as the translation layer where the SDK-facing side adheres to WebRTC standard and the SIP-facing side speaks SIP. To the core SIP platform, `rtc.telnyx.com` is merely another SIP user agent. Calls are orchestrated using Call Control API or TeXML.

```
A[Browser / Mobile App] -->|WebRTC| B[rtc.telnyx.com]
B -->|SIP| C[Telnyx SIP Platform]
C -->|PSTN| D[Phone Network]
E[Your Backend] -->|Call Control API| C
C -->|Webhooks| E
```

The SDKs bring Telnyx voice infrastructure closer to end users, lower the barrier to access worldwide PSTN coverage (developers work with WebRTC instead of SIP), and unify CPaaS building blocks under the Telnyx umbrella.

## Available SDKs

* [JavaScript SDK](https://github.com/team-telnyx/webrtc)
* [Native iOS SDK](https://github.com/team-telnyx/telnyx-webrtc-ios)
* [Native Android SDK](https://github.com/team-telnyx/telnyx-webrtc-android)
* [Flutter SDK](https://github.com/team-telnyx/flutter-voice-sdk)

The SDKs utilize native WebRTC APIs for cross-browser/device compatibility, adhere to WebRTC standardization (media transported via RTP over DTLS-SRTP), and implement signaling via JSON-RPC messages over Secure WebSocket (WSS).

## Authentication and Credentials

Authentication involves three resources: credential connections (SIP connections), telephony credentials (SIP identities per device), and login tokens (JWTs).

### Credential Connections

Create a credential-based SIP connection via `POST /v2/credential_connections` with `user_name` and `password`. For call flows requiring call parking (Pattern 1), configure `webhook_event_url`, `webhook_event_failover_url`, `webhook_api_version`, `webhook_timeout_secs`, and outbound settings (`call_parking_enabled`, `outbound_voice_profile_id`). For internal SIP URI calling (Pattern 2), set `sip_uri_calling_preference` to `internal`.

The sum of credential connections, IP connections, FQDN connections, external connections, TeXML applications, and Call Control applications may not exceed 10,000 per account.

### Telephony Credentials

Create one telephony credential per device via `POST /v2/telephony_credentials` with a required `connection_id`. Set `expires_at` for security, especially when many credentials are created. After creation, wait about 5 seconds before the first login attempt to allow propagation — retry with short exponential backoff and treat early failures as transient. Credentials can be updated (PATCH), revoked (DELETE), and filtered by `resource_id`, `status`, or `tag`.

### Login Tokens (JWTs)

Two methods to create login tokens:

1. **Mint on your server** using the Telnyx Ruby SDK (`TelephonyCredential#to_jwt`, telnyx 3.1.0+). The token is signed locally with the credential's `token_material` — no request to Telnyx per token. Store `token_material` securely on your server; it is as sensitive as `sip_password` and together they let anyone place calls as that credential.
2. **Ask the API** via `POST /v2/telephony_credentials/{id}/token`. Telnyx signs it; valid for 24 hours.

A token carries claims: `sub` (credential ID), `user_id`, `identity` (the credential's `sip_username` starting with `gencred`), `cred_exp` (credential expiry or null), `iat`/`nbf`/`exp` (Unix timestamps), and `jti` (unique token ID). Token TTL ranges from 1 to 86400 seconds (default 1 hour). A token stops working at the earliest of: its `exp`, the credential's `expires_at`, or credential deletion. To revoke access, delete or expire the credential.

SDKs authenticate with either `login_token` (JWT) or `sip_username`/`sip_password` directly. The JS SDK also fires `TOKEN_EXPIRING_SOON` and accepts a new token via `client.updateToken(newToken)` without reconnecting.

## Client Lifecycle and Call Flow

The JS SDK establishes a WebSocket connection to `rtc.telnyx.com` for signaling and a media session for calls. On instantiation, it creates a session object and registers socket event handlers. Calling `connect()` initiates the WebSocket, sends a login JSON-RPC message, receives `telnyx_rtc.clientReady`, and queries gateway state — a `REGED` response bubbles up as `telnyx.ready`, at which point the client is authenticated for calls.

Call initiation via `client.newCall()` triggers: `RTCPeerConnection` instantiation, `getUserMedia` for audio permission, `addTransceiver`, `createOffer`, `setLocalDescription`, ICE candidate gathering (via STUN/TURN including `turn.telnyx.com`), then the invite is sent over WebSocket. The remote SDP arrives via `telnyx_rtc.media`, `setRemoteDescription` is called, and once `connectionState` reaches `connected`, media flows over UDP.

```javascript
const client = new TelnyxRTC({ login_token: loginToken });
client.connect();
client.newCall({ destinationNumber: '+18004377950' });
```

## Making and Receiving Calls

### Web Browser

Include the WebRTC adapter script and Telnyx RTC SDK bundle (`@telnyx/webrtc`), instantiate `TelnyxRTC` with SIP credentials or a login token, attach event listeners, enable the microphone, and call `client.connect()`. Incoming calls are detected via `telnyx.notification` events where `notification.type === 'callUpdate'` and `call.state === 'ringing'`.

### iOS

Uses `TxClient` with `TxClientDelegate` callbacks (`onSocketConnected`, `onClientReady`, `onIncomingCall`, `onRemoteCallEnded`, `onPushCall`). Integrates CallKit for native call UI and PushKit for VoIP push notifications. The APNS token is passed via `TxConfig` during `client.connect()`.

### Android

Uses `TelnyxClient` with `CredentialConfig` or `TokenConfig` for authentication via `credentialLogin()` or `tokenLogin()`. Receives socket messages via LiveData and handles invitations through `SocketObserver` listening for `LOGIN`, `CLIENT_READY`, `INVITE`, `ANSWER`, and `BYE` methods. FCM tokens are passed during login to enable push notifications.

## Push Notifications

When a client connects, it registers a platform-specific push token (FCM for Android, APNS for iOS) with Telnyx. When the WebSocket closes (app in background or terminated), Telnyx sends a push through the respective service to wake the app, which reconnects and receives the call invitation.

A single user can register up to 5 push tokens across iOS and Android devices. If a 6th token is added, the least-recently-used is removed. A device must appear in the portal device list with a valid token (not "No token") and have logged in while in the foreground before receiving test pushes.

### Setup
Portal setup requires creating push credentials (FCM service account JSON for Android, VoIP certificate PEMs for iOS) and attaching them to a SIP Connection under the WebRTC tab. App setup requires integrating the push service, retrieving device tokens, and passing them to the SDK during login. Android 14 additionally requires `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE`, and `FOREGROUND_SERVICE_PHONE_CALL` permissions.

### Debugging
The [Push Notification Debugging tool](https://portal.telnyx.com/#/debugging/push) lets you test delivery, view metrics (accepted/throttled/rejected), browse delivery logs, and check credential health. Common failure reasons:

| Reason | Platform | Meaning | Fix |
|--------|----------|---------|-----|
| `UNREGISTERED` | Both | Stale token or app uninstalled | Reinstall and foreground login |
| `INVALIDREGISTRATION` | Android | Malformed FCM token | Verify token retrieval |
| `SENDERIDMISMATCH` | Android | FCM project mismatch | Check google-services.json |
| `BADCERTIFICATE` / `CERTIFICATEEXPIRED` | iOS | Invalid or expired VoIP cert | Regenerate and re-upload |
| `QUOTAEXCEEDED` | Android | FCM quota exceeded | Check Firebase quotas |

The test push panel supports "Silent ack" mode (to verify credential/token validity) and "Ring device" mode (requires enabling ringing tests on the device).
