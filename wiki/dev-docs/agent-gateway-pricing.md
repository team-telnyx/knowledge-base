---
title: Agent Gateway Pricing
summary: 'Agent Gateway bills instances monthly on three meters: a fixed instance
  fee, per-1,000-requests charges, and per-token costs at model-specific Inference
  rates with no markup.'
sources:
- url: https://developers.telnyx.com/docs/agent-gateway/pricing
updated_at: 2026-12-15T16:32:33Z
---

# Agent Gateway Pricing

Agent Gateway bills instances monthly on three meters: a fixed instance fee, per-1,000-requests charges, and per-token costs at model-specific Inference rates with no markup.

## Overview

An Agent Gateway instance is billed on three meters:

| Meter | Unit | Rate |
| --- | --- | --- |
| Instance | Per instance, per month | $50 |
| Requests | Per 1,000 requests | A fixed rate |
| Tokens | Per token | The [Telnyx Inference](/docs/inference/models/pricing) price of the model, with no markup |

## Requests

Every request the instance records counts toward the request meter, whether it goes to a model, a tool, or an agent. The instance's [spend logs](/docs/agent-gateway/observability/spend-logs) list each one.

## Tokens

Model tokens cost the same through an instance as through [Telnyx Inference](/docs/inference/models/pricing) directly. A model request counts once on the request meter, and its tokens bill at the model's price.

For the fixed request rate and per-token model rates, see Inference Models Pricing.
