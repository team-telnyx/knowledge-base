---
title: Telnyx Decision Models Overview
summary: 'Telnyx Decision Models allow you to evaluate shared context against named
  questions using structured types: choice, noul (yes/no), and score (rubric). You
  can select between high-volume Flash models and long-context Pro models to route
  incidents, classify data, or rate urgency within a single API request.'
sources:
- url: https://developers.telnyx.com/docs/inference/decision-models
updated_at: 2026-12-15T16:10:27Z
---

# Telnyx Decision Models Overview

Telnyx Decision Models allow you to evaluate shared context against named questions using structured types: choice, noul (yes/no), and score (rubric). You can select between high-volume Flash models and long-context Pro models to route incidents, classify data, or rate urgency within a single API request.

## Overview

The Decision Models endpoint (`POST https://api.telnyx.com/v2/ai/typesafe/v1/systemone`) evaluates a shared context (state) against a set of defined questions and returns a single JSON response containing structured answers. It is compatible with a subset of the [TypeSafe System One API](https://docs.typesafe.ai/concepts/system-one) format.

You can combine three types of questions in a single request:
- `choice`: Selects one option from 2 to 64 provided keys.
- `noul`: Evaluates a boolean (yes/no) condition, returning a score from 0 to 1.
- `score`: Rates an ordered rubric, returning a fractional expected index (e.g., 0 to 3 for a 4-point scale).

## Model Selection

Specify the `model` field to choose between two public aliases. If omitted, it defaults to `telnyx/decision-flash`.

| Model | Use Case |
| :--- | :--- |
| `telnyx/decision-flash` | Lowest cost and latency for high-volume decisions. Fits the 32k-token context limit. |
| `telnyx/decision-pro` | Handles inputs exceeding 32k tokens, suitable for long-context routing or policy checks. |

## Usage Example

Set the `TELNYX_API_KEY` environment variable and send a JSON payload containing `state` and `questions`. The response returns `model`, `answers`, and `usage` at the top level.

```bash
curl --fail-with-body --max-time 100 \
  'https://api.telnyx.com/v2/ai/typesafe/v1/systemone' \
  -H "Authorization: Bearer ${TELNYX_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data '{
    "model": "telnyx/decision-flash",
    "state": "Our production calls are failing.",
    "questions": {
      "team": {
        "type": "choice",
        "instructions": "Choose the team.",
        "criteria": { "billing": "Payments", "technical_support": "Faults" }
      },
      "production_incident": {
        "type": "noul",
        "instructions": "Is this an active incident?"
      }
    }
  }'
```

The `answers` object mirrors the keys in `questions`. For a `choice`, read `answers.<key>.choice` and `answers.<key>.probabilities`. For `score`, the `score` field is an expected value calculated as `sum(index * probability)`.

## Python SDK Integration

You can use the official [TypeSafe Python SDK](https://github.com/typesafe-ai/typesafe-sdk-python) by overriding the base URL and model.

```python
from typesafe_sdk import Choice, Noul, TypeSafeClient
import os

with TypeSafeClient(
    api_key=os.environ["TELNYX_API_KEY"],
    base_url="https://api.telnyx.com/v2/ai/typesafe",
) as client:
    result = client.system_one(
        model="telnyx/decision-flash",
        state="Context text",
        questions={
            "team": Choice(
                instructions="Route the ticket",
                criteria={"billing": "Payments", "support": "Faults"}
            )
        }
    )
    print(result.choices["team"]) # Returns the winning option key
```

Ensure you replace the default SDK model value with `telnyx/decision-flash` or `telnyx/decision-pro`.

## Limits and Errors

- **Limits**: Maximum 64 questions per request. Each `choice` or `score` question accepts 2 to 64 options.
- **Compatibility**: The endpoint does not support `input`, `labels`, `tier`, `stream`, `temperature`, or `max_tokens` fields.
- **Errors**: Returns standard HTTP codes. Check `401` for authentication failures, `413` for body limits, and `422` for schema or context length issues. For `429` or `5xx` errors, retry with exponential backoff.
