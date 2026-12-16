---
title: TeXML REST API Resources
summary: The TeXML REST API provides endpoints for managing voice applications, calls,
  conferences, participants, queues, recordings, secrets, SIPREC sessions, media streams,
  and transcripts. Each resource type follows a specific creation path through TeXML
  verbs or REST API calls and can be managed throughout its lifecycle.
sources:
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/applications
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/calls
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/conference-participants
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/conferences
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/queues
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/recordings
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/secrets
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/siprec
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/streams
- url: https://developers.telnyx.com/docs/voice/texml/rest-api/transcripts
updated_at: 2026-12-15T16:24:41Z
---

# TeXML REST API Resources

*Part 2 of 2 — see also: [Part 1](texml-rest-api-resources--part-1.md)*

The TeXML REST API provides endpoints for managing voice applications, calls, conferences, participants, queues, recordings, secrets, SIPREC sessions, media streams, and transcripts. Each resource type follows a specific creation path through TeXML verbs or REST API calls and can be managed throughout its lifecycle.

## SIPREC
A SIPREC session represents an active SIP Client Recording media session associated with a call, delivering call media to an external SIP recording server for compliance, monitoring, or archival purposes. SIPREC sessions are started via:

1. The [Request a SIPREC session for a call](https://developers.telnyx.com/api-reference/texml-rest-commands/request-siprec-session-for-a-call) REST API endpoint
2. The [`<Siprec>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/siprec) verb (nested in `<Start>`, synchronous execution)

Active sessions can be [updated or stopped](https://developers.telnyx.com/api-reference/texml-rest-commands/updates-siprec-session-for-a-call) via the REST API. See the [SIPREC client tutorial](https://developers.telnyx.com/docs/voice/programmable-voice/siprec-client) for configuration details.

## Streams
A stream object represents an active media streaming session delivering real-time audio from a call via WebSockets. Streams are started via:

1. The [Start streaming media from a call](https://developers.telnyx.com/api-reference/texml-rest-commands/start-streaming-media-from-a-call) REST API endpoint
2. The [`<Stream>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/stream) verb in TeXML, supporting two modes:
   - **Asynchronous** via `<Start>` — streams in parallel with the call flow
   - **Synchronous** via `<Connect>` — the call flow waits for streaming to stop

WebSocket connection authenticity can be [verified](https://developers.telnyx.com/docs/voice/programmable-voice/media-streaming#verify-the-websocket-connection). Streams are managed via the [update streaming API](https://developers.telnyx.com/api-reference/texml-rest-commands/update-streaming-on-a-call).

## Transcripts
A transcription can be enabled from TeXML in two scenarios:

1. When a [`<Transcription>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/transcription) verb is executed — audio is captured and transcription text is delivered in status callbacks
2. When a [`<Record>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/record) verb includes transcription attributes — transcription is performed on recorded audio upon recording completion

Completed transcription objects can be retrieved via the [Fetch a recording transcription resource](https://developers.telnyx.com/api-reference/texml-rest-commands/fetch-a-recording-transcription-resource) endpoint.
