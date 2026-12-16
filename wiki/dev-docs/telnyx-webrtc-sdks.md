---
title: Telnyx WebRTC SDKs
summary: Telnyx WebRTC SDKs enable real-time voice and video communication directly
  in web browsers and mobile apps, offering cross-platform client SDKs for JavaScript,
  iOS, Android, and Flutter with features for call control, media management, and
  integration with Telnyx's global network.
sources:
- url: https://developers.telnyx.com/docs/development/webrtc
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/ai-voice-assistant/anonymous-login
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/ai-voice-assistant/introduction
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/ai-voice-assistant/starting-conversations
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/ai-voice-assistant/text-messaging
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/ai-voice-assistant/transcript-updates
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/call-reports
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/changelog
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/classes/call
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/classes/txclient
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/config/txconfig
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/error-handling
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/precompiled-library
- url: https://developers.telnyx.com/docs/development/webrtc/android-sdk/push-notification/app-setup
updated_at: 2026-12-15T16:43:09Z
---

# Telnyx WebRTC SDKs

Telnyx WebRTC SDKs enable real-time voice and video communication directly in web browsers and mobile apps, offering cross-platform client SDKs for JavaScript, iOS, Android, and Flutter with features for call control, media management, and integration with Telnyx's global network.

## Platform SDKs

Telnyx provides official WebRTC SDKs for four target platforms:

- **JavaScript SDK** — Web browsers and Node.js. Install via `npm install @telnyx/webrtc`. [GitHub](https://github.com/team-telnyx/webrtc) | [npm](https://www.npmjs.com/package/@telnyx/webrtc)
- **iOS SDK** — iPhone and iPad. Install via CocoaPods (`pod 'TelnyxRTC'`) or Swift Package Manager. [GitHub](https://github.com/team-telnyx/telnyx-webrtc-ios)
- **Android SDK** — Android applications. Install via Gradle (`implementation 'com.telnyx:webrtc-android:LATEST'`). [GitHub](https://github.com/team-telnyx/telnyx-webrtc-android)
- **Flutter SDK** — Cross-platform iOS and Android. Install as a pub dependency (`telnyx_webrtc: ^LATEST`). [GitHub](https://github.com/team-telnyx/flutter-webrtc-sdk)

### Features by Platform

**JavaScript SDK:** Browser-based calling and receiving, call control (hold, mute, transfer), DTMF support, audio device management, and call recording capabilities.

**iOS SDK:** Native calling experience, background app support, push notifications for incoming calls, CallKit integration, and Bluetooth headset support.

**Android SDK:** Native calling experience, background service support, push notifications for incoming calls, audio focus management, and Bluetooth headset support.

**Flutter SDK:** Cross-platform support from a single codebase, native performance and UI, push notifications, and platform-specific integrations.

## Getting Started

### Choose Your Platform
Select the SDK matching your target: Web applications use the JavaScript SDK; iOS native apps use the iOS SDK; Android native apps use the Android SDK; cross-platform mobile apps use the Flutter SDK.

### Set Up Authentication
Configure WebRTC credentials via Credential Connections in the Telnyx Portal, Telephony (SIP) credentials, or JWT-based token authentication. Each method is documented in the [Authentication](/docs/voice/webrtc/auth/credential-connections) guide.

### Install and Initialize
Install the SDK package for your platform, then initialize it with your credentials before placing or receiving calls.

## Key Features

All Telnyx WebRTC SDKs provide core calling, media management, and mobile-specific capabilities.

### Core Calling Features
- Outbound calling to phone numbers and SIP addresses
- Inbound calling with webhook notifications
- Call control: hold, mute, transfer, and end calls
- DTMF support for touch-tone signals

### Media Management
- Audio codecs: Opus, G.711, and G.722
- Device management for microphones, speakers, and cameras
- Audio processing with echo cancellation and noise suppression
- Server-side call recording capabilities

### Mobile-Specific Features
- Push notifications for incoming calls when the app is closed
- Background operation during app backgrounding
- Platform integration via CallKit (iOS) and ConnectionService (Android)
- Battery-efficient power usage during calls

## Android Call Reports

The Telnyx Android SDK automatically collects detailed call statistics during WebRTC calls and uploads them to Telnyx for troubleshooting and monitoring. This feature requires no additional configuration — reports are sent automatically when a call ends.

### Collected Data
- **Call summary:** Call identifiers, timestamps, duration, and device information
- **Connection metrics:** ICE states, DTLS states, and signaling transitions
- **Media statistics:** Packet loss, jitter, round-trip time, and audio levels
- **Network information:** Selected ICE candidates and transport details

### Accessing Local Call Reports

For debugging, retrieve the locally saved call report JSON:

```kotlin
val jsonPath = telnyxClient.getLastCallStatsJsonPath()
jsonPath?.let { path ->
    val file = File(path)
    if (file.exists()) {
        val jsonContent = file.readText()
        // Process the call stats JSON
    }
}
```

Call stats files are saved to: `<cache_dir>/call_stats/call_stats_<callId>.json`

### Troubleshooting with Metrics

| Issue | Metric to Check |
|-------|----------------|
| High packet loss | `packetsLost` in audio inbound stats (values above 1–2% indicate network issues) |
| Audio quality degradation | `jitterAvg` (>30ms) and `concealmentEvents` in audio stats |
| Connection failures | `connectionTimeline` in `android_extra` — look for `ICE_FAILED`, `DTLS_FAILED`, or long gaps between `ICE_CONNECTED` and `DTLS_CONNECTED` |
| One-way audio | `packetsReceived` being 0, `audioLevelAvg` being 0, or missing microphone permissions in `deviceInfo.permissions` |

## Android Precompiled WebRTC Library

Telnyx offers a pre-compiled version of the WebRTC framework specifically optimized for Android development. Unlike the full [Telnyx Android WebRTC SDK](/docs/development/webrtc/android-sdk), which provides a complete solution for Telnyx voice services, the precompiled library focuses solely on the WebRTC foundation, giving developers more flexibility to build custom implementations.

### When to Use the Precompiled Library
Use the precompiled library when you need complete control over the WebRTC implementation, are building a custom signaling solution, require specific WebRTC features not in the Telnyx SDK, or are migrating from another WebRTC implementation.

### Adding the Library

Via Gradle:
```groovy
dependencies {
    implementation 'com.telnyx.webrtc.lib:library:1.0.1'
}
```

Via Maven:
```xml
<dependency>
    <groupId>com.telnyx.webrtc.lib</groupId>
    <artifactId>library</artifactId>
    <version>1.0.1</version>
</dependency>
```

### Required Permissions

Add to `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

## Network Requirements

For optimal WebRTC performance, ensure your network supports:
- UDP traffic for media streams
- STUN/TURN for NAT and firewall traversal
- WebSocket connections for call signaling
- Configurable RTP port ranges

Learn more in the [WebRTC Fundamentals](/docs/voice/webrtc/fundamentals) guide.

## Support and Resources

- Sample applications are included in each SDK's GitHub repository
- Detailed API reference documentation is available for each SDK
- Report bugs or request features via GitHub Issues on the respective repositories
- Contact [Telnyx Support](https://telnyx.com/support) for technical assistance
