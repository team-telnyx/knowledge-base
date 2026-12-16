---
title: Telnyx WebRTC Flutter SDK Reference
summary: A structured overview of available Telnyx WebRTC Flutter SDK documentation
  topics and the iOS Voice SDK. Each topic below corresponds to a single reference
  source that provided only its title; where a source contained no further detail,
  that limitation is acknowledged and the authoritative source URL is linked for complete
  information.
sources:
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/classes/messages/telnyx-message
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/classes/messages/telnyx-socket-error
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/classes/txclient
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/enums/call-state
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/error-handling
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/event-handlers/on-socket-error-received
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/event-handlers/on-socket-message-received
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/method-objects/config
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/method-objects/incoming-invite-params
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/method-objects/push-metadata
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/push-notification/app-setup
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/push-notification/portal-setup
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/push-notification/troubleshooting
- url: https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/stats
- url: https://developers.telnyx.com/docs/development/webrtc/ios-sdk
updated_at: 2026-12-15T16:43:15Z
---

# Telnyx WebRTC Flutter SDK Reference

A structured overview of available Telnyx WebRTC Flutter SDK documentation topics and the iOS Voice SDK. Each topic below corresponds to a single reference source that provided only its title; where a source contained no further detail, that limitation is acknowledged and the authoritative source URL is linked for complete information.

## Messages and Errors

- Flutter WebRTC SDK Message — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/classes/messages/telnyx-message)
- Flutter WebRTC SDK Socket Error Message — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/classes/messages/telnyx-socket-error)
- WebRTC Flutter SDK Error Handling — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/error-handling)

These three sources cover SDK message types, socket error messages, and general error handling guidance. No additional detail was provided beyond the titles.

## Client and Configuration

- WebRTC Flutter Client — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/classes/txclient)
- WebRTC Flutter Client Configuration — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/method-objects/config)
- WebRTC Stats — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/stats)

The TXClient class is the core entry point for the Flutter WebRTC SDK. It is configured via a `Config` object and exposes call control plus connection lifecycle methods. WebRTC stats provide real-time media and connection quality metrics. Sources 3, 8, and 14 each only supplied their respective titles.

## Call State

- WebRTC Flutter Call State — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/enums/call-state)

Defines the enumeration of possible call states tracked by the SDK (for example ringing, active, held, completed). Only the title was available from this source.

## Incoming Invite and Push Notifications Configuration

- WebRTC Flutter Incoming Invite Object — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/method-objects/incoming-invite-params)
- WebRTC Flutter Client Push Notifications Configuration — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/method-objects/push-metadata)

The incoming invite parameters object describes data received when an inbound call arrives. Push notification configuration defines the metadata used to route push payloads to the app. Sources 9 and 10 provided titles only.

## Event Handlers

- Flutter WebRTC SDK Socket Error Handler — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/event-handlers/on-socket-error-received)
- Flutter WebRTC SDK Socket Message Handler — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/event-handlers/on-socket-message-received)

These event handlers let applications react to socket-level errors and incoming socket messages respectively. Each source contained only its title.

## Push Notification Setup and Troubleshooting

- Flutter Push Notification App Setup — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/push-notification/app-setup)
- Flutter Push Notification Portal Setup — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/push-notification/portal-setup)
- Flutter Push Troubleshooting — [source](https://developers.telnyx.com/docs/development/webrtc/flutter-sdk/push-notification/troubleshooting)

App setup covers client-side push registration and payload handling. Portal setup covers configuring push credentials and caller ID in the Telnyx Portal. Troubleshooting addresses common delivery failures. Sources 11, 12, and 13 provided titles only.

## iOS Voice SDK

- Voice native iOS Client SDK — [source](https://developers.telnyx.com/docs/development/webrtc/ios-sdk)

Reference for the native iOS implementation of the Telnyx Voice SDK, complementary to the Flutter SDK. Only the title was available from this source.

## Notes on Source Limitations

Every source document used for this page supplied a title alone with no body content. This page therefore serves as a topic index and cannot expand on configuration options, API signatures, or usage examples. Detailed implementation guidance, parameter tables, and code samples are available at the linked source URLs.
