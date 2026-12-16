---
title: Telnyx TeXML Overview and Core Verbs
summary: TeXML is a dialect of TwiML used to program voice flows on Telnyx, supporting
  dynamic parameters, external HTTP integration, and advanced features like AI assistants
  and WebSocket relays. This page summarizes the syntax, compatibility with TwiML,
  and the functionality of key verbs including Dial, Gather, Connect, and Conference.
sources:
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-interpreter
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-sending-http-requests
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-twiml-compatibility
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/aiassistant
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/aigather
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/conference
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/connect
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/conversationrelay
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/dial
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/enqueue
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/gather
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/hangup
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/httprequest
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/leave
- url: https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/pause
updated_at: 2026-12-15T16:24:08Z
---

# Telnyx TeXML Overview and Core Verbs

TeXML is a dialect of TwiML used to program voice flows on Telnyx, supporting dynamic parameters, external HTTP integration, and advanced features like AI assistants and WebSocket relays. This page summarizes the syntax, compatibility with TwiML, and the functionality of key verbs including Dial, Gather, Connect, and Conference.

## Basic Syntax

A TeXML document is an XML file wrapped in a `<Response>` element, which contains **verbs** (actions) and **nouns** (objects). 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Say>Thank you for calling.</Say>
  <Dial>
    <Number>+13129457420</Number>
  </Dial>
</Response>
```

## Dynamic Parameters

TeXML supports **Mustache Templates** to inject runtime variables (e.g., `{{From}}`, `{{To}}`) from webhook URL parameters. Arrays can be iterated using sections, and conditional logic is supported using `{{#if}}` statements with operators `==` and `!=`.

## TwiML Compatibility

TeXML allows easy migration from Twilio. It supports standard verbs like `<Dial>`, `<Gather>`, `<Say>`, and `<Record>`. Notable differences include:
- **Supported in TeXML only:** `<HttpRequest>`, `<AIGather>`, `<AIAssistant>`.
- **Not supported in TeXML:** `<Pay>`, `<Client>`, `<Room>`.

## Key Verbs

### Dial
Transfers a call to a phone number (`<Number>`), SIP endpoint (`<Sip>`), conference (`<Conference>`), or queue. 
- **Simultaneous vs. Sequential:** By default, multiple `<Number>` nouns dial in parallel. Set `sequential="true"` to dial one by one.
- **Machine Detection:** Supports Answering Machine Detection (AMD) with configurable thresholds.
- **Recording:** Supports single/dual channel recording with redaction options for PCI/PII.

### Gather
Collects DTMF input or speech. 
- **Speech Recognition:** Integrates with engines like Deepgram, Google, and Azure. Supports specific models (e.g., `deepgram/nova-3`) and features like `hints` and `keyterms` for biasing.
- **IVR:** Nested `<Say>` or `<Play>` tags create interactive menus.

### Connect
Starts synchronous services. Sub-nouns include:
- **ConversationRelay:** Routes calls to a WebSocket server for custom AI logic. Supports multilingual settings via `<Language>` child nodes, background audio, and partial prompts.
- **AIAssistant:** Starts a managed Telnyx AI voice agent. Supports joining existing conversations and sending message history callbacks.
- **Stream:** Starts media streaming over WebSocket.

### AIGather
Collects structured information using AI. Requires a `<Parameters>` node containing a JSON Schema describing the data to extract. Supports custom voices and tool calling (e.g., transfer, hangup).

### Conference
Connects callers to a shared room. 
- **Management:** Attributes control muting, max participants, and recording.
- **Moderation:** `startConferenceOnEnter` and `endConferenceOnExit` allow for moderated flows.
- **Webhooks:** Supports specific events for `start`, `end`, `join`, `leave`, and `speaker`.

## HTTP Integration

The `<HttpRequest>` verb sends external requests without a dedicated server.
- **Sync/Async:** By default, requests are async. Set `async="false"` to wait for the response and execute an `action` URL with the result.
- **Secrets:** Store API keys in Telnyx secure storage and reference them in TeXML using `{{#secret}}name{{/secret}}`. Secrets are redacted from logs.

## Other Verbs

- **Enqueue/Leave:** Manage call queues with wait URLs.
- **Hangup:** Ends the current call.
- **Pause:** Waits for a specified duration (1-180s).
- **Play/Say:** Plays audio or synthesizes speech.

For exhaustive attribute lists and callback payloads, refer to the specific verb documentation in the Telnyx API reference.
