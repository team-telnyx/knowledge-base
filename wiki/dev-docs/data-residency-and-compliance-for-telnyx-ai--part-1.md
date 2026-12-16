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

*Part 1 of 3 — see also: [Part 2](data-residency-and-compliance-for-telnyx-ai--part-2.md), [Part 3](data-residency-and-compliance-for-telnyx-ai--part-3.md)*

Covers where Telnyx AI data is processed and stored across Inference API, Voice AI Assistants, and web chat, including opt-in region pinning, storage controls, STT/TTS/LLM providers, and retention/training settings.

## Processing vs. Storage: The Key Distinction

Telnyx AI products handle processing location and storage location differently. Processing (in transit) is latency-based by default and influenced by the ingress domain or anchorsite, but not guaranteed. Storage (at rest) is a hard control governed by the [Data Locality](/docs/account-setup/data-locality) setting (US, EU, APAC, or Middle East).

| Product | Processing in Transit | Storage at Rest |
| --- | --- | --- |
| **Inference API** | Latency-based by default; influenced by ingress domain. Opt in per request with `region` + `mode: "strict"`. | Chat completions: not stored. Responses endpoint: governed by data locality setting. |
| **Voice AI Assistants** | Influenced by anchorsite. Opt in per assistant with `privacy_settings.in_transit_data_locality`. | Governed by data locality flag + data-retention setting. |
| **AI Assistant web chat** | Latency-based by default. Opt in per assistant with `privacy_settings.in_transit_data_locality`. | Governed by data locality flag + data-retention setting. |

The data locality flag and anchorsite are **not** guaranteed controls for live processing — only the opt-in controls (strict mode or `in_transit_data_locality`) are hard guarantees.

## Inference API

### Where is Inference Processing Performed?

Processing in transit is **latency-based**, influenced by the ingress domain, not by the data locality setting. Telnyx will endeavor to process in the preferred region but does not guarantee it:

| Ingress Domain | Preferred Region |
| --- | --- |
| `api.telnyx.com` | US |
| `api.telnyx.eu` | EU |
| `api.telnyx.com.au` | APAC |

During failover or capacity events, requests may be processed at the next-lowest-latency region rather than failing. See [Inference Regions & Availability](/docs/inference/models/regions) for GPU region details.

### Does Inference Store My Data?

- **Chat completions endpoint** — does **not store** request or response data.
- **Responses endpoint** — **stores conversations**. For stored data, the [Data Locality](/docs/account-setup/data-locality) setting dictates the storage region.

### Can Inference Traffic Be Pinned to a Specific Region?

Yes, per request, as an opt-in. Send `region` with `mode: "strict"`:

```json
{
  "model": "moonshotai/Kimi-K2.6",
  "messages": [{ "role": "user", "content": "Hello" }],
  "region": "EU",
  "mode": "strict"
}
```

The `region` field uses the same vocabulary as the Data Locality setting — `USA`, `EU`, `AUS`, `UAE`.

- **`mode: "strict"`** — Inference is performed in that region or the request **fails with a 422**. It is never redirected, and no fallback may take it out of the region.
- **`mode: "preferred"`** — Default when `region` is set. That region is tried first, another is used when the model cannot be served there. Useful for proximity but **not** a residency control.

Omitting `region` leaves latency-based behavior unchanged.

`strict` governs only **where inference runs**. It does not cover request ingress, authentication, logging, billing, or operational handling. Contractual terms are in the [Terms and Conditions of Service](https://telnyx.com/legal/terms), [DPA](https://telnyx.com/legal/data-processing-addendum), and [AI-Enabled Services Addendum](https://telnyx.com/legal).

Practical notes:

- Supported for **Telnyx-hosted models only**. A request routed to an external provider (`openai/*`, `anthropic/*`, or custom base URL) returns **400** rather than being served elsewhere.
- Not every model is deployed in every region. A strict request to a region where the model is not available returns a **422** that distinguishes "does not exist" from "currently unavailable".
- **`strict` requires the matching ingress domain.** A strict request must be *received* in the region it pins. Sending it to another region's domain returns **422** rather than forwarding it.

| `region` | Ingress Domain |
| --- | --- |
| `USA` | `api.telnyx.com` |
| `EU` | `api.telnyx.eu` |
| `AUS` | `api.telnyx.com.au` |
| `UAE` | `api.telnyx.me` |

`mode: "preferred"` and requests without a `region` are unaffected by ingress domain. Available on Chat Completions, Responses, and Anthropic Messages endpoints.

## Voice AI Assistants

### Where is Voice AI Assistant Processing Performed?

Processing location is **influenced by the anchorsite** on the assistant's TeXML application — not by the data locality flag. Setting the anchorsite (e.g., Frankfurt for EU) directs media/processing to that region under normal conditions.

The anchorsite is **not a hard control**. Under failover or capacity events, processing can shift to another region rather than failing.

To require in-region processing, enable `privacy_settings.in_transit_data_locality` on the assistant. The call's model calls and speech services then run in your data-locality region, and a call that cannot be handled there fails instead.

### Where is Voice AI Assistant Data Stored?

Storage at rest is a hard control, governed by the [Data Locality](/docs/account-setup/data-locality) flag. Retention of conversation content is further controlled by the **data-retention** setting.

### Are Call Audio, Transcripts, Prompts, or Recordings Handled Outside the Configured Region?

- **Processing** — influenced by the assistant's anchorsite, not guaranteed unless `privacy_settings.in_transit_data_locality` is enabled.
- **Storage at rest** — a hard control following the data locality flag.

Telnyx does **not** guarantee blanket "EU-only processing." Some components — third-party STT/TTS providers or operational handling — may involve activity outside a single region. See the [STT, TTS, and LLM providers](#stt-tts-and-llm-providers-voice-ai) section.

### Example: EU-Focused Voice AI Setup

A typical EU-oriented configuration combines:

- **Data locality:** EU (Germany) — hard control over storage at rest
- **Anchorsite on TeXML app:** an EU site (e.g., Frankfurt) — influences media/processing, not guaranteed
- **Voice API endpoint:** `api.telnyx.eu`
- **SIP endpoint:** `sip.telnyx.eu`
- **`privacy_settings.in_transit_data_locality`:** `true` — requires model calls and speech services to run in the EU, or fail

Self-hosted STT/TTS providers and LLM matter for compliance.
