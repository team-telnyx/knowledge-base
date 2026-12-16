---
title: Telnyx TeXML Verbs Reference Guide
summary: Comprehensive reference for Telnyx TeXML verbs including Pay, Play, Record,
  Redirect, Refer, Reject, Say, Siprec, Start, Stop, Stream, Suppression, Transcription,
  and Text-to-Speech integration.
sources:
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/pay
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/play
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/record
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/redirect
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/refer
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/reject
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/say
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/siprec
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/start
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/stop
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/stream
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/suppression
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/transcription
- url: https://developers.telnyx.com/docs/voice/programmable-voice/tts
- url: https://developers.telnyx.com/docs/voice/programmable-voice/voice-api-commands-and-resources
updated_at: 2026-12-15T16:23:52Z
---

# Telnyx TeXML Verbs Reference Guide

*Part 2 of 2 — see also: [Part 1](telnyx-texml-verbs-reference-guide--part-1.md)*

Comprehensive reference for Telnyx TeXML verbs including Pay, Play, Record, Redirect, Refer, Reject, Say, Siprec, Start, Stop, Stream, Suppression, Transcription, and Text-to-Speech integration.

## Stream Verb

Streams call media to WebSocket endpoints in near-real-time.

### Attributes
- **url**: Destination WebSocket address
- **track**: inbound_track, outbound_track, both_tracks (default: inbound_track)
- **name**: Custom stream name
- **codec**: Audio codec specification
- **bidirectionalMode**: mp3 or rtp
- **bidirectionalCodec**: Codec for bidirectional streaming
- **bidirectionalSamplingRate**: Sampling rate (8000, 16000, 24000)
- **statusCallback**: Webhook URL for stream events
- **statusCallbackMethod**: GET or POST (default: POST)
- **enableReconnect**: Automatic reconnection (default: true)

### Additional Parameters
- **Parameter**: Custom key-value pairs sent in WebSocket start message

### Examples
Basic streaming:
```xml
<Response>
  <Start>
    <Stream url="wss://yourdomain.com/stream" track="both_tracks" />
  </Start>
</Response>
```

With parameters:
```xml
<Response>
  <Start>
    <Stream url="wss://yourdomain.com/stream" statusCallback="https://example.com/stream-events">
      <Parameter name="customer_id" value="12345" />
      <Parameter name="call_type" value="support" />
    </Stream>
  </Start>
</Response>
```

Disabled reconnection:
```xml
<Response>
  <Start>
    <Stream url="wss://yourdomain.com/stream" enableReconnect="false" />
  </Start>
</Response>
```

## Suppression Noun

Noise suppression for improving call audio quality.

### Attributes
- **direction**: inbound, outbound, both (default: inbound)
- **noiseSuppressionEngine**: Denoiser, DeepFilterNet, Krisp, AiCoustics
- **model**: Krisp model specification
- **suppressionLevel**: Intensity (0.0-100.0) for Krisp
- **family**: AiCoustics family (sparrow, quail)
- **size**: AiCoustics model size
- **enhancementLevel**: Enhancement intensity (0.0-1.0)

### Examples
Default suppression:
```xml
<Response>
  <Start>
    <Suppression direction="both" />
  </Start>
</Response>
```

Krisp engine:
```xml
<Response>
  <Start>
    <Suppression direction="inbound" noiseSuppressionEngine="Krisp" model="krisp-viva-tel-v2.kef" suppressionLevel="75" />
  </Start>
</Response>
```

Stop suppression:
```xml
<Response>
  <Stop>
    <Suppression />
  </Stop>
</Response>
```

## Transcription Noun

Real-time speech-to-text transcription service.

### Attributes
- **language**: Language for recognition (default: en)
- **interimResults**: Send intermediate results (default: false)
- **transcriptionEngine**: Google, Telnyx, Deepgram, Azure, etc.
- **transcriptionTracks**: inbound, outbound, both (default: inbound)
- **transcriptionCallback**: Webhook URL for results
- **transcriptionCallbackMethod**: GET or POST (default: POST)
- **model**: Specific transcription model
- **hints**: Keywords for Deepgram biasing
- **keyterms**: Keyterm prompting for Deepgram
- **smartFormat**: Disable Deepgram smart formatting
- **apiKeyRef**: API key reference
- **region**: Region for transcription engine

### Examples
Basic Google transcription:
```xml
<Response>
  <Start>
    <Transcription language="en" interimResults="true" transcriptionCallback="/transcription" />
  </Start>
</Response>
```

Deepgram Nova-3:
```xml
<Response>
  <Start>
    <Transcription transcriptionEngine="Deepgram" model="deepgram/nova-3" language="fr" transcriptionCallback="/transcription" />
  </Start>
</Response>
```

Azure with credentials:
```xml
<Response>
  <Start>
    <Transcription transcriptionEngine="Azure" model="azure/fast" language="en-US" apiKeyRef="your-azure-api-key-ref" region="eastus" transcriptionCallback="/transcription" />
  </Start>
</Response>
```

## Voice API Commands

Telnyx Voice API provides REST endpoints for call control and management:

### Call Operations
- [/v2/calls](/api-reference/call-commands/dial): Initiate new calls
- [/v2/calls/:id/actions/answer](/api-reference/call-commands/answer-call): Answer incoming calls
- [/v2/calls/:id/actions/hangup](/api-reference/call-commands/hangup): Terminate calls
- [/v2/calls/:id/actions/reject](/api-reference/call-commands/reject-a-call): Reject calls
- [/v2/calls/:id/actions/transfer](/api-reference/call-commands/transfer-call): Transfer calls
- [/v2/calls/:id/actions/bridge](/api-reference/call-commands/bridge-calls): Bridge calls
- [/v2/calls/:id/actions/fork_start](/api-reference/call-commands/forking-start): Start media fork

### Media Operations
- [/v2/calls/:id/actions/play_audio](/api-reference/call-commands/play-audio-url): Play audio files
- [/v2/calls/:id/actions/send_dtmf](/api-reference/call-commands/send-dtmf): Send DTMF tones
- [/v2/calls/:id/actions/speak](/api-reference/call-commands/speak-text): Text-to-speech
- [/v2/calls/:id/actions/streaming_start](/api-reference/call-commands/streaming-start): Start streaming
- [/v2/calls/:id/actions/record_start](/api-reference/call-commands/recording-start): Start recording
- [/v2/calls/:id/actions/suppression_start](/api-reference/call-commands/noise-suppression-start): Start noise suppression

### Transcription & SIPREC
- [/v2/calls/:id/actions/transcription_start](/api-reference/call-commands/transcription-start): Start transcription
- [/v2/calls/:id/actions/siprec_start](/api-reference/call-commands/siprec-start): Start SIPREC recording

### Conference Operations
- [/v2/conferences](/api-reference/conference-commands/create-conference): Create conferences
- [/v2/conferences/:id/actions/join](/api-reference/conference-commands/join-a-conference): Join conference
- [/v2/conferences/:id/actions/mute](/api-reference/conference-commands/mute-conference-participants): Mute participants

### Queue Operations
- [/v2/queues/:queue_name](/api-reference/call-commands/enqueue-call): Add calls to queues
- [/v2/queues/:queue_name/calls/:call_control_id](/api-reference/call-commands/remove-call-from-a-queue): Remove calls

### Recording Management
- [/v2/recordings](/api-reference/call-recordings/list-all-call-recordings): List recordings
- [/v2/recordings/:id](/api-reference/call-recordings/retrieve-a-call-recording): Get recording details
- [/v2/recordings/:id/transcriptions](/api-reference/call-recordings/list-all-recording-transcriptions): List transcriptions

## Status Callbacks

Most TeXML verbs support statusCallbacks for real-time event notifications:

### Pay Status Callbacks
- Progress: Status=processing, Result=pending
- Completed: Status=completed, Result=success/failed
- Fields: AccountSid, CallSid, CallSessionId, PaymentMethod, PaymentConnector

### Stream Status Callbacks
- Events: stream-started, stream-stopped, stream-error
- Includes StreamError and ErrorCode on failures

### SIPREC Status Callbacks
- Events: siprec-started, siprec-stopped, siprec-failed

### Recording Callbacks
- Events: in-progress, completed, absent
- Sent via recordingStatusCallback URL

### Transcription Callbacks
- Real-time transcription results delivered to transcriptionCallback

## Best Practices

1. Always configure action URLs for post-verb processing
2. Use statusCallbacks for real-time monitoring of long-running operations
3. Validate payment connector configurations before processing transactions
4. Handle recording failures gracefully with absent callbacks
5. Use appropriate error handling for media streaming connections
6. Configure proper timeouts for DTMF input collection
7. Test with documented test card numbers before going live
8. Ensure compliance with regional audio quality regulations
9. Monitor transcription accuracy and adjust language settings accordingly
10. Use secure connections (HTTPS/WSS) for all external callbacks
