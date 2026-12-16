---
title: Telnyx Agent Browser API
summary: Agent Browser exposes an isolated, short-lived Chromium instance through
  a single REST API for AI agents. Create a session with an allowed-domain policy,
  navigate, observe the DOM to get semantic element references, then click/fill/select
  by ref and capture screenshots — every action returns structured JSON, and errors
  are split between HTTP-level request errors and in-body execution failures.
sources:
- url: https://developers.telnyx.com/docs/agent-browser
- url: https://developers.telnyx.com/docs/agent-browser/actions
- url: https://developers.telnyx.com/docs/agent-browser/getting-started
- url: https://developers.telnyx.com/docs/agent-browser/observations
- url: https://developers.telnyx.com/docs/agent-browser/sessions
updated_at: 2026-12-15T16:32:22Z
---

# Telnyx Agent Browser API

*Part 2 of 2 — see also: [Part 1](telnyx-agent-browser-api--part-1.md)*

Agent Browser exposes an isolated, short-lived Chromium instance through a single REST API for AI agents. Create a session with an allowed-domain policy, navigate, observe the DOM to get semantic element references, then click/fill/select by ref and capture screenshots — every action returns structured JSON, and errors are split between HTTP-level request errors and in-body execution failures.

## Observations

The API uses a **semantic observation model**: instead of pixel coordinates, you observe the DOM to get element references (`refs`), then use those refs to interact with elements.

### Interaction Loop

```
navigate → observe → click / fill / select
    ▲           │             │
    │           │             │  uses observation_id + ref
    │           │             ▼
    └───────────┘   (navigation invalidates observation)
```

1. Navigate to a URL within `allowed_domains`.
2. Observe to capture a snapshot — returns `observation_id` and `refs`.
3. Interact using the `observation_id` and a `ref` from step 2.

### Observe Response Fields

| Field | Description |
|---|---|
| `observation_id` | Unique identifier for this observation; use with `ref` in click/fill/select. |
| `refs` | Map of element references (e.g. `e1`, `e13`) with `role` and `name`. |
| `tree` | Human-readable text rendering of the DOM. |
| `truncated` | Whether the tree was truncated due to size limits. |

Full `tree` and `refs` are delivered only in the original successful submission response when the action completes within `wait_seconds`. GET polling and idempotent replays return observation metadata with `tree: ""`, `refs: {}`, and `ref_count`. After a 202, wait for completion, then submit a fresh `observe` with `wait_seconds=25` to obtain usable refs. Do not reuse sample refs from documentation.

### Observation Expiration

The `observation_id` is invalidated when the page navigates. After any `navigate` action (including a click that triggers navigation), call `observe` again. Using a stale `observation_id` fails the action with HTTP 200 and `data.error.code: "stale_observation"` (non-retryable). A stale `ref` fails with `stale_ref`. For both, obtain a fresh observation and select a current ref.

## Error Handling

Two distinct error surfaces exist: **request errors** (HTTP error statuses with a top-level `error` object) and **execution failures** (HTTP 200 with `data.status: "failed"` or `"unknown"` and `data.error`).

### Request Errors

| HTTP | Code | Meaning |
|---|---|---|
| 400 | `validation_error` | Invalid request body or parameters (unknown fields, missing required fields, out-of-range values). |
| 401 | `10009` | Missing or invalid API key (standard Telnyx `errors[]` envelope). |
| 404 | `not_found` | Session, action, or artifact does not exist (or belongs to another org). |
| 409 | `session_not_ready` | Actions require a ready session. Poll while provisioning; terminal sessions cannot accept new actions. |
| 409 | `concurrent_action` | Another action is in flight. Wait for it to finish. |
| 409 | `idempotency_conflict` | Same `idempotency_key` with a different normalized request. |
| 429 | `quota_exceeded` | Concurrent-session quota full (retryable). |
| 503 | `execution_lost` | Request could not complete reliably (`retryable: true`); does not prove the action had no effect. Follow recovery guidance. |

### Execution Failures (HTTP 200, `data.status: "failed"`)

| Code | Meaning | Retryable |
|---|---|---|
| `policy_denied` | URL not in `allowed_domains`. | No |
| `stale_observation` | `observation_id` is no longer current; re-observe first. | No |
| `stale_ref` | `ref` no longer resolves in the current observation. | No |
| `navigation_blocked` | The browser refused the navigation. | No |
| `timeout` | Execution deadline exceeded (e.g. `timeout_ms` on `click` or `wait_for`); earlier effects not rolled back. | Yes |
| `execution_lost` | Outcome could not be determined; action is `unknown`. Session may also be terminal. | No |
| `result_too_large` | Result exceeded the 256 KiB limit; reduce result size. | No |

These codes travel in `data.error.code` within an HTTP 200 response. A `failed` or `unknown` action is terminal — inspect the cause and any effects before deciding whether a new action is safe.

### Recovering from execution_lost

Do not blindly resubmit a mutation: a lost response or `unknown` outcome may mean the action already took effect. A new idempotency key or new session does not protect against duplicating those effects.

1. If you have an action ID, retrieve that action and inspect its status. Also retrieve the session.
2. If the original submission included `idempotency_key`, repeating the **same normalized request with the same key on the same session** retrieves an existing record when one exists, even after the session closes. It does not re-execute a terminal action. If no record exists, that submission can start a new action; only attempt it when safe.
3. Without a known action ID or idempotency key, verify the outcome in the target application before repeating a mutation.
4. Poll a `provisioning` session until `ready`. A `closing`, `closed`, `failed`, or `expired` session will not become ready again; use a new session for further work only after reconciling the original outcome. `session_not_ready` carries `retryable: true`, but that flag does not make a terminal session reusable.

### Polling Actions

`wait_seconds` (0–25, default 10) limits only the submission wait, not execution time. If the action is still `queued` or `running`, the response is `202 Accepted`; execution continues. Poll the returned action ID rather than submitting it again:

```bash
curl -s https://api.telnyx.com/v2/browser_sessions/$SESSION_ID/actions/$ACTION_ID \
  -H "Authorization: Bearer ***"
```

Full observation `tree` and `refs` are delivered only in the original successful submission response when it completes within the wait. Polling and idempotent replays return observation metadata with an empty tree and refs. If you need element refs after polling, submit a new `observe` with `wait_seconds=25`.
