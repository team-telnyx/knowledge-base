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

*Part 1 of 2 — see also: [Part 2](telnyx-webrtc-js-sdk-guide--part-2.md)*

Comprehensive reference for the Telnyx WebRTC JavaScript SDK covering authentication, call state lifecycle, ICE/TURN connectivity, signaling, network requirements, error handling, debugging, and iOS SDK documentation pointers.

## Authentication Architecture

Telnyx WebRTC supports three authentication methods forming a hierarchy. JWT is recommended for all production applications.

### The Three Methods

1. **Credential Connection** (`login` + `password`) — Direct username/password to SIP infrastructure. Local development and testing only. Long-lived credentials with no per-user isolation or automatic rotation.
2. **Telephony Credential** (`login` + `password`) — A SIP identity managed under a Credential Connection. Quick prototyping. One credential per user; never share across browser tabs or users (registration conflicts result, only the most recent device receives inbound calls).
3. **JWT** (`login_token`) — Time-limited, cryptographically signed token. Production-ready. Tokens expire 24 hours after creation (or when the parent credential expires). Per-device isolation prevents registration conflicts. Emits `TOKEN_EXPIRING_SOON` (code 34001) before expiry so apps can refresh.

[Full authentication guide](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/authenticating-your-app)

### JWT Flow in Production

Backend calls `POST /v2/telephony_credentials/{id}/token` using a Telnyx API key, returns the JWT to the browser. SDK connects with `login_token`. Before expiry, the SDK emits `TOKEN_EXPIRING_SOON`; the app requests a fresh token and calls `client.updateToken(newToken)` — no disconnect required.

**Best practices:** One credential per user (see hierarchy diagram in source). Never generate JWTs on the client. Start refreshing at least 1 hour before expiry. `TOKEN_EXPIRING_SOON` fires ~120 seconds before expiration.

## Call State Lifecycle

A call is a state machine. Understanding every state and transition is essential for reliable UI.

State transitions: `new` → `ringing` → `active` → (`held` ↔ `active`), with `reconnecting` from `active` or `held` on ICE/DTLS failure, terminating to `destroyed`.

| State | Direction | App Action |
|-------|-----------|------------|
| `new` | Outbound | Show "Connecting..." |
| `ringing` | Outbound | Show ringing UI, play ringback |
| `ringing` | Inbound | Show incoming call UI |
| `active` | Both | In-call UI, start timer |
| `held` | Both | Show held state, dim audio |
| `reconnecting` | Both | Show reconnecting banner, don't hang up |
| `destroyed` | Both | Clean up UI, inspect `cause` |

**Common pitfalls:** Calling `call.answer()` twice creates two PeerConnections — guard with a flag checking `call.state === 'ringing'`. Always handle `destroyed` — inspect `call.cause` values: `normal`, `originatorCancel`, `timeOut`, `rejected`, `error`, `replaced`. Missing `reconnecting` handling causes users to mistakenly place a second call.

[Full call state guide](https://developers.telnyx.com/docs/development/webrtc/js-sdk/explanation/call-state-lifecycle)

## ICE & TURN Connectivity

ICE (Interactive Connectivity Establishment) systematically tries every path between two devices, falling back from direct to relayed.

### Candidate Types (Priority Order)

1. **Host** (local IP, e.g. `192.168.1.105`) — Direct LAN path, zero extra latency. Rarely used since both parties are rarely on the same network.
2. **Server-Reflexive (srflx)** via STUN at `stun.telnyx.com:3478` UDP — Discovers public IP. Works with most NATs.
3. **Relay (TURN)** at `turn.telnyx.com:3478` UDP/TCP or `turn2.telnyx.com:443` TLS — Relays all media. Guaranteed connectivity, adds 20-80ms latency.

### Trickle ICE

Default in SDK 2.25.20+. Sends the INVITE immediately with host candidates, then trickles srflx/relay as discovered — saves 200-500ms on call setup versus waiting for all candidates.

### TURN Server Selection

SDK auto-selects the nearest TURN server. Regional endpoints: US East (`turn-us-east.telnyx.com`), US West (`turn-us-west.telnyx.com`), Europe (`turn-eu.telnyx.com`), Asia-Pacific (`turn-apac.telnyx.com`). UDP preferred, TCP fallback, TURNS over TLS on port 443 as last resort (SDK v2.27.4+).

### Troubleshooting ICE

- **STUN fails (error 701):** Firewall blocks UDP 3478 to `stun.telnyx.com`. TURN may still work.
- **All ICE fails:** Both STUN and TURN blocked. Open ports 3478 UDP/TCP and 443 TLS.
- **High relay latency:** Configure `iceServers` to use a closer TURN server.
- **Symmetric NAT:** STUN-discovered port doesn't accept inbound traffic. TURN relay is the correct solution. Use `forceRelayCandidate: true` to skip direct attempts.

[Full ICE/TURN guide](https://developers.telnyx.com/docs/development/webrtc/js-sdk/explanation/ice-and-turn)

## WebRTC Signaling

The VSP (Voice SIP Proxy) at `rtc.telnyx.com:443` (WSS) translates WebSocket signaling to SIP. B2BUA-RTC handles media only (DTLS/SRTP + RTP). They are separate systems.

### Outbound Call Flow

`newCall()` → SDK sends `invite` over WebSocket → VSP translates to SIP INVITE → SIP Proxy → carrier → 180 Ringing (`state: 'ringing'`) → 200 OK (`state: 'active'`) → media flows via WebRTC.

### Inbound Call Flow

Carrier → SIP Proxy → VSP → pushes `invite` to SDK over WebSocket → `callUpdate` notification (`state: 'ringing'`, `direction: 'inbound'`) → app calls `call.answer()` → 200 OK → media flows.

### SDP Negotiation

Negotiates audio codecs: **OPUS** (preferred, 6-510 kbps adaptive) → **PCMU** (G.711μ, 64 kbps) → **PCMA** (G.711A, 64 kbps). Also exchanges ICE candidates, DTLS fingerprint, media direction, and bandwidth.

### WebSocket Reconnection

Exponential backoff with jitter: ~1s → ~2s → ~4s → ~8s → ~16s, capped at 30s. Counter resets only on confirmed healthy registration (`REGED`). Browser `online`/`offline` events are low-confidence hints, not direct recovery triggers. `autoReconnect` enabled by default.

[Full signaling guide](https://developers.telnyx.com/docs/development/webrtc/js-sdk/explanation/webrtc-signaling)

## Network & Firewall Requirements

### Required Connectivity

| Endpoint | Port | Protocol | Purpose |
|----------|------|----------|---------|
| `rtc.telnyx.com` | 443 | WSS | Signaling (outbound) |
| `stun.telnyx.com` | 3478 | UDP | STUN |
| `turn.telnyx.com` | 3478 | UDP | TURN relay (preferred) |
| `turn.telnyx.com` | 3478 | TCP | TURN fallback |
| `turn2.telnyx.com` | 443 | TLS | TURNS (restrictive networks) |

`rtc.telnyx.com` DNS resolves to the nearest VSP data center (North America: NJ1, Europe: AMS3/FR5, Asia-Pacific: CN1).

### SDK v2.27.4+ ICE Server Catalog

Starting v2.27.4, the SDK exports `TELNYX_ICE_SERVERS` for custom composition:

```javascript
import { TelnyxRTC, TELNYX_ICE_SERVERS } from '@telnyx/webrtc';

const client = new TelnyxRTC({
  login_token: jwt,
  iceServers: [
    TELNYX_ICE_SERVERS.TELNYX_STUN,
    TELNYX_ICE_SERVERS.TELNYX_TURN_UDP_3478,
    TELNYX_ICE_SERVERS.TELNYX_TURNS_TCP_443,
  ],
});
```

Available constants: `GOOGLE_STUN`, `TELNYX_STUN`, `TELNYX_TURN_UDP_3478`, `TELNYX_TURN_TCP_3478`, `TELNYX_TURNS_TCP_443`. Providing explicit `iceServers` replaces defaults entirely.

### Restrictive Environments

- **Corporate VPN:** Whitelist all endpoints in split-tunnel config; ensure UDP to TURN is not blocked.
- **Docker/Container:** Use `--network host` to avoid ICE candidate issues on default bridge networks.
- **Testing:** Open browser DevTools console and test WebSocket + ICE connectivity — see [Network guide](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/configure-network-firewall) for scripts.

**Bandwidth requirements:** Audio-only calls need ~100 kbps minimum. OPUS typical ~30 kbps, PCMU/PCMA at 64 kbps.
