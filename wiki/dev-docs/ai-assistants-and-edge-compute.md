---
title: AI Assistants and Edge Compute
summary: Guide for building a Telnyx Edge Compute function in Go that resolves dynamic
  variables and handles webhook tool calls for AI Assistants, with Ed25519 signature
  verification and deployment via the telnyx-edge CLI.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/guides/ai-assistant-backend
updated_at: 2026-12-15T15:57:36Z
---

# AI Assistants and Edge Compute

Guide for building a Telnyx Edge Compute function in Go that resolves dynamic variables and handles webhook tool calls for AI Assistants, with Ed25519 signature verification and deployment via the telnyx-edge CLI.

## Overview

Telnyx AI Assistants can call out to your own backend in several scenarios: resolving dynamic variables at the start of a conversation, executing webhook tool calls mid-conversation, and more. Telnyx Edge Compute is a natural fit for these callbacks — no server to manage, secrets injected at runtime, and deployment via a single CLI command.

This guide walks through building a Go function that handles both dynamic variables and webhook tool calls, using the `telnyx-ai-edge` demo app as the reference implementation.

## What you'll build

A support assistant for "Telnyx Logistics" that:

- Greets callers by name (dynamic variables resolved from the caller's phone number)
- Has a `lookup-order` tool the assistant can call to retrieve order status, carrier, and estimated delivery

Both the dynamic variable lookup and the tool call hit one Edge Compute function at a single URL.

## Prerequisites

- A Telnyx account with [Edge Compute](/docs/edge-compute/quickstart) enabled.
- The `telnyx-edge` CLI [installed and authenticated](/docs/edge-compute/quickstart).
- An existing [AI Assistant](https://portal.telnyx.com/#/ai/assistants) (or create one via API as shown below).
- Go 1.24+ installed locally (if following along with the Go sample).

## Key concepts

### Single function, two callbacks

Edge Compute routes all HTTP methods and paths under your function URL to your handler — path handling is up to your code (see Routes & Domains). The platform handles `/health/liveness` and `/health/readiness` probes automatically.

Both the dynamic variables webhook and the webhook tool call point to the same function URL, so the handler dispatches on the **request body shape** rather than the URL path:

- **Dynamic variables webhook** — Telnyx wraps the payload under `data.event_type`.
- **Webhook tool call** — the body is the flat arguments object from the tool's `body_parameters` schema (e.g. `{"order_id": "ORD-10042"}`).

You could also use separate paths (e.g. `/dynamic-variables` and `/tool/lookup-order`) if you prefer path-based routing — both approaches work. This guide uses body-shape dispatch to keep everything at a single URL.

### Webhook signature verification

Telnyx signs every dynamic-variables webhook and webhook tool call with an Ed25519 key. The signature is in the `telnyx-signature-ed25519` header, and the timestamp is in `telnyx-timestamp`. The signed message is `"{timestamp}|{raw_body}"`.

You must verify this signature to confirm the request is genuinely from Telnyx. Your org's public key is available at:

```
GET https://api.telnyx.com/v2/public_key
Authorization: Bearer <TELNYX_API_KEY>
```

The response contains `data.public` (not `data.public_key`) — the base64-encoded Ed25519 public key.

### Dynamic variables response format

The response **must** nest variables under a `dynamic_variables` key. A flat object (e.g. `{"customer_name": "James"}`) is silently ignored — variables will remain unresolved.

See the Dynamic Variables reference for full details on the DV webhook payload and resolution precedence.

### Timeout

The default dynamic variables webhook timeout is 1,500 ms. Edge Compute functions may occasionally need more time on a cold start, so consider setting `dynamic_variables_webhook_timeout_ms` to 8,000 ms (maximum 10,000 ms).

## Step 1: Scaffold the function

```bash
telnyx-edge new-func -l go -n telnyx-ai-edge
cd telnyx-ai-edge
```

This creates a `func.toml` with the registered function ID and a Go handler scaffold. The Go module **must** be named `function` (package `function`, entrypoint `Handle(w, r)`). Use `go 1.24` in `go.mod`.

## Step 2: Store the public key as a secret

Fetch your org's public key and store it as an encrypted secret:

```bash
PUBLIC_KEY=$(curl -s -H "Authorization: Bearer $TELNYX_API_KEY" \
  https://api.telnyx.com/v2/public_key | jq -r '.data.public')

telnyx-edge secrets add TELNYX_PUBLIC_KEY "$PUBLIC_KEY"
```

The function reads this secret from `os.Getenv("TELNYX_PUBLIC_KEY")` at startup. Secrets are never visible in `secrets list` — only the name is shown. Adding or changing a secret requires re-shipping the function.

## Step 3: Write the handler

The handler does three things:

1. Verifies the Telnyx Ed25519 signature on every request
2. Detects whether the request is a dynamic-variables webhook or a tool call (by body shape)
3. Returns the appropriate response

See the [Webhook signing](/docs/development/api-fundamentals/webhooks/receiving-webhooks#webhook-signing) documentation for details on signature verification.

## Step 4: Ship the function

```bash
telnyx-edge ship
```

The ship process takes 2–3 minutes. After `uploaded successfully`, poll `telnyx-edge list` until the status shows `deploy_ok`. A CLI timeout does not mean the build failed — it may still be building server-side. Save the invoke URL to point the assistant at it next.

## Step 5: Configure the AI Assistant

Set the function URL as both the dynamic variables webhook URL and the webhook tool URL on the assistant.

### Dynamic variables webhook

| Field | Value |
|-------|-------|
| `dynamic_variables_webhook_url` | `https://telnyx-ai-edge-<org>.telnyxcompute.com/` |
| `dynamic_variables_webhook_timeout_ms` | `8000` |

### Template variables in the assistant

Use `{{variable_name}}` in the assistant's instructions and greeting to reference the variables your function returns.

### Webhook tool

Add a webhook tool pointing to the same function URL with `body_parameters` describing the tool's arguments.

## Step 6: Test end-to-end

1. Call the function directly (returns 403 expected — confirming signature verification works).
2. Make a test call to the assistant via the Portal or API.
3. Verify in the conversation transcript that the greeting includes the resolved `customer_name` and the assistant can call `lookup-order`.

## Tips and gotchas

### Choosing body-shape vs path-based dispatch

Since Edge Compute routes all paths to your handler, you can use path-based routing or body-shape dispatch. If you configure separate URLs for the DV webhook and the tool, path-based routing is natural. If you point both at the same URL, body-shape dispatch is the way to go.

### Consider a higher webhook timeout

Set `dynamic_variables_webhook_timeout_ms` to 8,000 ms to give the function room on cold starts. The maximum is 10,000 ms.

### Always verify signatures

Without signature verification, anyone who knows your function URL can inject fake dynamic variables or tool responses.

### Ship takes a few minutes

A normal ship takes 2–3 minutes. Check `telnyx-edge list` for the actual status before retrying — the function may have deployed successfully.

### Secrets require re-shipping

Adding or changing a secret does not affect an already-deployed function. Run `telnyx-edge ship` again to pick up the new secret.

### The `dynamic_variables` wrapper is mandatory

Returning a flat JSON object like `{"customer_name": "James"}` will be silently ignored. Variables must be nested under `dynamic_variables`.

## Next steps

- Dynamic Variables — full reference for the DV webhook payload and resolution precedence.
- [Webhook signing](/docs/development/api-fundamentals/webhooks/receiving-webhooks#webhook-signing) — how Telnyx signs webhooks and how to verify signatures.
- Edge Compute quickstart — getting started with your first function.
- Secrets — encrypted, org-scoped environment variables.
- Bindings — pre-authenticated Telnyx API client for your function.
