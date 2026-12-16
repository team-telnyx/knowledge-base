---
title: Telnyx Voice API Features
summary: Comprehensive guide to Telnyx Voice API capabilities including real-time
  media streaming, noise suppression, voice payments, call queueing, recording redaction,
  SIPREC, speech-to-text, recording storage, webhook handling, and TeXML-based call
  control.
sources:
- url: https://developers.telnyx.com/docs/voice/programmable-voice/media-streaming
- url: https://developers.telnyx.com/docs/voice/programmable-voice/noise-suppression
- url: https://developers.telnyx.com/docs/voice/programmable-voice/pay
- url: https://developers.telnyx.com/docs/voice/programmable-voice/queueing-calls
- url: https://developers.telnyx.com/docs/voice/programmable-voice/receiving-webhooks
- url: https://developers.telnyx.com/docs/voice/programmable-voice/recording-redaction
- url: https://developers.telnyx.com/docs/voice/programmable-voice/sending-commands
- url: https://developers.telnyx.com/docs/voice/programmable-voice/siprec-client
- url: https://developers.telnyx.com/docs/voice/programmable-voice/siprec-server
- url: https://developers.telnyx.com/docs/voice/programmable-voice/speech-to-text
- url: https://developers.telnyx.com/docs/voice/programmable-voice/storing-call-recordings
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-answering-machine
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-bin-dynamic
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-fundamentals
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-instruction-fetching
updated_at: 2026-12-15T16:23:34Z
---

# Telnyx Voice API Features

*Part 2 of 2 — see also: [Part 1](telnyx-voice-api-features--part-1.md)*

Comprehensive guide to Telnyx Voice API capabilities including real-time media streaming, noise suppression, voice payments, call queueing, recording redaction, SIPREC, speech-to-text, recording storage, webhook handling, and TeXML-based call control.

## TeXML Fundamentals

XML-based call control fetched from application URLs on inbound calls or via [TeXML Calls API](https://developers.telnyx.com/api-reference/texml-rest-commands/initiate-an-outbound-call) / SIP "park outbound" on outbound calls. Applications configure webhook URL, failover URL, HTTP method, and call progress event URL. Responses must be valid XML with `<Response>` root, HTTP 200 OK.

### Dynamic TeXML Bins

Mustache templates generate dynamic TeXML. Use `{{variable}}` syntax, list iteration (`{{#Name}}...{{/Name}}`), and conditionals (`if`/`elseif`/`else` with `==` and `!=` operators).

### Answering Machine Detection

AMD in synchronous mode (results in `StatusCallback`, instructions wait) or asynchronous mode (`AsyncAmdStatusCallback` runs in parallel). `MachineDetection` accepts `Enable`, `Disable`, `DetectMessageEnd`; `DetectionMode` is `Regular` or `Premium`. Results include `AnsweredBy` (`human`, `machine_start`, `machine_end_beep`, `machine_end_silence`, `machine_end_other`, `fax`, `unknown`) and `MachineDetectionDuration`.

## Reference Integrations

GitHub examples: [WebSocket + Node.js transcription demo](https://github.com/team-telnyx/demo-node-telnyx/tree/master/websocket-demos/websocket), [DeepGram transcription](https://github.com/team-telnyx/demo-node-telnyx/tree/master/websocket-demos/websocket-deepgram-transcription), [OpenAI speech-2-speech](https://github.com/team-telnyx/demo-node-telnyx/tree/master/websocket-demos/websoket-openai-demo), and [Pipecat Python chatbot](https://github.com/pipecat-ai/pipecat-examples/tree/main/telnyx-chatbot).
