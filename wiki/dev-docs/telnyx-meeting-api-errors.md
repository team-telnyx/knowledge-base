---
title: Telnyx Meeting API Errors
summary: Overview of error responses returned by Telnyx Meeting endpoints, including
  the error object structure, authentication and rate-limit behaviors, and a reference
  table of possible error codes and recommended actions.
sources:
- url: https://developers.telnyx.com/docs/meeting/errors
updated_at: 2026-12-15T16:13:15Z
---

# Telnyx Meeting API Errors

Overview of error responses returned by Telnyx Meeting endpoints, including the error object structure, authentication and rate-limit behaviors, and a reference table of possible error codes and recommended actions.

Meeting endpoints return failures as a non-2xx HTTP response containing a **single `error` object at the top level**. Branch on `error.code` for programmatic handling and display `error.message` for human-readable diagnostics:

```json
{
  "error": {
    "code": "not_found",
    "message": "meeting session not found"
  }
}
```

Failures occurring before the request reaches the Meeting service — such as authentication errors, permission issues, or rate limits — use the **[general API error codes](/docs/development/api-fundamentals/api-errors)** with the standard plural `errors` envelope. For example, a missing or invalid API key returns `401` with `[{"errors": [{"code": "10009", ...}]}]`, not the single-`error` shape above. Recognized pre-service failures include `403`, `429` (with optional `Retry-After`), and `503`. Some gateway-level failures such as `502` may return a plain-text body with no JSON envelope, so always parse error responses defensively.

## Meeting Error Codes

The table below lists every `error.code` returned by Meeting endpoints along with the corresponding HTTP status, title, detail, and recommended action:

| Code | HTTP | Title | Detail | Action |
| --- | --- | --- | --- | --- |
| `unauthorized` | `401` | Invalid or missing credentials | Service-level authentication failure; the gateway rejects a missing or invalid key before this code is typically reached. | Send your Telnyx API key as a bearer token in the `Authorization` header ("Bearer" is case-sensitive). |
| `not_found` | `404` | Meeting session not found | No session with the supplied id belongs to the authenticated account. | Verify the session id and ensure it was created by the same account. |
| `invalid_request` | `400`, `413` | Request rejected | A request field is invalid or disallowed, for example a disabled `webhook_url`. | Correct the field named in `error.message` and retry. |
| `invalid_state` | `409` | Operation not valid for the session status | The operation requires a different lifecycle status, for example only `scheduled` sessions can be updated. | Read the session status first and retry once it reaches the required state. |
| `unsupported_capability` | `422` | Capability not supported on this platform | The requested capability, such as avatar video, is unavailable on the detected meeting platform. | Check the platform's capabilities before enabling the feature, or omit it. |
| `not_configured` | `503` | Feature not configured | A required integration is not configured for the account. | Complete the feature’s setup for your account before retrying. |
| `assistant_lookup_unavailable` | `503` | Assistant lookup unavailable | The AI Assistant could not be read to check its [digital avatar](/docs/meeting/digital-avatars) at session creation. | Retry with backoff. |
| `capacity_exceeded` | `429` | Meeting capacity reached | The service cannot accept another meeting right now. | Back off and retry the original create request with the same idempotency key. |
| `auth_overloaded` | `429` | Authentication overloaded | Authentication is temporarily overloaded. | Honor any `Retry-After` header in the response. |
| `forbidden` | `403` | Credential not permitted | The authenticated credential may not perform the operation. | Use a permitted credential. |
| `calendar_managed` | `409` | Calendar controls the schedule | A calendar-created session cannot be edited through the session PATCH route. | Update the calendar event or calendar auto-join settings instead. |
| `edit_in_progress` | `409` | Schedule edit pending | A different schedule edit is still being resolved. | Read the session and retry the same changes, rather than submitting a new edit. |
| `already_connected` | `409` | Calendar already connected | This user already has a connection for the calendar platform. | Use the existing connection. The OAuth callback displays an HTML result. |
| `chat_not_sent` | `502` | Chat not sent | The chat message was not sent. | Retry if appropriate. |
| `chat_delivery_unknown` | `502` | Chat delivery uncertain | The message may or may not have been delivered. | Check meeting chat and `chat.sent` events before retrying; each request is a new send. |
| `tts_error` | `502` | Text-to-speech failure | Speech synthesis failed. | Retry with different text or voice. |
| `provider_error` | `502` | Meeting operation failed | Joining, editing, leaving, or media delivery failed. | Read the session before retrying; a failed response does not always mean the operation had no effect. |
| `oauth_exchange_failed` | `502` | Calendar authorization failed | Calendar authorization could not be completed. | Restart the calendar connection. The callback displays an HTML result. |
| `auth_unavailable` | `503` | Authentication unavailable | Authentication could not be completed. | Retry with backoff. |
| `internal_error` | `500` | Internal server error | An unexpected service failure occurred. | Retry reads with backoff; reconcile action outcomes before retrying writes. |
| `transcript_deleted` | `409` | Transcript deleted | An artifact was requested for a session whose transcript has been [deleted](/docs/meeting/collect-results#delete-the-transcript). | Do not retry. Artifacts generated before deletion remain readable. |

## Retry Behavior

Retrying Meeting API operations depends on whether they are idempotent:

- **Session creation**: Send an `idempotency_key` and safely replay the identical request after a timeout, `429`, or temporary `503`. A successful replay returns `200` instead of `201`. If the key conflicts with another configuration, or the join has been cancelled or its retry window has expired, resolve the resulting `409` before starting a new join.
- **Scheduled-session edit**: Read the session after a timeout or `503`, then retry the same changes.
- **Leaving**: Can remain in a `leaving` state while completion is pending. Wait for a terminal status before proceeding.

Chat, speech, and artifact creation are **not idempotent**. Automatically repeating these operations risks duplicating messages, speech, or billed artifacts. See [Chat](/docs/meeting/control/chat#responses-and-retries) and [Collect Results](/docs/meeting/collect-results) for guidance.

## Related Resources

- [Join a Meeting](/docs/meeting/join-meeting) — create a meeting session and send the bot
- [Controlling the Bot](/docs/meeting/control) — actions that require an `active` session
- [API Fundamentals: API Errors](/docs/development/api-fundamentals/api-errors) — general error envelopes for authentication and permission failures
