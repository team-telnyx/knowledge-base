---
title: Telnyx React SDK Quickstart
summary: The Telnyx React SDK provides WebRTC voice calling capabilities for React
  applications. This guide covers installing the npm packages, initializing the TelnyxRTCProvider
  with credentials and custom options, implementing a Phone component with event callbacks
  and audio handling, and references a sample application for full implementation
  details.
sources:
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/changelog
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/classes/call
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/classes/telnyxvoipclient
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/error-handling
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/interfaces/credentialconfig
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/interfaces/telnyxvoiceappoptions
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/interfaces/telnyxvoipclientoptions
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/interfaces/tokenconfig
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/push-notification/app-setup
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/push-notification/portal-setup
- url: https://developers.telnyx.com/docs/development/webrtc/react-native-sdk/quickstart
- url: https://developers.telnyx.com/docs/development/webrtc/react-sdk
updated_at: 2026-12-15T16:43:34Z
---

# Telnyx React SDK Quickstart

The Telnyx React SDK provides WebRTC voice calling capabilities for React applications. This guide covers installing the npm packages, initializing the TelnyxRTCProvider with credentials and custom options, implementing a Phone component with event callbacks and audio handling, and references a sample application for full implementation details.

## Installation

Add the Telnyx React SDK to your project by installing the required npm packages:

```bash
npm install --save @telnyx/react-client @telnyx/webrtc
```

## Client initialization

The `TelnyxRTCProvider` component serves as the entry point. Pass a `credential` object containing your `login_token` and an optional `options` object for custom ringtones:

```jsx
import { TelnyxRTCProvider } from '@telnyx/react-client';

const credential = {
  login_token: 'mytoken',
};

const options = {
  ringtoneFile: "./ringtone.mp3",
  ringbackFile: "./ringback.mp3",
};

return (
  <TelnyxRTCProvider credential={credential} options={options}>
    <Phone />
  </TelnyxRTCProvider>
);
```

## Phone component

The `Phone` component uses hooks from `@telnyx/react-client` to manage notifications, register event callbacks, and control audio playback:

```jsx
import { useNotification, Audio, useCallbacks } from "@telnyx/react-client";

const Phone = () => {
  const notification = useNotification();
  const activeCall = notification && notification.call;

  useCallbacks({
    onReady: (status) => console.log("WebRTC client ready"),
    onError: (error) => console.error(error),
    onSocketError: (error) => console.error(error),
    onSocketClose: () => console.log("WebRTC client socket closed"),
    onNotification: (message) => {
      if (message.type === "callUpdate") {
        console.log("Call state:", message.call.state);
      }
    },
  });

  return (
    <Audio stream={activeCall && activeCall.remoteStream} />
  );
};
```

## Sample application

A complete reference implementation is available at the [sample React application](https://github.com/team-telnyx/webrtc-examples/tree/main/react-client/react-app) on GitHub.

## Related SDK documentation

The Telnyx platform also offers a React Native SDK with additional components and interfaces. Detailed documentation exists for the following topics, though full content was not available at synthesis time:

- Changelog
- Call
- TelnyxVoipClient
- Error Handling
- CredentialConfig
- TelnyxVoiceAppOptions
- TelnyxVoipClientOptions
- TokenConfig
- App Setup
- Portal Setup
- React Native SDK Quickstart

These cover React Native-specific setup, push notification configuration, error handling patterns, and voice client options that differ from the web-based React SDK described above.
