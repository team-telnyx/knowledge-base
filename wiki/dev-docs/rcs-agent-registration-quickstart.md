---
title: RCS Agent Registration Quickstart
summary: A guide to registering an RCS agent on Telnyx, covering brand creation, agent
  setup, test device management, and the two-stage submission process for carrier
  launch.
sources:
- url: https://developers.telnyx.com/docs/messaging/rcs/agent-registration
updated_at: 2026-12-15T16:17:27Z
---

# RCS Agent Registration Quickstart

A guide to registering an RCS agent on Telnyx, covering brand creation, agent setup, test device management, and the two-stage submission process for carrier launch.

## Overview
The RCS agent registration process consists of two stages to allow testing before final carrier launch. Stage 1 involves creating the brand, registering the agent, and adding test devices. Stage 2 involves submitting the agent's basic configuration and campaign details for carrier review.

Note: Registration is asynchronous. A successful submission indicates Telnyx accepted the work, not that external review is complete. Use retrieve endpoints to monitor status.

## Prerequisites
- Telnyx account with an API key.
- Messaging Profile ID.
- Business registration details (legal name, EIN, address, website, contact).
- Public HTTPS URLs for logo, hero image, privacy policy, and terms.

Set your API key as an environment variable:
```bash
export TELNYX_API_KEY="YOUR_API_KEY"
```

## Stage 1: Create and Test the Agent

### Create a Brand
A brand represents the legal business. Create it using the API:
```bash
curl -X POST "https://api.telnyx.com/v2/rcs/brands" \
  -H "Authorization: Bearer ${TELNYX_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "display_name": "Acme",
    "legal_name": "Acme LLC",
    "legal_entity_type": "LIMITED_LIABILITY_COMPANY",
    "organization_type": "PRIVATE_PROFIT",
    "website_url": "https://www.example.com",
    "profile_id": "YOUR_PROFILE_ID",
    "identifiers": {"ein": {"identifier_type": "EIN", "value": "12-3456789"}},
    "addresses": {"primary": {"line_1": "1 Main Street", "city": "Chicago", "administrative_area": "IL", "postal_code": "60601", "country_code": "US"}},
    "contacts": {"brand": {"contact_type": "BRAND", "first_name": "Jane", "last_name": "Doe", "title": "Manager", "email": "jane@example.com", "phone_number": "+13125550100"}}
  }'
```
Save the returned `brand_id`. You can update the brand while its status is `CREATED`. Once submitted, fields are locked unless the status becomes `REJECTED` or `FAILED`.

### Submit the Brand
Submitting the brand is not required to create an agent, but it is required before adding test devices. It triggers external review without a fee.
```bash
curl -X POST "https://api.telnyx.com/v2/rcs/brands/BRAND_ID/submit" \
  -H "Authorization: Bearer ${TELNYX_API_KEY}"
```
Monitor status via `GET /v2/rcs/brands/BRAND_ID`. Key statuses include `CREATED`, `SUBMITTED`, `REVIEWING`, `VETTING`, `VERIFIED`, `REJECTED`, and `FAILED`. If rejected, update the brand with `PATCH` to clear errors and return to `CREATED` before resubmitting.

### Create the Agent
Create the agent using a unique `Idempotency-Key`. The brand must not be `REJECTED` or `FAILED`.
```bash
curl -X POST "https://api.telnyx.com/v2/rcs/agents" \
  -H "Authorization: Bearer ${TELNYX_API_KEY}" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: acme-agent-v1" \
  -d '{
    "brand_id": "BRAND_ID",
    "display_name": "Acme Order Updates",
    "use_case": "TRANSACTIONAL",
    "configuration": {
      "basics": {
        "description": "Order confirmations",
        "logo_url": "https://www.example.com/rcs/logo.png",
        "hero_url": "https://www.example.com/rcs/hero.png",
        "brand_color": "#123456",
        "privacy_policy_url": "https://www.example.com/privacy",
        "terms_and_conditions_url": "https://www.example.com/terms",
        "email": {"address": "support@example.com", "label": "Support"}
      }
    }
  }'
```
Save the `agent_id`. Agent fields can be updated while status is `CREATED`. If the brand was still `CREATED` during agent creation, the agent will not exist with the provider until basics are submitted, preventing test device addition.

### Add a Test Device
Add an RCS-capable phone number in E.164 format:
```bash
curl -X POST "https://api.telnyx.com/v2/rcs/agents/AGENT_ID/test_devices" \
  -H "Authorization: Bearer ${TELNYX_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"phone_number": "+13125550123"}'
```
If you receive a `409 Conflict`, the agent may not exist with the provider yet. Wait and retry.

Note: While any test device invitation is `PENDING`, the agent cannot be updated or submitted for basics. Wait for invitations to be accepted/declined or remove pending devices.

## Stage 2: Submit for Launch

### Submit Agent Basics
The brand must be in a submitted state (`SUBMITTED`, `REVIEWING`, `VETTING`, or `VERIFIED`) before submitting agent basics. This action charges a one-time vetting fee.
```bash
curl -X POST "https://api.telnyx.com/v2/rcs/agents/AGENT_ID/submit" \
  -H "Authorization: Bearer ${TELNYX_API_KEY}"
```
If funds are insufficient, you will receive a `402` error. Monitor `basics_status` until it is `SUBMITTED` or `APPROVED`.

### Submit Campaign and Testing Info
Submit campaign details, consent settings, and a public video URL demonstrating START, STOP, and HELP behaviors. This action charges the one-time launch fee and starts monthly fees.
```bash
curl -X POST "https://api.telnyx.com/v2/rcs/agents/AGENT_ID/launch" \
  -H "Authorization: Bearer ${TELNYX_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "campaign": {
      "company_overview": "Acme provides retail services.",
      "agent_overview": "Sends order updates.",
      "interactions": [{"interaction_type": "TRANSACTIONAL_UPDATES"}],
      "message_examples": ["Order confirmed"],
      "consent_settings": {
        "opt_in_methods": [{"method_type": "WEBSITE"}],
        "call_to_action": "Select RCS updates",
        "call_to_action_url": "https://www.example.com/checkout",
        "double_opt_in": false
      }
    },
    "testing": {
      "test_url": "https://www.example.com/rcs/test-video",
      "additional_information": "Video demonstrates interactions."
    }
  }'
```

### Monitor Launch Status
Retrieve the agent until its status becomes `LIVE`:
```bash
curl "https://api.telnyx.com/v2/rcs/agents/AGENT_ID" \
  -H "Authorization: Bearer ${TELNYX_API_KEY}"
```
Agent statuses progress from `CREATED` to `LIVE` via `SUBMITTED`, `VERIFYING`, `VERIFIED`, `LAUNCHING`, and `LAUNCHED`. `REJECTED` or `FAILED` indicate terminal issues. Once `LIVE`, you can begin sending RCS messages.
