---
title: Telnyx WebRTC Integration Guide
summary: A comprehensive overview of integrating Telnyx WebRTC SDKs, covering mobile
  push notification setup, SDK commonalities, troubleshooting, and advanced use cases
  like contact centers and outbound dialers.
sources:
- url: https://developers.telnyx.com/docs/voice/webrtc/push-notifications/ios
- url: https://developers.telnyx.com/docs/voice/webrtc/push-notifications/react-native
- url: https://developers.telnyx.com/docs/voice/webrtc/sdk-commonalities
- url: https://developers.telnyx.com/docs/voice/webrtc/troubleshooting/debug-logs
- url: https://developers.telnyx.com/docs/voice/webrtc/troubleshooting/detail-records
- url: https://developers.telnyx.com/docs/voice/webrtc/troubleshooting/interpreting-debug-data
- url: https://developers.telnyx.com/docs/voice/webrtc/use-cases/contact-center
- url: https://developers.telnyx.com/docs/voice/webrtc/use-cases/outbound-dialer
updated_at: 2026-12-15T16:26:32Z
---

# Telnyx WebRTC Integration Guide

A comprehensive overview of integrating Telnyx WebRTC SDKs, covering mobile push notification setup, SDK commonalities, troubleshooting, and advanced use cases like contact centers and outbound dialers.

## Overview

Telnyx provides WebRTC SDKs for building voice and video applications. This guide covers prerequisites, platform-specific setup for mobile push notifications, common SDK behaviors, debugging tools, and architectural patterns for contact centers and outbound dialers. WebRTC call legs are billed at $0.002/minute.

## Mobile Push Notifications

Push notifications enable apps to wake up for incoming calls. Setup requires credentials in the Telnyx Portal and specific configuration in the mobile app.

### iOS Setup

1. **Certificate Creation**: Create a VoIP Services Certificate via the Apple Developer portal using your app's Bundle ID and a CSR from Keychain Access. A single certificate works for both sandbox and production environments.
2. **Export Keys**: Export the certificate from Keychain Access as a `.p12` file and use `openssl` to extract `cert.pem` and `key.pem`.
3. **Portal Configuration**: In the Telnyx Portal, navigate to **API Keys** > **Credentials** > **Add iOS Credential**. Paste the PEM contents. Attach this credential to your SIP Connection under the **WebRTC** tab.
4. **App Implementation**: Enable **Push Notifications** and **Voice over IP** background modes in Xcode. Use PushKit (`PKPushRegistry`) to register for VoIP pushes and capture the device token. Pass the token to the SDK via `TxConfig` during login. On iOS 13+, you **must** report incoming VoIP pushes to CallKit to avoid app termination.

### React Native Setup

React Native requires setup for both Android and iOS.

- **Android**: Configure Firebase Cloud Messaging (FCM). Add `google-services.json` and declare the Firebase service in the Android manifest. The SDK handles FCM token retrieval internally.
- **iOS**: Follow the iOS VoIP push setup described above. Use the `react-native-voip-push-notification` package to handle PushKit registration and token capture.

Attach both Android and iOS credentials to your SIP Connection in the Telnyx Portal.

## SDK Commonalities

All Telnyx WebRTC SDKs share a similar structure:

- **Client Class**: Represents the session and websocket connection. Methods include instantiating outbound calls and registering event handlers.
- **Call Class**: Represents the WebRTC media connection. Methods include answer, hang up, and DTMF emission.
- **Events**: Categorized into websocket changes (connected/disconnected), client changes (ready), and call changes (answered/ended).

### Call States

The common state machine includes `NEW`, `CONNECTING`, `RINGING`, `ACTIVE`, `HELD`, and `DONE`. Mobile SDKs add `RECONNECTING`, `DROPPED`, and `ERROR` states for network recovery and failure handling.

### Authentication

Clients authenticate via Basic SIP Credentials, Telephony Credentials, or JWT. It is recommended to stick to one method per user to avoid indeterminate dialing behavior when multiple credentials are associated with the same SIP user.

## Troubleshooting & Debugging

### Debug Logs

Enable debug mode in the SDK initialization to collect RTCPeerConnection stats. Data is sent to Telnyx Cloud Storage (`us-central-1`) in a bucket named `voice-sdk-debug-reports-[USER-ID]`. Objects are named by `call_id`. You can visualize this data at [webrtc-debug.telnyx.com](https://webrtc-debug.telnyx.com/).

### Interpreting Data

- **ICE Candidates**: At least one `local-candidate` of type `prflx`, `srflx`, or `relay` is required. `host` candidates do not work over the internet. Lack of viable candidates often indicates restrictive network UDP blocking.
- **Metrics**: High RTT indicates voice delay; high packet loss indicates skipped audio; high jitter indicates inconsistent audio quality.

### Call Detail Records

Every call generates a `webrtc` detail record. Use the [Detail Records API](https://developers.telnyx.com/api-reference/detail-records/search-detail-records) to search by `auth_username`, `date_range`, or `record_type=webrtc`. Key IDs include `session_id` (registration), `call_id` (specific call leg), and `telnyx_leg_id` (SIP leg).

## Use Cases

### Contact Center (CCaaS)

Build contact centers by enabling **Park Outbound Calls** on your SIP Connection.

- **Frontend**: Agent desktop apps should manage status (Available/Unavailable) and provide call control tools (mute, hold, pickup). Use `getDevices()` and `setAudioSettings()` for audio management.
- **Backend**: Use on-demand telephony credentials for agent authentication. Handle inbound calls via webhooks to trigger IVR, queueing, and agent dialing. Use the Voice API to answer, speak (IVR), and transfer calls.

### Outbound Dialer

Automate outbound calling using the **Park Outbound Calls** feature.

- **Flow**: The WebRTC client initiates a call to the backend. The backend uses the Voice API `Dial` command to call the PSTN. When the PSTN answers, the backend issues a `bridge` command to connect the WebRTC leg and PSTN leg.
- **TeXML**: Alternatively, use TeXML for complex call flows. The backend creates a call with a TeXML URL, which then executes `<Dial>` verbs to connect legs.

For detailed API references, see the [Telnyx Developer Docs](https://developers.telnyx.com).
