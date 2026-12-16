---
title: Telnyx Programmable Fax
summary: Telnyx Programmable Fax is a RESTful HTTP API for sending, receiving, and
  managing faxes. This page covers account and portal setup, sending and receiving
  faxes via the API, webhook event handling, the email-to-fax integration sample,
  media requirements and limits, and troubleshooting via failure reasons.
sources:
- url: https://developers.telnyx.com/docs/programmable-fax/email-to-fax
- url: https://developers.telnyx.com/docs/programmable-fax/get-started
- url: https://developers.telnyx.com/docs/programmable-fax/quickstart
- url: https://developers.telnyx.com/docs/programmable-fax/receive-a-fax-api
- url: https://developers.telnyx.com/docs/programmable-fax/receiving-webhooks
- url: https://developers.telnyx.com/docs/programmable-fax/send-a-fax-api
- url: https://developers.telnyx.com/docs/programmable-fax/sending-commands
updated_at: 2026-12-15T16:20:16Z
---

# Telnyx Programmable Fax

Telnyx Programmable Fax is a RESTful HTTP API for sending, receiving, and managing faxes. This page covers account and portal setup, sending and receiving faxes via the API, webhook event handling, the email-to-fax integration sample, media requirements and limits, and troubleshooting via failure reasons.

## Overview

Telnyx Programmable Fax provides a RESTful HTTP API to send, receive, and manage faxes. Combined with the Numbers API for searching and provisioning phone numbers, it supports both inbound and outbound fax flows. Each fax is tracked with a unique `fax_id`, and delivery status is reported asynchronously via webhooks.

## Prerequisites

Before building with Programmable Fax you need:

- A Telnyx account (sign up at https://telnyx.com/sign-up).
- A phone number enabled with a Programmable Fax Application and an Outbound Voice Profile (required for outbound).
- A Telnyx V2 API Authentication key generated in the [Mission Control Portal](https://portal.telnyx.com/#/app/api-keys).
- A publicly reachable webhook URL; [ngrok](https://ngrok.com) is commonly used in development to expose a local server.
- (For email-to-fax) An AWS S3 bucket for media attachments and a Mailgun account with inbound route support.

## Quickstart: Portal Setup

1. [Sign up](https://telnyx.com/sign-up) for a Telnyx Mission Control Portal account and verify your email.
2. Create a Programmable Fax Application under "Programmable Fax" → "Add New App" in the Portal. Set a webhook URL (e.g. a [hookbin](https://hookbin.com) endpoint for testing).
3. Buy or port a phone number in the Numbers section.
4. Assign the number to your Programmable Fax Application via "My Numbers".
5. (Outbound only) Create an Outbound Voice Profile under "Outbound Voice Profiles" → "+Add New Profile" and assign the Fax Application to it.

## Sending a Fax via API

Send a `POST` request to `https://api.telnyx.com/v2/faxes` with:

- `media_url` – URL to a PDF (or convertible document) to fax.
- `connection_id` – your Fax Application / connection ID.
- `to` – destination phone number in E.164 format, or SIP URI.
- `from` – sending phone number in E.164 format.
- `Authorization: Bearer <YOUR_API_KEY>` header.

```bash
curl -X POST https://api.telnyx.com/v2/faxes \
--data-urlencode "media_url=https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf" \
--data-urlencode "connection_id=1232154810234" \
--data-urlencode "to=+13129457420" \
--data-urlencode "from=+19459457421" \
--header "Authorization: Bearer APIAuthKey_fromPortal"
```

A successful request returns HTTP `202 OK`. You then receive webhooks describing the fax lifecycle.

## Receiving a Fax via API

Configure your Programmable Fax Application's webhook URL to point at your application (use ngrok in development). When an inbound fax arrives Telnyx sends a sequence of webhooks:

- `fax.receiving.started` – transmission began.
- `fax.media.processing.started` – fax received, PDF being generated.
- `fax.received` – PDF ready; the payload includes a `media_url` (a signed AWS link, valid ~10 minutes) and `page_count`.
- `fax.failed` – transmission failed; inspect `failure_reason`.

## Webhooks and Fax Events

Telnyx delivers webhooks to the URL specified on the associated application, falling back to the failover URL if the primary is unreachable. Delivery is not ordered, may be retried, and duplicates can occur; include a `command_id` to de-duplicate.

For outbound faxes the typical webhook sequence is: `fax.queued` → `fax.media.processed` → `fax.sending.started` → `fax.delivered` (or `fax.failed`). Inbound events produce `fax.receiving.started`, `fax.media.processing.started`, `fax.received`, and `fax.failed`.

## Email to Fax Integration

A reference Python sample ([demo-python-telnyx](https://github.com/team-telnyx/demo-python-telnyx.git)) bridges fax and email via Telnyx + Mailgun + AWS S3. It requires the `.env` variables `TELNYX_API_KEY`, `TELNYX_PUBLIC_KEY`, `TELNYX_S3_BUCKET`, `TELNYX_FAX_CONNECTION_ID`, `MAILGUN_API_KEY`, `MAILGUN_DOMAIN`, and `PORT`, plus a hard-coded email↔phone mapping in an in-memory `DB`.

Receiving flow: webhook → download media → email it to the mapped address via Mailgun. Sending flow: Mailgun inbound email → extract destination from the email prefix → upload attachment to S3 → POST to the Fax API. Configure callback URLs `{ngrok-url}/faxes` (Fax Callbacks) and `{ngrok-url}/email/inbound` (Email Callbacks) in the Portal.

## Media Requirements and Limits

Each fax is checked against the following limits (on the converted PDF):

- File size ≤ 50,000,000 bytes (50 MB).
- Page count ≤ 350.
- Page dimensions ≤ 48 in (3,456 points); Letter/A4 are recommended; sizes up to A3/Tabloid are accepted.
- Supported formats include PDF; Word, RTF, and text are converted to PDF first.

## Failure Reasons

Inbound and outbound `fax.failed` webhooks carry a `failure_reason` field. Common values include `user_busy`, `receiver_no_answer`, `receiver_call_dropped`, `destination_unreachable`, `destination_invalid`, `file_download_failed`, `file_format_invalid`, `file_size_limit_exceeded`, `page_count_limit_exceeded`, `page_dimension_limit_exceeded`, `media_processing_exception`, `service_unavailable`, `account_disabled`, `connection_channel_limit_exceeded`, `outbound_profile_daily_spend_limit_exceeded`, `no_outbound_profile`, `user_channel_limit_exceeded`, `unverified_origin_not_allowed`, `unverified_destination_not_allowed`, `fax_initial_communication_timeout`, `fax_signaling_error`, `invalid_ecm_response_from_receiver`, `receiver_recovery_on_timer_expire`, `receiver_incompatible_destination`, `receiver_invalid_number_format`, `receiver_unallocated_number`, and `destination_not_in_countries_whitelist` / `destination_not_in_service_plan`.

## Next Steps

Continue with the detailed tutorials for [sending](/docs/programmable-fax/send-a-fax-api) and [receiving](/docs/programmable-fax/receive-a-fax-api) faxes, then explore [sending commands](/docs/programmable-fax/sending-commands) and [receiving webhooks](/docs/programmable-fax/receiving-webhooks).
