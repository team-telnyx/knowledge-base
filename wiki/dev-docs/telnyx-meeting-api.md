---
title: Telnyx Meeting API
summary: Telnyx Meeting lets your agent join third-party calls as a programmable participant
  on Google Meet, Zoom, and Microsoft Teams. The fully managed bot captures live transcripts,
  can speak and post to chat, and generates summaries and action items through the
  Meeting API.
sources:
- url: https://developers.telnyx.com/docs/meeting
updated_at: 2026-12-15T16:12:42Z
---

# Telnyx Meeting API

Telnyx Meeting lets your agent join third-party calls as a programmable participant on Google Meet, Zoom, and Microsoft Teams. The fully managed bot captures live transcripts, can speak and post to chat, and generates summaries and action items through the Meeting API.

## Overview

Telnyx Meeting gives your agent a seat in third-party meetings. Point it at a Google Meet, Zoom, or Microsoft Teams link and a programmable participant joins the room -- it captures the live transcript, can speak and post to chat, and generates summaries and action items.

The virtual participant, aka bot, is a fully managed Telnyx service -- you drive it through the Meeting API and read back the transcript, speech, chat, and summaries it produces, with nothing to run or operate yourself.

## The Workflow

Point the bot at a meeting URL. It joins as a visible participant and starts capturing audio. Join now or schedule ahead with `join_at`. Configure the bot’s name, camera image, Meeting Recording, and Leave Policy.

While the meeting runs, read the transcript as people speak, plus who joined and what was said in chat. The bot is a participant, not just a recorder -- it can speak back, post to chat, and be interrupted.

When the meeting ends, the transcript is finalized. Set `summarize_on_end: true` for a summary, or request action items and other artifacts separately. Export Google Meet and Teams recordings to your Telnyx Storage bucket and track completion through the API or webhooks.

## Supported Platforms

Google Meet, Zoom, and Microsoft Teams. The platform is detected automatically from the meeting URL.

See Release Changes for request, response, and feature updates.

## Next Steps

- Quick Start -- send the bot to a meeting and read the results, four curl commands end to end
- Meeting MCP Server -- connect an AI agent to 19 dedicated Meeting tools over stateless Streamable HTTP
- [Join a Meeting](join-a-meeting--part-1.md) -- create a meeting session and send the bot
- Live Transcript -- follow the transcript stream in real time
- Meeting Presence -- how the bot appears in the meeting, from its roster name to its camera tile
- [Controlling the Bot](controlling-the-bot.md) -- make it speak, post to chat, or run an assistant
- Collect Results -- read the finalized transcript and summary
- Webhooks -- receive session events on your own endpoint
