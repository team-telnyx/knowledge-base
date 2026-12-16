---
title: Data Residency and Compliance for Telnyx AI
summary: Covers where Telnyx AI data is processed and stored across Inference API,
  Voice AI Assistants, and web chat, including opt-in region pinning, storage controls,
  STT/TTS/LLM providers, and retention/training settings.
sources:
- url: https://developers.telnyx.com/docs/inference/data-residency
updated_at: 2026-12-15T16:09:46Z
---

# Data Residency and Compliance for Telnyx AI

*Part 3 of 3 — see also: [Part 1](data-residency-and-compliance-for-telnyx-ai--part-1.md), [Part 2](data-residency-and-compliance-for-telnyx-ai--part-2.md)*

Covers where Telnyx AI data is processed and stored across Inference API, Voice AI Assistants, and web chat, including opt-in region pinning, storage controls, STT/TTS/LLM providers, and retention/training settings.

## Data Retention and Model Training

### What Does the Data-Retention Setting Control?

The **data-retention** privacy setting (`privacy_settings.data_retention`) is **enabled by default**. When disabled, the assistant stops persisting conversation content while continuing minimum processing needed to run and bill.

When **disabled**, conversation content is **not retained**:

| Item | Behavior When Retention Is Off |
| --- | --- |
| Conversation messages/transcripts | Not persisted |
| Insights | Not retained (may be computed transiently in-memory) |
| Transcript/answer in observability logs | Replaced with placeholders |
| LLM request/response logging | Disabled |
| TTS cache | Disabled |

Still retained (minimal records):

| Item | Behavior When Retention Is Off |
| --- | --- |
| Latency/timing metrics | Retained |
| Billing/security/fraud records | Retained as required |

The flag governs retention of **conversation content**. Storage region is still controlled by [Data Locality](/docs/account-setup/data-locality). Recordings are governed separately.

### What Does the PII-Redaction Setting Control?

The **PII-redaction** setting (`privacy_settings.pii_redaction`) applies to voice conversations (phone calls, WebSocket, WebRTC). Web chat and SMS/WhatsApp are not redacted.

At the API level, values are `disabled` (default) and `redact`. When set to `redact`, PII is replaced with placeholders like `<PII:name/>` **when stored**:

| Item | Behavior When Redaction Is On |
| --- | --- |
| Stored conversation history (transcript) | PII replaced with placeholders |
| Stored tool-call arguments | PII replaced with placeholders |
| Webhook tool response bodies | PII replaced with placeholders |
| Insights | Generated from stored (redacted) messages |

Redaction runs after the LLM generates its reply, at the moment the message is written to conversation history. The **live conversation is not redacted** — the LLM sees full content, and tools receive full values during the call.

Not redacted:

- Call recordings (use `telephony_settings.recording_settings.redaction` instead)
- Payloads delivered **during the call** (webhooks, tool requests)
- `call.conversation.ended` webhook deliveries (served from live memory)

Detected PII categories:

| Placeholder | Detected Category |
| --- | --- |
| `<PII:name/>` | Full names of individuals |
| `<PII:address/>` | Street addresses, location details |
| `<PII:phone/>` | Phone numbers |
| `<PII:email_address/>` | Email addresses |
| `<PII:ssn/>` | Social security numbers |
| `<PII:credit_card/>` | Credit card numbers |
| `<PII:ip_address/>` | IP addresses |
| `<PII:dob/>` | Dates of birth |
| `<PII:license/>` | Driver's license and license numbers |
| `<PII:account/>` | Bank or account numbers |
| `<PII:other/>` | Other identifiers unique to a person |

Not detected (left as-is): business/company names, general locations, job titles, and mentions of PII types.

**Interaction with `data_retention`:** The two settings are independent. When retention is disabled, no transcript or insights are stored — but webhook-tool response bodies are still logged, so `pii_redaction` still matters for those.

**Chat and messaging channels:** `pii_redaction` applies to voice only. Web chat and SMS/WhatsApp turns store values as-is; redacting history would remove data the assistant needs in later turns. For SMS/WhatsApp, combining `pii_redaction: "redact"` with messaging is rejected with `400`.

Redaction runs only when a message is stored. Enabling it does not redact previously stored conversations.

### Can a Customer Opt Out of Model Improvement / Training / Evaluation?

Customer data handling for model training is governed by Sections 3.1 and 3.5 of the [Telnyx Data Processing Addendum](https://telnyx.com/legal/data-processing-addendum).

## Usage Reporting and Billing

Usage can be broken down by assistant, phone number, or metadata/tag. For subscriber-level or per-tag billing breakdowns, contact [support](mailto:support@telnyx.com). See [Agent Observability](/docs/inference/ai-assistants/agent-observability) and [Session Analysis](/docs/reporting/session-analysis).
