---
title: Telnyx AI Assistants Configuration Guide
summary: Telnyx AI Assistants are managed, configuration-first voice and chat agents
  built without writing code. This guide covers setup, conversation models, transcription
  and interruption tuning, memory, integrations, tools, per-caller credentials, testing,
  scheduled events, post-conversation processing, and realtime conversations.
sources:
- url: https://developers.telnyx.com/docs/inference/ai-assistants/integrations
- url: https://developers.telnyx.com/docs/inference/ai-assistants/interruption-settings
- url: https://developers.telnyx.com/docs/inference/ai-assistants/memory
- url: https://developers.telnyx.com/docs/inference/ai-assistants/multi-participant-calls
- url: https://developers.telnyx.com/docs/inference/ai-assistants/no-code-voice-assistant
- url: https://developers.telnyx.com/docs/inference/ai-assistants/otp-flow-testing
- url: https://developers.telnyx.com/docs/inference/ai-assistants/per-caller-credentials
- url: https://developers.telnyx.com/docs/inference/ai-assistants/post-conversation-processing
- url: https://developers.telnyx.com/docs/inference/ai-assistants/preset-webhook-parameters
- url: https://developers.telnyx.com/docs/inference/ai-assistants/realtime-conversations
- url: https://developers.telnyx.com/docs/inference/ai-assistants/scheduled-events
- url: https://developers.telnyx.com/docs/inference/ai-assistants/speech-to-speech
- url: https://developers.telnyx.com/docs/inference/ai-assistants/tools-library
- url: https://developers.telnyx.com/docs/inference/ai-assistants/transcription-settings
- url: https://developers.telnyx.com/docs/inference/ai-assistants/version-testing-traffic-distribution
updated_at: 2026-12-15T16:08:39Z
---

# Telnyx AI Assistants Configuration Guide

Telnyx AI Assistants are managed, configuration-first voice and chat agents built without writing code. This guide covers setup, conversation models, transcription and interruption tuning, memory, integrations, tools, per-caller credentials, testing, scheduled events, post-conversation processing, and realtime conversations.

## Overview

Telnyx AI Assistants are managed, configuration-first voice and chat agents built without writing code. They run on Telnyx infrastructure, natively support Voice and Messaging APIs, and integrate with enterprise platforms to access customer data, create tickets, and automate workflows during conversations.

## Getting Started

Create an assistant in the [Mission Control Portal](https://portal.telnyx.com/#/ai/assistants). Configure instructions, a greeting, and a phone number. Inject call-specific context with system variables like `{{telnyx_current_time}}`, `{{telnyx_conversation_channel}}`, `{{telnyx_agent_target}}`, and `{{telnyx_end_user_target}}`. The default Hangup tool lets the assistant end calls naturally.

See Voice Assistant for the no-code quickstart.

## Models

Native language models require no API key: `zai-org/GLM-5.3-Flash` (default), `anthropic/claude-haiku-4-5`, and `moonshotai/Kimi-K2.6`. OpenAI models like `openai/gpt-4o` require an API key stored as an integration secret.

Speech-to-speech models (GPT Live, NemotronLabs VoiceChat, Grok Voice, Fish Realtime) hear and speak in one step but delegate tool calls to a backend model. See Speech-to-Speech models and Delegation.

## Transcription & Interruption

STT providers include Deepgram (`flux` for built-in end-of-turn, `nova-3` for low latency), Azure, AssemblyAI, Soniox, and others. For turn-taking models, tune `eot_threshold`, `eot_timeout_ms`, and `eager_eot_threshold`. For non turn-taking models, use `interruption_settings.start_speaking_plan` with `wait_seconds` and endpointing tiers (`on_punctuation_seconds`, `on_no_punctuation_seconds`, `on_number_seconds`). Protect greetings with `disable_greeting_interruption`. See Transcription Settings and Interruption Settings.

## Multi-Participant Calls

Bring another participant into an active call with an Invite tool, then add a Skip Turn tool so the assistant stays silent while participants talk to each other. Keyterm Boost (supports dynamic variables) improves name recognition. After joining, the assistant uses all tools, memory, and integrations. See Multi-Participant Calls.

## Memory

Recall details from past conversations using a query language mirroring the List Conversations endpoint. Configure dynamically at conversation start via the `dynamic_variables_webhook_url`, returning `memory.conversation_query` and optional `insight_query`. Attach custom metadata and filter on it in future calls. See Memory.

## Integrations

Connect to enterprise platforms: Salesforce, HubSpot, Zendesk, ServiceNow, Jira, GitHub, and many more across Sales, Support, Engineering, IT, Work Management, Knowledge, HR, E-commerce, Finance, and Testing categories. Connect via the Integrations tab: enter credentials, enable tools, save. See Integrations for platform-specific setup and credentials.

## Tools & Credentials

The Tools Library lets you define shared tools once and assign them to any assistant — webhooks, client-side tools, handoff, transfer, DTMF, and hangup.

Preset webhook parameters (`preset_body_fields`, `preset_query_params`) are config-supplied, invisible to the model, always applied, and templatable with dynamic variables and integration secrets. Use them for account IDs and API keys.

Per-caller credentials use AES-256-GCM encrypted dynamic variables. The webhook returns ciphertext in `encrypted_dynamic_variables`; reference it with `{{variable | encryption_secret_ref}}` in MCP credentials or tool headers. Values exist only in memory at call time. See Per-Caller Credentials and Preset Webhook Parameters.

## Testing & Evaluation

Test assistants before production using simulated evaluators. OTP flow testing validates phone verification end-to-end: an evaluator calls the assistant, receives the SMS code, and reads it back or enters it via DTMF.

For live rollouts, create assistant versions and route traffic by end-user target rules or percentage splits, with the main version as fallback. Versions are retained up to 10, with rule-referenced versions preserved longer. Coval adds simulation, CI/CD regression testing, and production monitoring. See Testing, Versions & Traffic Distribution and OTP Flow Testing.

## Scheduled Events

Schedule outbound calls or SMS at a fixed future time. Phone calls support retries for busy, no-answer, failed, and canceled outcomes via `max_retries_client_errors` (0–10) and `retry_interval_secs` (60–86400). Track attempts in `call_attempts`. See Scheduled Events.

## Post-Conversation Processing

Run one extra LLM turn after a call ends to file summaries, tickets, or update records. Enable with `post_conversation_settings.enabled` (voice only). Integration, MCP, call-control, and client-side tools are NOT available post-conversation — use webhook tools or backend follow-up instead. See Post-Conversation Processing.

## Realtime Conversations

Open a WebSocket to `wss://api.telnyx.com/v2/ai/assistants/{assistant_id}/conversation` with a bearer token. Stream base64 PCM16 audio and receive speech detection events, transcripts, and audio deltas. Supports text input, vision frames, and client-side tool execution. Barge-in is automatic. See Realtime Conversations for the full frame schema.

## Best Practices

- Create integration-specific profiles with minimal permissions
- Encrypt per-caller credentials; never store plain dynamic variables as secrets
- Use preset parameters for account IDs and API keys; prefer headers over query strings
- Rotate API tokens regularly and refresh on assistant handoff
- Test integrations in non-production environments first
- Use `deepgram/nova-3` for multilingual agents with per-language voices

## Related Resources

- Dynamic Variables for per-call context injection
- Agent Observability for production call review
- [AI Assistants Portal](https://portal.telnyx.com/#/ai/assistants) and [Assistants API](https://developers.telnyx.com/api-reference/assistants/create-an-assistant)
