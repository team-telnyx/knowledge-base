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

*Part 1 of 2 — see also: [Part 2](texml-rest-api-resources--part-2.md)*

The TeXML REST API provides endpoints for managing voice applications, calls, conferences, participants, queues, recordings, secrets, SIPREC sessions, media streams, and transcripts. Each resource type follows a specific creation path through TeXML verbs or REST API calls and can be managed throughout its lifecycle.

## Overview
TeXML applications define how inbound and outbound calls are handled using TeXML instructions. Each application instance encapsulates configuration parameters that control call behavior, instruction retrieval, and webhook interactions — where Telnyx fetches TeXML from, how call events are handled, and how call flows are executed. REST API resources mirror the lifecycle of voice operations, with objects created as calls progress through various states. See the [TeXML application fundamentals](https://developers.telnyx.com/docs/voice/programmable-voice/texml-fundamentals/index#texml-application) for more details.

## Applications
A TeXML application defines how inbound and outbound calls are handled using TeXML instructions. Configuration parameters determine where Telnyx fetches TeXML from, how call events are handled, and how call flows are executed. More details are available in the [TeXML application documentation](https://developers.telnyx.com/docs/voice/programmable-voice/texml-fundamentals/index#texml-application).

## Calls
A call object represents a single call leg, containing all state, metadata, and lifecycle information. Call objects are instantiated when:

- An outbound call is initiated via the [REST API](https://developers.telnyx.com/api-reference/texml-rest-commands/initiate-an-outbound-call)
- An inbound call reaches a phone number assigned to a TeXML application (the call is answered and instruction fetch begins immediately)
- A [`<Dial>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/dial) verb is executed inside a TeXML script — each execution creates a new call resource associated with the parent call

Call details can be retrieved via [the calls endpoint](https://developers.telnyx.com/api-reference/texml-rest-commands/fetch-a-call) up to 30 days after a call ends.

## Conferences
A conference object represents a multi-participant audio session. Conferences are instantiated when a `<Dial>` to a non-existent `<Conference>` is executed via the [`<Conference>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/conference) noun within a [`<Dial>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/dial) verb.

Once created, conferences can be managed via REST API endpoints for [fetching](https://developers.telnyx.com/api-reference/texml-rest-commands/fetch-a-conference-resource), [listing](https://developers.telnyx.com/api-reference/texml-rest-commands/list-conference-resources), [updating](https://developers.telnyx.com/api-reference/texml-rest-commands/update-a-conference-resource), and [listing recordings](https://developers.telnyx.com/api-reference/texml-rest-commands/list-conference-recordings).

## Conference Participants
A conference participant object represents an individual call leg added to a conference. Participants are instantiated when:

- A new party is dialed into a conference via the [REST API](https://developers.telnyx.com/api-reference/texml-rest-commands/dial-a-new-conference-participant)
- A call leg joins a conference via `<Dial>` with `<Conference>` in TeXML

Participant API responses return no results when:

1. The conference has completed (all participants disconnected or session terminated)
2. A participant's call leg is no longer active (hung up)
3. The participant has been explicitly [deleted](https://developers.telnyx.com/api-reference/texml-rest-commands/delete-a-conference-participant) via the REST API
4. The participant's call leg has been [updated](https://developers.telnyx.com/api-reference/texml-rest-commands/update-call) with new TeXML instructions

## Queues
A queue object represents a holding area for calls, ordered by enqueue time (First-In-First-Out). Queues can be created by:

- Sending a request to the [Create New Queue](https://developers.telnyx.com/api-reference/texml-rest-commands/create-a-new-queue) endpoint
- Executing an [`<Enqueue>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/enqueue) verb in TeXML — if a queue with the specified name doesn\'t exist, one is created automatically with default settings

Queues can be managed via REST API: [fetch](https://developers.telnyx.com/api-reference/texml-rest-commands/fetch-a-queue-resource), [update](https://developers.telnyx.com/api-reference/texml-rest-commands/update-a-queue-resource), and [delete](https://developers.telnyx.com/api-reference/texml-rest-commands/delete-a-queue-resource).

## Recordings
A recording object represents an audio recording from a call or conference. Recordings can be created in six ways:

1. Outbound call initiated with `Record=true` via the [REST API](https://developers.telnyx.com/api-reference/texml-rest-commands/initiate-an-outbound-call)
2. [`<Record>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/record) verb executed in TeXML
3. [`<Dial>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/dial) verb with recording attributes
4. `<Dial>` to `<Conference>` with recording attributes
5. Manual start via the [Request recording endpoint](https://developers.telnyx.com/api-reference/texml-rest-commands/request-recording-for-a-call)
6. Dialing a conference participant via the [REST API](https://developers.telnyx.com/api-reference/texml-rest-commands/dial-a-new-conference-participant) with recording enabled

### Redacting recordings
Sensitive information can be redacted from recordings by specifying redaction kinds: `pci` (card details), `pii` (personal details), and `phi` (health details). Redaction is configured via attributes on [`<Record>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/record), [`<Start><Recording>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/recording), [`<Dial>`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/dial), the [start recording API](https://developers.telnyx.com/api-reference/texml-rest-commands/request-recording-for-a-call), [`<Conference record="record-from-start">`](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/conference), and the [dial conference participant API](https://developers.telnyx.com/api-reference/texml-rest-commands/dial-a-new-conference-participant). See [Call Recordings Redaction](https://developers.telnyx.com/docs/voice/programmable-voice/recording-redaction) for pricing.

### Fetching and controlling recordings
Recordings can be fetched by [Recording ID](https://developers.telnyx.com/api-reference/texml-rest-commands/fetch-recording-resource), by [Conference ID](https://developers.telnyx.com/api-reference/texml-rest-commands/fetch-recordings-for-a-conference), or by [Call ID](https://developers.telnyx.com/api-reference/texml-rest-commands/fetch-recordings-for-a-call). Ongoing recordings can be updated or stopped via the [update recording API](https://developers.telnyx.com/api-reference/texml-rest-commands/update-recording-on-a-call).

## Secrets
The TeXML Secrets API securely stores credentials, API keys, tokens, and other confidential values that should not be hardcoded in TeXML or exposed in source code. Secrets are created via the [Create a TeXML secret](https://developers.telnyx.com/api-reference/texml-rest-commands/create-a-texml-secret) endpoint. See the [tutorial](https://developers.telnyx.com/docs/voice/programmable-voice/texml-sending-http-requests#using-secrets) for usage details.
