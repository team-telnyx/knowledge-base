---
title: Telnyx IAM Scenarios
summary: 'A reference for the three IAM workflows in Telnyx — setting up a brand-new
  organization, migrating an existing organization to IAM, and running customer organizations
  as a manager (reseller) org. All three share the same model: roles grant least-privilege
  actions, grants assign those roles to users/groups/service accounts, guardrails
  set org-wide limits that the owner can never be locked out of, and IAM should only
  be enabled after roles and grants exist.'
sources:
- url: https://developers.telnyx.com/docs/iam/scenarios/customer-organizations
- url: https://developers.telnyx.com/docs/iam/scenarios/existing-organization
- url: https://developers.telnyx.com/docs/iam/scenarios/new-organization
updated_at: 2026-12-15T16:06:18Z
---

# Telnyx IAM Scenarios

*Part 2 of 2 — see also: [Part 1](telnyx-iam-scenarios--part-1.md)*

A reference for the three IAM workflows in Telnyx — setting up a brand-new organization, migrating an existing organization to IAM, and running customer organizations as a manager (reseller) org. All three share the same model: roles grant least-privilege actions, grants assign those roles to users/groups/service accounts, guardrails set org-wide limits that the owner can never be locked out of, and IAM should only be enabled after roles and grants exist.

## Common Patterns and Concepts

- **API requests** — `GET /v2/iam/actions?filter[path][contains]=...` finds the action behind a route; `GET /v2/iam/api_keys` lists keys with their user and last use; `GET /v2/organizations/users` and `GET /v2/organizations/groups` return the ids used in grants.
- **Refused requests** — name the action needed and the roles that denied it; add the action to a role within five seconds.
- **Roles add up** — a principal with multiple grants has all statements combined; a deny in any applicable statement overrides an allow.
- **Owner is never locked out** — the owner holds no roles and is never refused for a missing grant, so the owner can always repair access, then re-enable guardrails.

Full reference detail for any of these workflows lives in the source scenarios: [new org](https://developers.telnyx.com/docs/iam/scenarios/new-organization), [existing org migration](https://developers.telnyx.com/docs/iam/scenarios/existing-organization), and [customer organizations](https://developers.telnyx.com/docs/iam/scenarios/customer-organizations).
