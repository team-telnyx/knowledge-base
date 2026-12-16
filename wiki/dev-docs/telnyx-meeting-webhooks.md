---
title: Telnyx Meeting Webhooks
summary: Telnyx Meeting webhooks push session events to your HTTPS endpoint, requiring
  signature verification and handling for retries and idempotency.
sources:
- url: https://developers.telnyx.com/docs/meeting/webhooks
updated_at: 2026-12-15T16:15:29Z
---

# Telnyx Meeting Webhooks

Telnyx Meeting webhooks push session events to your HTTPS endpoint, requiring signature verification and handling for retries and idempotency.

## Configuration
To use webhooks, specify a public HTTPS URL without embedded credentials in the `webhook_url` field when creating a session. The destination must not resolve to loopback, private, or reserved addresses, and redirects are not followed. An API-created session returns a `webhook_secret` exactly once at creation; store this value as it cannot be retrieved later. For calendar-created sessions, set `default_webhook_url` on the calendar connection and save the returned secret. Existing sessions retain their original secret if the calendar default changes.

## Events and Payload
Every delivery is an HTTP POST request with `Content-Type: application/json` and no authorization header. The payload includes an envelope with an `id` for deduplication, the event type, version, timestamp, and event data. Key event types include:
- `session.status_changed`: Contains session status and recording details.
- `transcript.completed`: Signals transcript finalization with segment counts.
- `artifact.completed` and `artifact.failed`: Report on AI artifact generation outcomes.
- `recording.exported` and `recording.export_failed`: Track video exports to customer-owned storage.
- `recording.deleted` and `recording.deletion_failed`: Report the outcome of retention policies.
- `transcript.deleted`: Signals removal of transcript segments.

New event types may be added; acknowledge unrecognized events with a 2xx response and ignore them. Individual transcript segments are not delivered via webhooks.

## Signature Verification
Each delivery includes an `X-Meeting-Bot-Signature` header in the format `t=<timestamp>,v1=<signature>`. Verify by computing the HMAC-SHA256 of the ASCII timestamp, a literal dot, and the exact raw request body bytes, then hex-encoding the result. Compare this against the `v1` value using a constant-time comparison. Do not parse or reserialize the JSON body before verification. Reject deliveries if the timestamp is outside your accepted clock skew window.

```python
import hashlib
import hmac

def verify_signature(raw_body, header, webhook_secret):
    t = header.split(",")[0].split("=")[1]
    v1 = header.split(",")[1].split("=")[1]
    expected = hmac.new(
        webhook_secret.encode(),
        t.encode() + b"." + raw_body,
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(v1, expected)
```

## Delivery and Retries
Telnyx attempts delivery up to 5 times with exponential backoff (approx. 60 seconds, doubling each retry). Each attempt has a 10-second timeout. Non-2xx responses, network errors, and timeouts consume an attempt. Duplicates can occur if a response is lost after processing; always deduplicate on the event `id`. For guaranteed receipt, consider falling back to REST polling.

## References
- [Telnyx Meeting Webhooks Documentation](https://developers.telnyx.com/docs/meeting/webhooks)
- Session Events: Session Events
- Join a Meeting: [Join a Meeting](join-a-meeting--part-1.md)
- Collect Results: Collect Results
