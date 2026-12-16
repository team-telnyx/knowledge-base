---
title: Voice Outreach with AI Missions
summary: AI Missions let your OpenClaw agent execute real-world workflows like finding
  caterers, making outbound calls, negotiating quotes, and summarizing results. This
  guide covers setup, execution, Portal monitoring, and review.
sources:
- url: https://developers.telnyx.com/docs/inference/missions
updated_at: 2026-12-15T16:10:52Z
---

# Voice Outreach with AI Missions

AI Missions let your OpenClaw agent execute real-world workflows like finding caterers, making outbound calls, negotiating quotes, and summarizing results. This guide covers setup, execution, Portal monitoring, and review.

## What You’ll Need

1. An [OpenClaw agent](https://docs.openclaw.ai) to execute missions.
2. A [Telnyx account](https://telnyx.com/sign-up) with an [API key](https://portal.telnyx.com/#/app/api-keys).
3. The [Telnyx Missions skill](https://clawhub.ai/teamtelnyx/skills/telnyx-toolkit) installed and configured with `TELNYX_API_KEY`.

The skill auto-selects an available phone number from your account for outbound calls.

## How It Works

The agent orchestrates three Telnyx APIs:

- **Missions API** — creates the mission, plans steps, logs events, tracks status.
- **Assistants API** — creates a voice assistant with custom prompts and schedules calls.
- **Numbers API** — finds and assigns an available phone number.

You get a complete audit trail without real-time monitoring.

## Give Your Agent a Mission

Describe tasks in natural language. Example:

> "Find catering companies in Chicago for a 50-person corporate event. Call Lakefront Catering, Chicago Grill Co, and Prairie Table Events. Get a baseline quote from the first, then negotiate with the others and recommend the best."

### Execution Flow

1. Create a mission in the Missions API.
2. Build a plan: assistant setup → baseline call → negotiation calls → comparison.
3. Create a voice assistant ("Catering Quote Negotiator") with a tailored script.
4. Assign a phone number from your account.
5. Call the first caterer for a baseline price.
6. Call remaining caterers using the best quote as leverage.
7. Monitor completions and capture insights.
8. Summarize results and recommend the best option.

### Planned Steps

The agent orders calls strategically: baseline first, then negotiations using that price as leverage. Each step has a status (`pending`, `in_progress`, `completed`, `failed`).

## Monitor Progress in the Portal

Navigate to **AI Missions** in the [Telnyx Portal](https://portal.telnyx.com) to see all missions, status, and last updated time.

### Run Details

Click **View Run** for full details — status, timing, original input, and structured result payload including per-person quotes, negotiation notes, conversation IDs, and the recommendation.

### Linked Agents and Conversations

The Portal shows created assistants linked to the run and every conversation with caller info and timestamps.

### Conversation Playback

Click any conversation for the full transcript with audio and latency metrics (STT, LLM, TTS).

## Review Call Results

After calls complete, the agent extracts structured insights using the [AI Insights API](/docs/inference/ai-insights/creating-insights) — pricing, availability, terms.

### Final Summary

Example:

> **Mission Complete: Catering Quote Negotiation**
>
> Called 3 caterers for 50-person event:
>
> | Caterer | Quote | Negotiated? | Notes |
> |---------|-------|-------------|-------|
> | Lakefront Catering | $65 | Baseline | Reference price |
> | Chicago Grill Co | $62 | Yes, down from $68 | Beat $65 quote |
> | Prairie Table Events | $65 | No match | Matched baseline |
>
> **Recommendation:** Chicago Grill Co at $62/person — $150 savings over baseline for 50 guests.

Stored as `result_summary` and `result_payload`, accessible via API and Portal.

## Voice Call Mechanics

### Assistant Creation

The agent creates an AI Assistant with:

- System prompt tailored to your request.
- Natural greeting.
- Dynamic variables (e.g., best quote injected before each call).
- Telephony features enabled.

### Number Assignment

The agent finds an available number in your account and assigns it as caller ID. You need at least one number. If none available, the agent links to the [number purchase page](https://portal.telnyx.com/#/app/numbers/search-numbers).

### Scheduling and Monitoring

Calls schedule during business hours with timezone awareness. The agent polls for completion, retrieving call status, transcript, and insights.

## Tips for Effective Missions

- Be specific: "Find 3 caterers in downtown Chicago for a 50-person lunch. Call each, get pricing, ask about dietary options, negotiate using the best quote."
- Let the agent plan first if you want review control.
- Check the Portal for live progress.
- Start small with 2-3 calls.

## What’s Next

- [AI Missions API Reference](/api-reference/missions/list-missions)
- [AI Assistants](/docs/inference/ai-assistants/async-tools)
- [AI Insights](/docs/inference/ai-insights/creating-insights)
- [Telnyx Missions Skill on ClawHub](https://clawhub.ai/teamtelnyx/skills/telnyx-toolkit)
