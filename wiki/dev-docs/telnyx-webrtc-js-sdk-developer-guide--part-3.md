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

*Part 3 of 3 — see also: [Part 1](telnyx-webrtc-js-sdk-developer-guide--part-1.md), [Part 2](telnyx-webrtc-js-sdk-developer-guide--part-2.md)*

Comprehensive guide to the Telnyx WebRTC JS SDK: client setup, JWT authentication, call lifecycle states, automatic reconnection and call recovery, multiple-call management, audio device switching, call quality reporting, framework integration, network configuration, and production deployment best practices.

## See Also

- [Authenticating Your App](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/authenticating-your-app) — JWT, refresh, security
- [Handle Reconnection](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/handle-reconnection) — recovery, `recoveredCallId`, media recovery
- [Monitor Call Quality](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/monitor-call-quality) — stats, thresholds, diagnostics
- [Manage Multiple Calls](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/manage-multiple-calls) — concurrent calls, hold, transfer
- [Configure Network & Firewall](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/configure-network-firewall) — STUN/TURN, allowlists
- [Debug Call Issues](https://developers.telnyx.com/docs/development/webrtc/js-sdk/how-to/debug-call-issues) — interpreting debug output
