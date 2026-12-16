---
title: Telnyx Video SDKs
summary: A unified reference for the Telnyx Video SDKs across JavaScript, Android,
  and iOS platforms, covering setup, room connection, stream publishing and subscription,
  real-time events, and WebRTC statistics.
sources:
- url: https://developers.telnyx.com/docs/video/android-client-sdk
- url: https://developers.telnyx.com/docs/video/get-started
- url: https://developers.telnyx.com/docs/video/ios-client-sdk
- url: https://developers.telnyx.com/docs/video/javascript-sdk
- url: https://developers.telnyx.com/docs/video/javascript-sdk/javascript-video-tutorial
- url: https://developers.telnyx.com/docs/video/javascript-sdk/room-events
updated_at: 2026-12-15T16:21:42Z
---

# Telnyx Video SDKs

*Part 2 of 2 — see also: [Part 1](telnyx-video-sdks--part-1.md)*

A unified reference for the Telnyx Video SDKs across JavaScript, Android, and iOS platforms, covering setup, room connection, stream publishing and subscription, real-time events, and WebRTC statistics.

## Common Operations Summary

| Operation | JavaScript | Android | iOS |
|-----------|-----------|---------|-----|
| Connect | `room.connect()` | `room.connect()` | `room.connect { }` |
| Publish stream | `room.addStream(key, tracks)` | `room.addStream(config)` | `room.addStream(key, audio, video)` |
| Update stream | `room.updateStream(key, tracks)` | `room.updateStream(config)` | `room.updateStream(key, audio, video)` |
| Remove stream | `room.removeStream(key)` | `room.removeStream(key)` | `room.removeStream(key)` |
| Subscribe | `room.addSubscription(id, key, config)` | `room.addSubscription(id, key, config)` | `room.addSubscription(id, key, audio, video)` |
| Unsubscribe | `room.removeSubscription(id, key)` | `room.removeSubscription(id, key)` | `room.removeSubscription(id, key)` |
| Stats | `room.getWebRTCStatsForStream(id, key)` | `room.getWebRTCStatsForStream(id, key, cb)` | `room.getWebRTCStatsForStream(id, key)` |

## Server-Side REST APIs

- [Rooms](https://developers.telnyx.com/api-reference/rooms/view-a-list-of-rooms) — Create and manage Rooms
- [Client Access Tokens](https://developers.telnyx.com/api-reference/rooms-client-tokens/create-client-token-to-join-a-room#create-client-token-to-join-a-room) — Generate and refresh client tokens
- [Room Sessions](https://developers.telnyx.com/api-reference/room-sessions/view-a-list-of-room-sessions) — Manage sessions, mute/kick participants
- [Participants](https://developers.telnyx.com/api-reference/room-participants/view-a-list-of-room-participants) — Search participants
- [Recordings](https://developers.telnyx.com/api-reference/room-recordings/view-a-list-of-room-recordings) — Manage recordings
- [Compositions](https://developers.telnyx.com/api-reference/room-compositions/view-a-list-of-room-compositions) — Manage compositions

## Further Reading

- [Getting Started](https://developers.telnyx.com/docs/video/get-started)
- [JavaScript SDK](https://developers.telnyx.com/docs/video/javascript-sdk)
- [JavaScript Room Events](https://developers.telnyx.com/docs/video/javascript-sdk/room-events)
- [JavaScript Video Tutorial](https://developers.telnyx.com/docs/video/javascript-sdk/javascript-video-tutorial)
- [Android SDK](https://developers.telnyx.com/docs/video/android-client-sdk)
- [iOS SDK](https://developers.telnyx.com/docs/video/ios-client-sdk)
