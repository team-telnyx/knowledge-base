---
title: Telnyx Meeting Pricing
summary: Pricing for Telnyx Meeting sessions covers bot presence and transcription
  by default at $0.02 per minute, with optional add-ons for text-to-speech, AI assistants,
  digital avatars, artifacts, and recording retention beyond the first 7 days.
sources:
- url: https://developers.telnyx.com/docs/meeting/pricing
updated_at: 2026-12-15T16:15:14Z
---

# Telnyx Meeting Pricing

Pricing for Telnyx Meeting sessions covers bot presence and transcription by default at $0.02 per minute, with optional add-ons for text-to-speech, AI assistants, digital avatars, artifacts, and recording retention beyond the first 7 days.

## Included by Default

Send a bot to a meeting and two things accrue, on every session, for as long as the bot is in the room.

**Bot presence** is the bot's time in the meeting, billed for every minute (or partial minute) from the moment it starts joining — including time waiting for admission — until it leaves, whether it speaks, transcribes, or just sits there.

**Transcription** is the live speech-to-text, running for as long as the bot is in the meeting.

| Usage | Price |
| --- | --- |
| Bot presence and transcription | `$0.02 / min` |

The rate is **$0.02 per minute** (`$1.20 / hour`), billed per minute and rounded up to the next full minute. It covers transcription with the **Deepgram Nova 3** model, the default for meeting sessions.

Carried at no additional charge:

- **Transcript & artifact storage.** Generating an artifact costs — see Artifacts below — but keeping its result is free. Live transcription itself is billed at the rate above.
- **Recording**, which happens automatically, and its retention for the first **7 days**. Keeping it longer is charged — see Recording Retention.
- **Session events, webhooks and the MCP server.** Reading what happened costs nothing.
- **Chat.** Sending or receiving messages in meeting chat is not billed.
- **The Calendar API.** Connecting a calendar, managing connections, listing tracked meetings, and deciding per-meeting whether a bot joins are all free. Only a session a bot actually joins bills.
- **Sending, scheduling and removing bots.** The session lifecycle itself is not a line item.

## Additional Integrations

Each is billed separately from the per-minute rate. Every one except recording retention is off unless you ask for it; **recording retention is the opposite** — recording happens automatically, so its retention begins billing after the free 7 days unless you delete the recording. You opt out of it, not into it.

| Addition | Price |
| --- | --- |
| Speech (TTS) | `$0.000003 / character` |
| AI Assistant | `$0.05 / min` + LLM tokens |
| Digital avatar | AI Assistant Avatars rate, on top of the assistant |
| Artifacts | Inference token rates, per request |
| Recording retention past 7 days *(automatic — opt out by deleting)* | `$0.05 / recording media hour / 30 days` |

### Speech

Text the bot speaks is billed per character at the rate for the configured `voice`, not per minute. A session that never calls `speak` and has no `speak_on_enter` incurs no speech charge at all.

Speech is currently metered as **raw text-to-speech usage**, separately from the per-minute presence meter. The intended direction is to fold an allowance into the presence rate and charge only for overage beyond it. Treat the per-character rate as accurate for what is billed today.

The default is **Telnyx TTS** at `$0.000003 / character` — roughly `$0.003` for a thousand characters, or about 150 spoken words. Any Telnyx-billed voice can be selected and rates vary, but **you cannot bring your own text-to-speech provider**: the bring-your-own-key engines on the Text-to-Speech pricing page are not available to a meeting session.

### AI Assistant

A session that attaches an `assistant` is billed the advertised voice-agent rate of `$0.05 / min` for the duration the assistant is attached. LLM tokens are a separate line item at Telnyx GPU token rates, and frontier models from Anthropic and OpenAI pass through at their own rates.

**An assistant session bills presence, plus the assistant rate in place of transcription and speech.** The `$0.05 / min` rate already includes speech-to-text and text-to-speech, so those two rows do not also apply while an assistant is attached — only presence continues alongside it.

No Call Control or telephony charges apply. The assistant reaches the meeting through the Meeting service directly rather than bridging a call, so the per-minute carrier rates on the AI Assistants pricing page are not incurred here.

Switching `audio_gate` to `full_duplex` adds a per-participant surcharge — see Audio Gate for what it changes and why it costs more.

### Digital Avatars

A Digital Avatars is the avatar configured on the attached AI Assistant, so it is billed through the assistant at the AI Assistant Avatars rate, in addition to the AI Assistant rate and its tokens. There is no separate avatar account or invoice.

- **No separate speech charge.** The avatar speaks the assistant's own audio, which the assistant rate already covers.
- **Voice-only fallback can still bill avatar minutes.** After an avatar Voice-Only Fallback, Telnyx may keep rendering it until its media session expires, and those minutes can still be billed.

### Artifacts

Artifacts are not part of any per-minute rate. Each request — `summary`, `action_items`, `decisions`, `topics`, `open_questions`, or a `custom` question — is a separate inference run on Telnyx inference infrastructure, billed at [Inference API](https://telnyx.com/pricing/inference-api) token rates for the tokens it consumes. Storing and re-fetching the result afterward is free; see Included by Default above.

Three consequences worth planning around:

- **`summarize_on_end` is a billed request.** It is convenient, not free — a session that ends with it enabled has asked for one artifact.
- **The create call is not idempotent.** Two POSTs for the same type produce two artifacts and two charges; guard the call in your own code.
- **Cost scales with transcript length, not meeting length.** Within the Collect Results limits, a long, dense meeting costs more per artifact than a short one — and asking six questions of one meeting is six runs over that same transcript.

### Recording Retention

Customer Recording exports use Storage Billing and the retention settings on your bucket. The Meeting retention rates below apply to recordings retained by the Meeting service, including Zoom recordings and existing Google Meet and Teams recordings.

Those recordings are retained **free for the first 7 days**. After that, retention is `$0.05` per recording media hour for every additional 30 days, prorated hourly at `$0.000069` per media hour retained.

Two things about that unit are easy to misread. It is charged on the **length of the recording**, not the size of the file — a one-hour recording is one media hour whatever its resolution. And it is multiplied by **how long you keep it**, so the cost of a given recording keeps accruing until it is deleted.

| Recording | Kept | Billed period | Cost |
| --- | --- | --- | --- |
| 1 hour | 7 days | none | `$0.0000` |
| 1 hour | 8 days | 1 day | `$0.0017` |
| 1 hour | 14 days | 7 days | `$0.0117` |
| 1 hour | 37 days | 30 days | `$0.0500` |
| 2 hours | 67 days | 60 days | `$0.2000` |

Deleting a recording stops the meter at `DELETE /v2/meeting_sessions/{id}/recording_media`. If you only need the transcript, delete the recording inside the free window.

## Example

A transcribe-only meeting — no assistant, and the bot never speaks — costs `$0.02 / minute` at the default **Deepgram Nova 3** model:

| Meeting length | Calculation | Bill |
| --- | --- | --- |
| 60 minutes | `60 * $0.02` | `$1.20` |
| 45 minutes | `45 * $0.02` | `$0.90` |
| 30 minutes | `30 * $0.02` | `$0.60` |
| 15 minutes | `15 * $0.02` | `$0.30` |

That is the whole bill for a session with nothing switched on. Every line in Additional Integrations is added on top: speech per character when the bot talks, the assistant rate in place of transcription on assistant sessions, one inference charge per artifact including a `summarize_on_end` summary, and the avatar rate if the assistant shows its avatar.
