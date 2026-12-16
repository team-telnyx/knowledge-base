---
title: IAM Limits
summary: IAM enforces size and count limits for principals, roles, actions, IP conditions,
  list pagination, access logs, credential lifetimes, and simulation operations. Each
  limit returns a 422 error when exceeded, with role and grant changes propagating
  within 5 seconds.
sources:
- url: https://developers.telnyx.com/docs/iam/reference/limits
updated_at: 2026-12-15T16:05:06Z
---

# IAM Limits

IAM enforces size and count limits for principals, roles, actions, IP conditions, list pagination, access logs, credential lifetimes, and simulation operations. Each limit returns a 422 error when exceeded, with role and grant changes propagating within 5 seconds.

## Principal and Role Limits

- Grants per principal: 10 (per user, service account, or Groups)
- Role name: 1 to 150 characters, unique in the organization without regard to case
- Role description: up to 255 characters

## Policy and Condition Limits

- Actions per statement: at least 1 with no upper limit. Applies to a role, the [guardrail](/docs/iam/access/guardrails), or an API key's [scope](/docs/iam/credentials/scoped-keys).
- IP entries per condition: at least 1 with no upper limit. Each entry is an IPv4 or IPv6 address or CIDR.

## List Pagination and Access Log Limits

- List page size: up to 250, 25 by default. [Access logs](/docs/iam/troubleshooting/access-logs) allow up to 500, 249 by default.
- Access log time range: up to 14 days per request.

## Propagation and Sync Times

- Propagation: changes to roles, grants, scopes, the guardrail, and settings apply within 5 seconds.
- Group sync: Organization Groups and active memberships sync from Mission Control every 5 minutes.

## Credential Lifetime Cap

A positive integer (days) for `v2_api_key_rules.max_lifetime_days` and `service_account_token_rules.max_lifetime_days` in Organization Settings, or `null` for no cap.

## Simulation Limits

- Roles per simulate: 10
- Requests per simulate: 50
- Resources per statement: Capped. For larger sets, use a project or a managed organization.
