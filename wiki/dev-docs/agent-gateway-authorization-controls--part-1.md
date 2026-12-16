---
title: Agent Gateway Authorization Controls
summary: Telnyx Agent Gateway lets you restrict model access via allow lists, filter
  requests and responses with guardrails, combine guardrails into reusable policies,
  and limit which MCP tools and servers each key or team can reach.
sources:
- url: https://developers.telnyx.com/docs/agent-gateway/authorization/allow-lists
- url: https://developers.telnyx.com/docs/agent-gateway/authorization/guardrails
- url: https://developers.telnyx.com/docs/agent-gateway/authorization/policies
- url: https://developers.telnyx.com/docs/agent-gateway/authorization/tool-permissions
updated_at: 2026-12-15T16:32:50Z
---

# Agent Gateway Authorization Controls

*Part 1 of 2 — see also: [Part 2](agent-gateway-authorization-controls--part-2.md)*

Telnyx Agent Gateway lets you restrict model access via allow lists, filter requests and responses with guardrails, combine guardrails into reusable policies, and limit which MCP tools and servers each key or team can reach.

## Allow Lists

Each [key](/docs/agent-gateway/authentication/keys) or [team](/docs/agent-gateway/authorization/allow-lists#teams) names the models it may use in `models`. A model outside the list is refused with `403`, and `GET {gateway_url}/v1/models` lists only the models the key may use. A key or team without a list may use every model the Agent Gateway instance serves.

### Teams

A team is a model list, a budget, and rate limits that its keys share. Send `POST /v2/agent_gateways/{id}/teams`. `name` is required, and need not be unique. The team's `id` identifies it.

```json
{
  "name": "support",
  "models": ["GLM-5.3-Flash", "Qwen3.8-27B-nothink"]
}
```

A key joins the team with the team's `id` in its `team_id`.

### List Changes

`PATCH /v2/agent_gateways/{id}/keys/{key_id}` and `PATCH /v2/agent_gateways/{id}/teams/{team_id}` replace `models` without reissuing anything. `"models": []` removes the list, and a key in a team then uses the team's list.

```json
{
  "models": ["GLM-5.3-Flash"]
}
```

### Blocked Teams

`"blocked": true` on a team makes the instance refuse every key in it. The team keeps its settings and spend, and `"blocked": false` lets its keys through again. Like every change to a team, the block reaches its keys within a minute.

### Team Deletion

`DELETE /v2/agent_gateways/{id}/teams/{team_id}` deletes a team that has no keys.

## Guardrails

A guardrail checks a model or MCP tool request, or its response, and blocks it, masks part of it, or only logs what it found. `POST /v2/agent_gateways/{id}/guardrails` adds one.

```json
{
  "name": "mask-pii",
  "modes": ["before_request"],
  "type": "content_filter",
  "settings": {
    "patterns": [
      { "name": "us_ssn", "action": "mask" },
      { "name": "email", "action": "mask" }
    ]
  }
}
```

### Modes

Each guardrail runs in one or more of these modes:

| Mode | What It Checks |
| --- | --- |
| `before_request` | The request, before it reaches the model. |
| `during_request` | The request, while the model works. The response waits for the check. |
| `after_request` | The model's response, before it reaches the agent. |
| `logging_only` | The request and the response, without blocking either. |
| `before_tool_request` | An MCP tool request's arguments, before they reach the server. |
| `during_tool_request` | An MCP tool request, while the server works. |
| `after_tool_request` | An MCP tool's result, before it reaches the agent. |

### Scope

A guardrail with `always_on` runs on every request. Any other guardrail runs on requests that name it in `guardrails`. A request can add guardrails this way. It cannot turn off a guardrail that runs on every request.

### Built-In Guardrails

These types run on the instance itself, with no outside service:

| Type | What It Does |
| --- | --- |
| `content_filter` | Blocks the request or masks the match when it finds a prebuilt pattern, such as `us_ssn` or `email`, a regular expression, or a keyword. |
| `tool_permission` | Allows or denies the tools a model asks to use, by ordered rules on the tool's name, type, and arguments. |
| `model_judge` | Scores a request or a response with a model on the instance against weighted criteria, and blocks it below a threshold. |
| `custom_code` | Runs a short sandboxed function over the request or the response. |

A `custom_code` guardrail defines `apply_guardrail(inputs, request_data, input_type)`. It reads the texts in `inputs["texts"]` and returns `allow()`, `block(reason)`, or `modify(texts=...)`.

```python
def apply_guardrail(inputs, request_data, input_type):
    for text in inputs["texts"]:
        if "forbidden" in text.lower():
            return block("The word forbidden is not allowed")
    return allow()
```

### Provider Guardrails

These types send the request to an outside service, and need an account with it: `lakera` (Lakera Guard), `presidio` (Microsoft Presidio), `bedrock` (Amazon Bedrock Guardrails), and `azure_content_safety` (Azure AI Content Safety). A provider's API key and AWS keys are write-only. No response returns them, and an update sends them again with the whole `settings`.

### Blocking and Masking

- A content filter or tool permission guardrail fails a model request with `400` and its reason as the error message.
- A model judge fails it with `422` and `LLM judge rejected response: score below threshold`.
- A custom code guardrail answers the request with its reason in place of the model's response.
- A block after a stream starts closes the stream before it completes.
- A blocked tool request returns a tool result with `isError: true`.

A masking guardrail replaces each match before the request reaches the model. With the content filter, `123-45-6789` reaches the model as `[US_SSN_REDACTED]`. In a tool mode, it masks the tool's arguments before they reach the server, or the tool's result before it reaches the agent.

## Policies

A policy is a named set of [guardrails](/docs/agent-gateway/authorization/guardrails). A policy can build on a base policy, and add guardrails to it or remove some. Attachments say where each policy applies. `POST /v2/agent_gateways/{id}/policies` creates one.

```json
{
  "name": "strict",
  "base": "baseline",
  "guardrails": { "add": ["no-forbidden"] },
  "model": "GLM-5.3-Flash"
}
```

### Inheritance

A policy that builds on a base policy starts with the base's guardrails, then adds and removes its own.

### Conditions

A policy can apply only to some models, named exactly or by a regular expression.

### Attachments

`POST /v2/agent_gateways/{id}/policy_attachments` applies a policy to every request, or to requests for the models it names. A model name can use `*` as a wildcard. An attachment with a priority applies before others. A default attachment with `"default": true` applies only to requests no other attachment matches. A request can also add policies by name in `policies`. Like a guardrail, a policy only adds checks. It cannot turn off a guardrail that runs on every request.

```json
{
  "policy": "strict",
  "models": ["GLM-5.3*"],
  "priority": 10
}
```

### Pipelines

A policy can run its guardrails as ordered steps. Each step says what happens on pass, fail, or error: `next`, `allow`, `block`, or `respond` with a `message`.

```json
{
  "name": "piped",
  "pipeline": {
    "hook": "before_request",
    "steps": [
      { "guardrail": "mask-pii", "on_pass": "next", "on_fail": "block" },
      { "guardrail": "no-forbidden", "on_fail": "respond", "message": "Not allowed." }
    ]
  }
}
```

A policy that is named by an attachment, or that another policy builds on, cannot be deleted.
