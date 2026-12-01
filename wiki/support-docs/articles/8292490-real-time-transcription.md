---
title: "Add real-time transcription to your Telnyx calls"
summary: "Bring the content of your phone calls into your business applications. Live transcripts can help a support team follow a customer conversation, give an assistant context for suggested answers, or provide the text for a call summary and CRM notes."
sources:
- url: "https://support.telnyx.com/en/articles/8292490-real-time-transcription"
updated_at: 2026-12-01T00:00:00Z
tags: [support-docs]
source_path: "support-docs/en--articles--8292490-real-time-transcription.md"
generated_by: incremental-support-docs-wiki
---
<!-- generated_from=support-docs/en--articles--8292490-real-time-transcription.md -->

# Add real-time transcription to your Telnyx calls

Bring the content of your phone calls into your business
applications. Live transcripts can help a support team follow a customer
conversation, give an assistant context for suggested answers, or provide the
text for a call summary and CRM notes.

Use your Telnyx connection's webhook URL to connect calls to your application.
Your application can respond when a call is answered, start transcription, and
receive text from both sides of the conversation. Users continue calling through
their existing phone system while your application handles the transcripts.

The webhook field connects the call to your application; your application starts
transcription and decides how to use the results. This guide walks through that
setup using the existing webhook and transcription capabilities.

## How it works

1. A user makes or receives a call through your Telnyx connection.
2. Telnyx sends the call event to the webhook URL configured on the connection.
3. Your application starts transcription for a selected answered call.
4. Transcript updates arrive at your application, ready to display or pass to
   your support, CRM, or assistant workflow.

The application selects which calls to transcribe. It can apply rules using
connection and telephone-number mappings. For example, you can select calls to
a support number and pass their transcripts to your support application.

### Using this with Operator Connect

This integration approach also applies to Microsoft Teams Operator Connect:
the connection already has a webhook field that can send call events to your
application. The intended flow lets users keep making and receiving calls in
Teams while the application requests and processes transcription. Map telephone
numbers to Teams users if your workflow needs individual-user attribution.

## Before you begin

- An active Telnyx SIP connection with a test number and working calls.
- For an Operator Connect integration, an assigned Teams test number and user.
- An API key authorized for the account owning the call.
- An HTTPS webhook receiver that verifies Telnyx signatures and handles duplicate
  delivery. See [Receiving webhooks](https://developers.telnyx.com/docs/voice/programmable-voice/receiving-webhooks).
- A transcription engine and language supporting the required output. This
  example uses Deepgram Nova-3 with English and
  interim results enabled.

## 1. Configure call events

Set the webhook URL on the connection carrying your calls to your application's
HTTPS endpoint. If the connection already sends events to an application, add
transcription handling to that receiver so existing call workflows continue to
receive their events.

Save the connection and verify the webhook URL. Place a test call and check that
your application receives its call events before adding transcription handling.
For Operator Connect, use the webhook field on the Operator Connect connection.

## 2. Start transcription after answer

On `call.answered`, apply the application's selection rules and read
`data.payload.call_control_id`. Send the following body to
`POST /v2/calls/{call_control_id}/actions/transcription_start`:

```json
{
  "transcription_engine": "Deepgram",
  "transcription_tracks": "both",
  "transcription_engine_config": {
    "transcription_engine": "Deepgram",
    "language": "en",
    "interim_results": true,
    "transcription_model": "deepgram/nova-3"
  },
  "command_id": "UNIQUE_ID_FOR_THIS_TRANSCRIPTION_START"
}
```

Keep the same command ID when retrying the same start operation. Deduplicate
answered events before scheduling work, and start one transcription session for
the selected call leg. Starting both related legs can produce overlapping
transcripts and additional usage.

See [Transcription start](https://developers.telnyx.com/api-reference/call-commands/transcription-start)
for the current engine-specific parameters. A successful command response
confirms acceptance; verify the subsequent transcript events.

## 3. Process transcript events

Handle `call.transcription` events and retain these fields:

| Field | Use |
| --- | --- |
| `data.id` | Deduplicate webhook deliveries. |
| `data.payload.call_session_id` | Correlate related call legs. |
| `data.payload.call_leg_id` | Identify the transcribed leg. |
| `data.payload.call_control_id` | Associate results with the start command. |
| `data.payload.transcription_data.transcription_track` | Distinguish the two audio tracks. |
| `data.payload.transcription_data.transcript` | Read the recognized text. |
| `data.payload.transcription_data.is_final` | Distinguish provisional output from a final result. |

Interim results may be revised. Maintain provisional text separately for each
track, and append deduplicated final segments to the permanent transcript. A
final segment is not necessarily the complete utterance. With this configuration,
`speech_final` indicates an utterance boundary. Deliveries can arrive
out of order; a late interim result must not overwrite finalized text.

Example final segment (identifiers are placeholders):

```json
{
  "data": {
    "id": "EVENT_ID",
    "event_type": "call.transcription",
    "payload": {
      "call_control_id": "CALL_CONTROL_ID",
      "call_leg_id": "CALL_LEG_ID",
      "call_session_id": "CALL_SESSION_ID",
      "transcription_data": {
        "transcript": "This is the external caller.",
        "is_final": true,
        "speech_final": false,
        "transcription_track": "inbound"
      }
    }
  }
}
```

Track names are relative to the selected call leg. They are not fixed labels for
the customer and business user. Establish the mapping using known speech on
both sides of an inbound and an outbound test call. Validate transfers and shared
numbers separately before applying individual-user labels.

For a simple SIP call from A to B, the track mapping depends on which leg you
select for transcription:

| Selected leg | `inbound` track | `outbound` track |
| --- | --- | --- |
| A, outgoing | A's external-caller phrase | B's business-user phrase |
| B, incoming | B's business-user phrase | A's external-caller phrase |

Individual-user attribution requires your application's identity mapping.
Select one leg with both tracks to capture both sides of the conversation.

Use the call/session IDs for live correlation. A recording ID is a separate
identifier; link recording metadata when a recording is available.

## 4. Stop transcription

Transcription stops when the call hangs up. To stop earlier, send
`POST /v2/calls/{call_control_id}/actions/transcription_stop`. Continue processing
results already in flight and use event IDs to discard duplicate deliveries.
Keep correlation state after hangup because final transcripts can arrive after
the hangup webhook. Do not discard late results solely because the call has ended.

## 5. Verify the integration

### Check transcript events in the Portal

You can inspect individual transcript events in the Telnyx Mission Control
Portal:

1. Open **Debugging → Webhook Deliveries**.
2. Select **Filters** and set the time range for your call.
3. Enter `call.transcription` in the **Webhook** field and select **Apply Filters**.

<img src="_images/real-time-transcription-webhook-filters.png" alt="Webhook Deliveries in the Telnyx Portal with Filters selected and call.transcription entered in the Webhook field" width="3840" height="1746" />

[View full-size image](_images/real-time-transcription-webhook-filters.png)

*Filter webhook deliveries by event name to find transcription updates.*

4. Open a matching delivery and inspect **Payload**. Under `transcription_data`,
   check `transcript`, `transcription_track`, and `is_final`.
5. Match `call_session_id` and `call_leg_id` to the call you are investigating.
   To narrow the results to one call, filter the webhook contents by its session ID.

Each delivery contains an individual update. Your application combines those
updates into the conversation transcript. See
[Telnyx Debugging Tools](https://support.telnyx.com/en/articles/4304872-telnyx-debugging-tools)
for more about inspecting webhook contents and delivery status.

### Test both directions

Place one inbound and one outbound test call. Speak a distinct phrase from each
side and confirm that:

1. The application receives the answered event and starts transcription once.
2. Both phrases appear, with the expected track-to-party mapping.
3. Interim and final results arrive for the selected engine.
4. Each result correlates to the intended call and leg.
5. A call excluded by the selection rules does not start transcription.
6. Transcription ends after hangup, and no active session remains.

If the start command succeeds but no text arrives, inspect webhook deliveries,
confirm speech reaches the call in both directions, and check the selected
engine and language. For rejected commands, verify account ownership, the
answered-call state, and that the call-control ID came from the same live call.
