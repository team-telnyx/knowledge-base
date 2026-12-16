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

*Part 1 of 2 — see also: [Part 2](telnyx-texml-verbs-reference-guide--part-2.md)*

Comprehensive reference for Telnyx TeXML verbs including Pay, Play, Record, Redirect, Refer, Reject, Say, Siprec, Start, Stop, Stream, Suppression, Transcription, and Text-to-Speech integration.

## Pay Verb

Collects payment information from callers via DTMF or speech input using `<Pay>`. Charges or tokenizes payment methods through configured connectors.

### Attributes
- **action**: URL for next TeXML instructions after Pay completes
- **method**: HTTP method (GET, POST) - default POST
- **statusCallback**: URL for payment progress callbacks
- **paymentConnector**: Connector name (default: Default)
- **inputMode**: dtmf or speech (speech only supported by Aliaswire)
- **chargeAmount**: Amount to charge (required for charge transactions)
- **currency**: ISO 4217 currency code (default: USD)
- **paymentMethod**: credit-card or ach-debit (default: credit-card)
- **transactionType**: charge or tokenize (auto-inferred)
- **postalCode**: true/false or specific code (default: true)
- **validCardTypes**: Space-separated card types
- **maxAttempts**: 1-3 attempts (default: 1)
- **timeout**: 1-600 seconds
- **voice**: TTS voice (default: female)
- **language**: Language code (default: en-US)

### Examples
Charge a credit card:
```xml
<Response>
  <Pay paymentConnector="MyConnector" chargeAmount="10.50" currency="USD" transactionType="charge" action="https://example.com/complete" />
</Response>
```

Tokenize a card:
```xml
<Response>
  <Pay paymentConnector="MyConnector" transactionType="tokenize" action="https://example.com/complete" />
</Response>
```

ACH debit collection:
```xml
<Response>
  <Pay paymentConnector="MyConnector" paymentMethod="ach-debit" transactionType="charge" chargeAmount="25.00" currency="USD" />
</Response>
```

### Test Cards
Test-mode connectors only accept specific card numbers:
- Visa: 4111 1111 1111 1111
- Mastercard: 5555 5555 5555 4444
- American Express: 3782 822463 10005
- Discover: 6011 1111 1111 1117
- Diners Club: 3065 9300 0902 0004
- JCB: 3566 0020 2036 0505
- UnionPay: 6200 0000 0000 0005
- Maestro: 6771 7980 2100 0008

## Play Verb

Plays MP3/WAV audio files fetched from URLs. Can play DTMF tones or country-specific ringback tones.

### Attributes
- **loop**: Repetition count (default: 1)
- **mediaStorage**: Fetch from Telnyx media storage (true/false)
- **digits**: DTMF tones to play
- **failoverUrl**: Backup audio source
- **continueOnError**: Continue script on failure (true/false)
- **ringTone**: Country-specific ringback tone

### Examples
Basic playback:
```xml
<Response>
  <Play>https://example.com/audio.mp3</Play>
</Response>
```

Ringtone:
```xml
<Response>
  <Play ringTone="us" loop="3"/>
</Response>
```

Failover:
```xml
<Response>
  <Play failoverUrl="https://backup.example.com/audio.mp3">https://example.com/audio.mp3</Play>
</Response>
```

## Record Verb

Records call audio with optional transcription.

### Attributes
- **action**: URL for next instructions when recording ends
- **method**: GET or POST (default: POST)
- **finishOnKey**: Digits to end recording
- **timeout**: Silence timeout (0 for infinite)
- **maxLength**: Max recording length in seconds (default: 3600)
- **playBeep**: Play beep before recording (default: true)
- **trim**: Remove silence (trim-silence)
- **redaction**: PCI, PII, or PHI redaction
- **channels**: single or dual (default: dual)
- **recordingStatusCallback**: URL for recording status
- **transcription**: Enable automatic transcription
- **transcriptionEngine**: Engine for transcription (A, B, Deepgram, etc.)
- **transcriptionModel**: Specific model selection
- **transcriptionLanguage**: Language for transcription (default: en-US)
- **format**: mp3 or wav (default: mp3)

### Examples
Basic recording:
```xml
<Response>
  <Record action="https://example.com/recording-complete" maxLength="30" playBeep="true" />
</Response>
```

With transcription:
```xml
<Response>
  <Record action="https://example.com/recording-complete" transcription="true" transcriptionEngine="A" transcriptionCallback="https://example.com/transcription" />
</Response>
```

Voicemail with failure handling:
```xml
<Response>
  <Say>Please leave a message at the beep. Press star when finished.</Say>
  <Record action="https://example.com/handle-recording" maxLength="20" finishOnKey="*" recordingStatusCallback="https://example.com/status" recordingStatusCallbackEvent="completed absent" />
  <Say>I did not receive a recording</Say>
</Response>
```

## Redirect Verb

Transfers call control to another TeXML document.

### Attributes
- **method**: HTTP method (GET, POST) - default POST

### Example
```xml
<Response>
  <Redirect method="POST">https://example.com/next-instructions</Redirect>
</Response>
```

## Refer Verb

Transfers a call to another SIP infrastructure.

### Attributes
- **action**: URL for next instructions after Refer completes
- **method**: HTTP method (GET, POST) - default POST

### Example
```xml
<Response>
  <Refer>
    <Sip>sip:john@example.com</Sip>
  </Refer>
</Response>
```

## Reject Verb

Rejects an incoming call. Cannot be nested.

### Attributes
- **reason**: rejected or busy (default: rejected)

### Example
```xml
<Response>
  <Reject reason="busy"/>
</Response>
```

## Say Verb

Text-to-speech functionality with multiple provider support.

### Attributes
- **voice**: TTS voice specification
- **language**: Language for speech
- **loop**: Repetition count (default: 1)
- **gender**: Male or Female (Azure only)
- **effect**: Audio effect (Azure only)
- **voiceSpeed**: Speech rate (0.1-2.0)
- **api_key_ref**: TTS provider API key reference
- **region**: Cloud region for TTS provider
- **pronunciationDictId**: Pronunciation dictionary UUID
- **languageBoost**: Language hint for Qwen3TTS

### Examples
Basic TTS:
```xml
<Response>
  <Say voice="alice">This is a premium Amazon Polly message!</Say>
</Response>
```

Multiple providers:
- **Telnyx Ultra**: Telnyx.Ultra.{voice-uuid}
- **Telnyx Native**: Telnyx.{ModelId}.{VoiceId}
- **AWS Polly**: Polly.{VoiceId} or Polly.{VoiceId}-Neural
- **Azure**: Azure.{VoiceId}
- **ElevenLabs**: ElevenLabs.{ModelId}.{VoiceId}
- **MiniMax**: Minimax.{ModelId}.{VoiceId}
- **ResembleAI**: Resemble.{ModelId}.{VoiceId}
- **Inworld**: Inworld.{Model}.{VoiceId}
- **Soniox**: Soniox.{Model}.{VoiceId}

## Siprec Verb

Starts SIP recording sessions.

### Attributes
- **connectorName**: Pre-configured external connector
- **statusCallback**: Webhook URL for SIPREC events
- **statusCallbackMethod**: GET or POST (default: POST)
- **track**: inbound_track, outbound_track, both_tracks (default: both_tracks)
- **name**: Session name for stopping
- **includeMetadataCustomHeaders**: Include custom params as metadata (default: false)
- **secure**: Encrypt media with SRTP/TLS (default: false)
- **sessionTimeoutSecs**: Session timeout duration (default: 1800)

### Example
```xml
<Response>
  <Start>
    <Siprec name="siprec_session" track="both_tracks" connectorName="my-connector" statusCallback="https://example.com/siprec_callback" />
  </Start>
</Response>
```

## Start/Stop Verbs

Controls service execution within `<Start>` and `<Stop>` containers.

### Start Nouns
- **Suppression**: Noise suppression service
- **Transcription**: Real-time transcription service
- **Stream**: Media stream over WebSocket
- **Recording**: Call recording service

### Stop Nouns
- **Suppression**: Stops noise suppression
- **Transcription**: Stops transcription
- **Stream**: Stops media streaming

### Stream Example
```xml
<Response>
  <Start>
    <Stream url="wss://yourdomain.com/stream" track="both_tracks" />
  </Start>
</Response>
```
