---
title: Telnyx IAM Troubleshooting and Diagnosis
summary: A comprehensive guide to understanding Telnyx IAM authorization decisions,
  including access logs, error responses, evaluation sequences, and diagnostic tools
  like Explain and Simulate.
sources:
- url: https://developers.telnyx.com/docs/iam/troubleshooting/access-logs
- url: https://developers.telnyx.com/docs/iam/troubleshooting/denied-requests
- url: https://developers.telnyx.com/docs/iam/troubleshooting/evaluation-sequence
- url: https://developers.telnyx.com/docs/iam/troubleshooting/explain-and-simulate
updated_at: 2026-12-15T16:07:55Z
---

# Telnyx IAM Troubleshooting and Diagnosis

A comprehensive guide to understanding Telnyx IAM authorization decisions, including access logs, error responses, evaluation sequences, and diagnostic tools like Explain and Simulate.

## Overview

Telnyx Identity and Access Management (IAM) controls who can perform actions on resources. When a request is denied, it returns a `403` status with code `10010`. Troubleshooting involves understanding the evaluation sequence, checking access logs, and using diagnostic endpoints to simulate or explain decisions.

## Evaluation Sequence

Once IAM is enabled, a single rule decides every request for users and service accounts. Access is denied by default until a granted role allows the action. The decision logic is:

1. **Role Allow**: A statement in a granted role must allow the action.
2. **Role Deny**: No statement in any granted role may deny the action. A deny always wins over an allow.
3. **Scope Narrowing**: If the API key has a scope, it must allow the action. Scope can only narrow permissions, not expand them.
4. **Guardrail Narrowing**: The organization's guardrail must allow the action. This applies to everyone, including the organization owner.

**Key Rules:**
- **Grants Add Up**: Multiple roles can provide access to different actions.
- **IP Conditions**: If a statement has `conditions.ip`, the request must originate from one of the listed IPs/CIDRs.
- **Owner Access**: The organization owner holds no roles and is never refused for a missing grant, but their API keys are still subject to scope and guardrail restrictions.
- **Managed Accounts**: Requests with `X-Managed-Account-Id` are first checked against `managed_account.impersonate` for the sender, then against the managed organization's guardrail and actions.
- **Propagation**: Changes to roles, grants, or scopes propagate within 5 seconds.

## Access Logs

Access logs record requests decided by IAM. Use `GET /v2/iam/access_logs` to view them.

**What is Logged:**
- All requests by service accounts and non-owner users (once IAM is enabled).
- Requests by non-owner users for "basic user actions" (using session/OAuth tokens).
- Denied requests by the organization owner (due to scope or guardrail).

**Fields:**
- `action`: The action IAM decided on.
- `decision`: `allow` or `deny`.
- `decision_reason`: e.g., `action_not_granted`, `action_allowed`, `credential_scope_required`, `guardrail_denied`.
- `denied_role_ids`: Roles that explicitly denied the action.
- `cred_type` / `cred_id`: The credential used (e.g., `apikey`, `sat` for service account token).

**Filters:**
- `filter[decision]`: Filter by `allow` or `deny`.
- `filter[action]`: Filter by specific action.
- `start_time` / `end_time`: Time range (max 14 days).

## Common Denial Reasons (403 Error)

When a request fails with code `10010`, the `detail` field explains why:

1. **No Role Allows**: `no grant allows <action>`.
   - *Fix*: Grant a role that includes an allow statement for the action.
2. **Role Denies**: `a granted role denies <action>`.
   - *Fix*: Remove the deny statement or the role grant. Check `denied_role_ids` in the response.
3. **Scope Refuses**: `the credential's scope does not allow <action>`.
   - *Fix*: Add the action to the API key's scope. If `require_scope` is enabled and no scope is set, the error is `The API key must have an explicit scope before it can be used.`
4. **Guardrail Refuses**: `the organization's guardrail denies <action>`.
   - *Fix*: Modify the organization's guardrail statements. This affects all users, including the owner.

**Other Errors:**
- `401`: Invalid, expired, or revoked credentials.
- `403` (Feature Blocked): Organization account level does not support the product.

## Diagnostic Tools

### Explain

Use `POST /v2/iam/explain` to see why a specific principal was allowed or denied a specific action.

**Input:**
- `principal_type`, `principal_id`
- `action`
- `auth_method` (e.g., `v2_api_key`, `oauth2`)
- `ip` (optional, for IP condition checks)

**Output:**
- `decision`: `allow`, `deny`, or `not_iam_managed`.
- `reason`: e.g., `action_allowed`, `action_denied`, `action_not_granted`, `guardrail_denied`.
- `allowed_role_ids` / `denied_role_ids`: The roles involved in the decision.

**Note**: Explain does not apply API key scopes. It uses the provided `auth_method` to check guardrail conditions.

### Simulate

Use `POST /v2/iam/simulate` to test how a list of requests would be decided if the principal held a specific set of roles, without changing any actual grants.

**Input:**
- `principal_type`, `principal_id`
- `with_role_ids`: List of role IDs to test.
- `requests`: Array of objects with `auth_method` and `action`.

**Output:**
- An array of decisions for each request, matching the order of input.

**Constraints:**
- Max 10 roles and 50 requests per call.
- Does not apply API key scopes or "basic user actions".
- Guardrail rules still apply.

## Troubleshooting Checklist

1. Verify IAM is enabled: `GET /v2/iam/settings`.
2. Check principal's roles: `GET /v2/iam/grants?filter[principal_type]=...&filter[principal_id]=...`.
3. Review role statements: `GET /v2/iam/roles/{role_id}/statements`. Ensure the action is allowed and not denied. Check IP conditions.
4. Confirm route action: `GET /v2/iam/actions?filter[path][contains]=...`.
5. Check API key scope: `GET /v2/iam/api_keys/{id}/scopes`.
6. Review organization guardrail: `GET /v2/iam/guardrail/statements`.
7. Check access logs for recent denials: `GET /v2/iam/access_logs?filter[decision]=deny`.
8. Wait 5 seconds for recent changes to propagate.
