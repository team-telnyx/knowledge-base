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

*Part 1 of 2 — see also: [Part 2](telnyx-agent-browser-api--part-2.md)*

Agent Browser exposes an isolated, short-lived Chromium instance through a single REST API for AI agents. Create a session with an allowed-domain policy, navigate, observe the DOM to get semantic element references, then click/fill/select by ref and capture screenshots — every action returns structured JSON, and errors are split between HTTP-level request errors and in-body execution failures.

## Overview

Agent Browser gives your application an isolated, short-lived Chromium instance through one API: create a browser session, navigate to pages within an allowed domain list, observe the DOM to get element references, interact with elements (click, fill, select), and take screenshots. It is built as a primitive for AI agents — every action returns structured JSON ready to feed a model as tool output. The semantic observation model means agents interact with element references instead of pixel coordinates.

The interaction loop is: **navigate → observe → click / fill / select**. Navigation (including any click that triggers a navigation) invalidates the prior observation, so re-observe before further interaction by ref.

## Capabilities

| Capability | Endpoint | Returns |
|---|---|---|
| Create Session | `POST /v2/browser_sessions` | An isolated browser session |
| Navigate | `POST /v2/browser_sessions/:id/actions` | Page load with URL and title |
| Observe | `POST /v2/browser_sessions/:id/actions` | Element references (`refs`) and a text tree of the DOM |
| Click / Fill / Select | `POST /v2/browser_sessions/:id/actions` | Interaction with elements by ref |
| Screenshot | `POST /v2/browser_sessions/:id/actions` | A downloadable screenshot artifact |
| Batch | `POST /v2/browser_sessions/:id/actions` | Multiple actions in one request (1–50, sequential) |

## Sessions

A browser session is an isolated, short-lived Chromium instance with network access restricted to the domains you allow. Creation returns HTTP 201. Only a `ready` session accepts new actions.

### Create a Session

```bash
curl -X POST https://api.telnyx.com/v2/browser_sessions \
  -H "Authorization: Bearer ***" \
  -H "Content-Type: application/json" \
  -d '{
    "policy": { "allowed_domains": ["example.com", "*.example.com"] },
    "limits": { "lifetime_s": 600, "idle_timeout_s": 120 }
  }'
```

### Policy

`allowed_domains` (string[], 1–50 patterns, required) restricts which domains the browser can navigate to. Matching is exact-only — no implicit subdomain matching.

| Pattern | Matches | Does NOT match |
|---|---|---|
| `example.com` | `example.com` | `www.example.com`, `api.example.com` |
| `*.example.com` | subdomains | `example.com` (apex) |
| `wikipedia.org` | `wikipedia.org` | subdomains |
| `*.wikipedia.org` | subdomains | `wikipedia.org` (apex) |

To allow a domain and all its subdomains, list both. Wildcard `*.` matches any subdomain but not the apex. Exact patterns match only that hostname. IP literals (e.g. `127.0.0.1`) are not allowed.

### Limits

| Field | Type | Default | Min | Max | Description |
|---|---|---|---|---|---|
| `lifetime_s` | int | 900 | 60 | 1800 | Max session duration in seconds. Values above 1800 are rejected (400). |
| `idle_timeout_s` | int | 300 | 30 | ≤ `lifetime_s` | Idle timeout in seconds. |

### Idempotency and Concurrent-Session Quota

Pass an optional `idempotency_key` (1–255 chars) in the create request body. Within the same organization, the same key and identical normalized policy, limits, and metadata return the existing session with HTTP 201 (defaults applied before comparison). A different request with that key returns `409 idempotency_conflict`. A replay does not restart a closed, failed, or expired session.

Creating a new session can return `429 quota_exceeded` with `retryable: true` when the organization's concurrent-session quota is reached. Close unneeded active sessions or wait for capacity before retrying. This is a session quota, not a per-key request-rate limit.

### Session Lifecycle

| Status | Description |
|---|---|
| `provisioning` | Session is starting up. |
| `ready` | Browser is up and accepting actions. |
| `closing` | Session is being shut down. |
| `closed` | Session closed, resources released. |
| `failed` | Session failed (see `failure_reason`, e.g. `provision_timeout`). |
| `expired` | Session exceeded its lifetime or idle timeout. |

### Manage Sessions

- **List:** `GET /v2/browser_sessions?status=ready` — filter by `provisioning`, `ready`, `closing`, `closed`, `failed`, `expired`.
- **Get:** `GET /v2/browser_sessions/:id`.
- **Close:** `DELETE /v2/browser_sessions/:id` — closing a ready session returns `status: "closed"`; an already terminal session is returned unchanged. A provisioning session returns `409 session_not_ready`; poll its state before closing again. A request that cannot be completed reliably can return `503 execution_lost` with `retryable: true`; retrieve the session state before retrying the close.

## Actions

Actions execute against a session via `POST /v2/browser_sessions/:id/actions`. Each session executes one action at a time. Use `wait_seconds` (0–25, default 10) to bound the submission wait; a 202 means the action is still `queued` or `running`, so poll the returned action ID. GET returns HTTP 200 even while running, so inspect `data.status`: `succeeded`, `failed`, `unknown`, `queued`, or `running`.

### Action Types

| Type | Requires `observation_id` | Key Fields |
|---|---|---|
| `navigate` | No | `url` (max 2048), `wait_until?` (`load` | `dom_stable` | `none`, default `load`) |
| `observe` | — | (returns `observation_id` + `refs`) |
| `click` | Yes | `observation_id`, `ref`, `wait?` (`no_wait` | `dom_stable` | `url_change`, default `dom_stable`), `timeout_ms?` (100–15000, default 5000) |
| `fill` | Yes | `observation_id`, `ref`, `value` (max 4096 chars) |
| `select` | Yes | `observation_id`, `ref`, `value` (max 1024 chars) |
| `press` | No | `key` (`Enter`, `Tab`, `Escape`, `Backspace`, `ArrowUp/Down/Left/Right`, `PageUp/Down`, `Home`, `End`) |
| `scroll` | No | `delta_x?` (−5000–5000, default 0), `delta_y?` (−5000–5000, default 0) |
| `wait_for` | No | `condition` (object), `timeout_ms?` (100–15000, default 5000) |
| `screenshot` | No | (returns artifact) |
| `batch` | Per sub-action | `actions[]` (1–50, non-recursive) |

All actions accept optional `include_observation` (bool, default false) and `idempotency_key` (string).

`wait_until` controls when `navigate` is considered complete: `load` (default, waits for the page `load` event), `dom_stable` (DOM stops changing), or `none` (return immediately after navigation is initiated).

### wait_for Conditions

- `{ "kind": "url_pattern", "pattern": "*/login" }` — wait until the URL matches a pattern.
- `{ "kind": "ref", "observation_id": "obs_...", "ref": "e1" }` — wait for an element to appear.
- `{ "kind": "text", "text": "Welcome" }` — wait for text to appear.
- `{ "kind": "dom_stable" }` — wait until the DOM stops changing.

### Screenshots

Returns an artifact with `artifact_id`, `content_type`, and `size_bytes`. Download via `GET /v2/browser_sessions/:id/artifacts/:artifact_id`, then follow the signed `download_url` (prepend the API host and authenticate). The screenshot remains downloadable until its artifact expiry; an expired signature requires a fresh metadata request.

### Batch Actions

Sub-actions run sequentially. A failed sub-action stops the batch (non-atomic — prior mutations persist). `actions[]` accepts 1 to 50 sub-actions; an empty array is rejected (400), and the array is non-recursive (nested batch → 400). `include_observation` on a batch applies to the last sub-action only. A failed sub-action stops the batch with `status: "failed"` and earlier sub-actions are not rolled back; `results[]` is present only when every sub-action completes.

### include_observation Shortcut

Add `include_observation: true` to any action to get a fresh observation in the response, saving a separate `observe` round-trip. The response includes a new `observation_id` and `refs` for the resulting page.
