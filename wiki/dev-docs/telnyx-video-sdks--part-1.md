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

*Part 1 of 2 — see also: [Part 2](telnyx-video-sdks--part-2.md)*

A unified reference for the Telnyx Video SDKs across JavaScript, Android, and iOS platforms, covering setup, room connection, stream publishing and subscription, real-time events, and WebRTC statistics.

## Overview and Core Concepts

Telnyx Video Rooms enable real-time audio/video/screen share sessions across Web, Android, and iOS. The platform consists of REST APIs, Client SDKs, and the Mission Control Portal.

Key concepts shared across all platforms:

- **Room**: A real-time session where multiple endpoints connect.
- **Room State**: Tracks room changes (participant joins/leaves, stream publish/unpublish).
- **Participant**: A person in a Room — one Local Participant and zero or more Remote Participants.
- **Stream**: Audio/video media shared by Participants, identified by `participantId` and `streamKey`.
- **Subscription**: Used to subscribe to a Remote Participant's Stream.

## Prerequisites

### API Key

Generate an API Key via the [Mission Control Portal](https://portal.telnyx.com/) under **API Keys** to authenticate REST API calls and manage client tokens. See [API Fundamentals](https://developers.telnyx.com/docs/development/api-fundamentals/create-api-keys).

### Create a Room

Create a Room using the [Rooms REST API V2](https://developers.telnyx.com/api-reference/rooms/view-a-list-of-rooms) if it doesn't already exist.

### Generate a Client Join Token (JWT)

Generate a short-lived client token using the [`generate_join_client_token`](https://developers.telnyx.com/api-reference/rooms-client-tokens/create-client-token-to-join-a-room#create-client-token-to-join-a-room) endpoint. The token can be refreshed using the provided refresh token before it expires.

## JavaScript SDK

![npm](https://img.shields.io/npm/v/@telnyx/video.svg?color=lightgrey&style=flat)

Install:

```bash
npm install @telnyx/video --save
```

Import:

```javascript
import { Room, createLocalParticipant } from '@telnyx/video';
```

Connect to a Room:

```javascript
const room = new Room(roomId, {
  clientToken: '<CLIENT_TOKEN>',
  localParticipant: createLocalParticipant({
    context: JSON.stringify({ name: 'Bob', id: 1 }),
  }),
});

room.on('state_changed', (state) => { /* handle immutable state */ });
room.connect().then(() => { /* connected */ });
```

The SDK state is an immutable object with `status`, `localParticipantId`, `participants`, and `streams`. Status transitions: `initialized` → `connecting` → `connected` → `disconnecting` → `disconnected`.

Publish a local stream:

```javascript
const stream = await navigator.mediaDevices.getUserMedia({ audio: true, video: true });
await room.addStream('self', {
  audio: stream.getAudioTracks()[0],
  video: stream.getVideoTracks()[0],
});
```

Subscribe to a remote stream:

```javascript
room.on('stream_published', async (participantId, streamKey, state) => {
  if (state.participants.get(participantId)?.origin === 'local') return;
  await room.addSubscription(participantId, streamKey, { audio: true, video: true });
});

room.on('subscription_started', (participantId, streamKey, state) => {
  const remoteStream = room.getParticipantStream(participantId, streamKey);
  // render remoteStream.audioTrack / videoTrack
});
```

Room events: `state_changed`, `connected`, `disconnected`, `participant_joined`, `participant_leaving`, `participant_left`, `stream_published`, `stream_unpublished`, `track_enabled`, `track_disabled`, `track_censored`, `track_uncensored`, `audio_activity`, `subscription_started`, `subscription_reconfigured`, `subscription_ended`, `message_received`, `network_metrics_report`. See [Room and Events](https://developers.telnyx.com/docs/video/javascript-sdk/room-events) for full details.

## Android SDK

Add JitPack repository and dependency:

```
implementation 'com.github.team-telnyx:telnyx-video-android:<tag>'
```

Import: `import com.telnyx.video.sdk.*;`

Required permissions: `INTERNET`, `CAMERA`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, `ACCESS_NETWORK_STATE`.

Connect to a Room:

```java
room = new Room(
    context, UUID.fromString(roomId), tokenInfo.token,
    new ExternalData(1234, "Android Participant"), false
);
room.connect();
```

Publish streams using `PublishConfigHelper`:

```java
publishConfigHelper = new PublishConfigHelper(context, CameraDirection.FRONT, STREAM_KEY, STREAM_ID);
publishConfigHelper.createAudioTrack(true, AUDIO_TRACK_KEY);
room.addStream(publishConfigHelper);

publishConfigHelper.setSurfaceView(surfaceRenderer);
publishConfigHelper.createVideoTrack(1280, 720, 30, true, VIDEO_TRACK_KEY);
room.updateStream(publishConfigHelper);
```

Remove tracks or streams:

```java
// Remove video track
publishConfigHelper.stopCapture();
room.updateStream(publishConfigHelper);
publishConfigHelper.releaseSurfaceView(surface);

// Remove audio track
publishConfigHelper.disposeAudio();
room.updateStream(publishConfigHelper);

// Remove entire stream
room.removeStream(STREAM_KEY);
```

The Android SDK uses an `Event` wrapper for one-time LiveData events — use `getContentIfNotHandled()` to consume once or `peekContent()` to read without consuming.

Observables: `getStateObservable()`, `getParticipantsObservable()`, `getJoinedRoomObservable()`, `getJoinedParticipant()`, `getLeavingParticipantId()`, `getConnectionStatus()`, `getParticipantStreamChanged()`, `getParticipantTalking()`.

The `State` object contains: `action` (e.g., `INITIALIZING_ROOM`, `ADD_PARTICIPANT`, `PUBLISH`), `status` (e.g., `CONNECTED`, `DISCONNECTED`), `participants`, `streams`, `publishers`, and `subscriptions`.

Subscribe/unsubscribe to remote streams:

```java
room.setParticipantSurface(participantId, surfaceViewRenderer, streamKey);
room.addSubscription(participantId, streamKey, streamConfig);
room.removeSubscription(participantId, streamKey);
```

WebRTC stats: `room.getWebRTCStatsForStream(participantId, streamKey, callback)` with models for local/remote audio and video stats.

## iOS SDK

Install via CocoaPods. See the [releases repo](https://github.com/team-telnyx/telnyx-video-ios) for instructions.

Connect to a Room:

```swift
Room.createRoom(
    id: "92f83cf907b6426197ca6ccc83f3cba3",
    clientToken: accessToken,
    context: ["userid": 12345, "username": "jane doe"]
) { room in
    room.connect { status in }
}
```

The `context` dictionary carries participant metadata available to remote participants.

Publish a stream:

```swift
room.addStream(key: "camera/mic", audio: micTrack, video: cameraTrack) { }
```

Subscribe to a remote stream:

```swift
room.onStreamPublished = { participantId, streamKey in
    room.addSubscription(participantId: participantId, key: streamKey,
                         audio: true, video: true) { }
}

room.onSubscriptionStarted = { participantId, streamKey in
    let stream = room.getParticipantStream(participantId: participantId, key: streamKey)
}
```

Room methods: `connect`, `disconnect`, `updateClientToken`, `addStream`, `updateStream`, `removeStream`, `addSubscription`, `pauseSubscription`, `resumeSubscription`, `updateSubscription`, `removeSubscription`, `getWebRTCStatsForStream`, `getState()`, `getLocalParticipant()`, `getLocalStreams()`, `getParticipantStream()`, `getParticipantStreams()`.

Room callbacks: `onStateChanged`, `onConnected`, `onDisconnected`, `onParticipantJoined`, `onParticipantLeft`, `onStreamPublished`, `onStreamUnpublished`, `onTrackEnabled`, `onTrackDisabled`, `onSubscriptionStarted`, `onSubscriptionPaused`, `onSubscriptionResumed`, `onSubscriptionReconfigured`, `onSubscriptionEnded`, `onError`.

Disconnect:

```swift
room.disconnect { }
```

When disconnected, remote participants receive the `onParticipantLeft` event.
