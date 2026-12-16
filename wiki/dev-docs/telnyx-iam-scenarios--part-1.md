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

*Part 1 of 2 — see also: [Part 2](telnyx-iam-scenarios--part-2.md)*

A reference for the three IAM workflows in Telnyx — setting up a brand-new organization, migrating an existing organization to IAM, and running customer organizations as a manager (reseller) org. All three share the same model: roles grant least-privilege actions, grants assign those roles to users/groups/service accounts, guardrails set org-wide limits that the owner can never be locked out of, and IAM should only be enabled after roles and grants exist.

## Overview: The IAM Trust Model

Telnyx IAM enforces least-privilege access through four building blocks that behave the same across every scenario:

- **Owner** — the user who creates the org. Manages IAM, holds no roles, and is never refused for a missing grant. A [Scoped Keys](Scoped%20Keys) scope on the owner's API key still narrows that key.
- **Roles** — built from [Actions](Actions). A role statement allows or denies actions; a deny overrides an allow from any other role.
- **Grants** — assign a role to a [user](Organization%20Owner), [group](Groups), or [service account](Service%20Accounts). Statements from multiple grants add up for a single principal.
- **Guardrails** — org-wide allow/deny limits every request must pass, owner included. A guardrail never *adds* to what roles allow; it only restricts. Start with an allow of `*`, then add denies (for example `number.*` / `number.delete`) to remove the most destructive actions.

Two rules recur everywhere:

- Enabling IAM before roles and grants exist **locks out every user and service account without a grant**, with no effect on live requests while IAM is off — so write roles and grants first.
- A request not covered by a role answers `403` and names the action it needed; adding that action to a role lets it through within five seconds (see [Denied Requests](Denied%20Requests)).

---

## New Organization Setup

New organizations build the model from scratch, in order:

1. **Sign up** — the signing user becomes the owner. Preview: grant a second user the ready-made Owner role for recovery.
2. **Connect an identity provider** — optional; present, it adds users via SCIM and syncs org groups for naming in grants.
3. **Apply the enterprise template** — denies API keys on regular IAM requests and caps new service account tokens at 90 days.
4. **Hand IAM to admins** — grant a role with `iam_roles.*`, `iam_grants.*`, `iam_settings.*` (ready-made Org Admin) to the platform team.
5. **Set a guardrail and create projects** — allow `*`, then deny destructive actions; optionally create `prod`/`staging` projects.
6. **Give a user the actions for the job** — create a [role](Roles) and [grant](Grants) it to the user.
7. **Write roles for teams** — grant to a [group](Groups) so joining/leaving updates access within five minutes.
8. **Give each pipeline a service account** — one [service account](Service%20Accounts) per job with exactly the actions it needs.
9. **Enable IAM** — `PATCH /v2/iam/settings { "enabled": true }`. After this roles are the only permissions; denied requests name the action needed and are unblocked within five seconds.
10. **Deploy from CI without a stored credential** — use [Trusted Workloads](Trusted%20Workloads) so CI runs as a service account with a signed token.
11. **Accept the CI token only from the build network** — add an `ip` condition to the service account's role.
12. **Let the identity provider add/remove users** — SCIM automates join and leave.
13. **Diagnose refusals** — use [Explain and Simulate](Explain%20and%20Simulate), [Access Logs](Access%20Logs), and the credential inventory.

---

## Existing Organization Migration

An existing org keeps every user, API key, and integration working while roles and grants are written — those have no effect until IAM is enabled. Preview steps (permission groups carry over as roles, production moves to its own project, managed-org delegations narrow, permission groups eventually retire) can be skipped.

- **Day one** — nothing changes; every user, key, service account, managed org, and product credential keeps working.
- **Connect an identity provider** — optional; syncs org groups for use in grants.
- **Hand IAM to admins** — grant a role with IAM's own actions to the platform team.
- **Give every user a role** — a role per job built from the actions behind that job's requests; a user holding two jobs holds two roles whose statements add up. Preview: Telnyx can carry existing permissions over as roles (`Legacy full access` for users with no permissions set), checked against real requests before the switch.
- **Move an integration off a person's API key** — create a service account, grant it a role, issue a token, deploy, then revoke the person's key. `GET /v2/iam/api_keys` lists keys with their user and last use.
- **Enable IAM** — `PATCH /v2/iam/settings { "enabled": true }`. Roles become the only permissions; a covered request passes and an uncovered one answers `403` naming the action needed.
- **Create projects and move production in** — optional; isolates `prod` so grants can name `prod` or `staging`.
- **Narrow managed-organization delegations** — so the support team gets Read-only and only named teams hold admin in each managed org, and changes in a managed org name the manager-org user behind them.
- **Apply the enterprise template** — denies API keys on regular IAM requests; applied last so every integration already runs on a service account.

---

## Customer Organizations (Reseller Model)

A manager org resells Telnyx and creates a managed org for each customer. The manager org owner is a superuser in every managed org, with the same full access as that org's owner, within the scope of its API key. Customer users manage only their own resources and never see the manager org or other managed orgs; manager org users enter a managed org with only the actions their manager-org roles allow.

1. **Create a managed org** — `POST /v2/managed_accounts` (optionally with `password`). A delegation comes with the managed org, granting its Owner role to whoever holds Owner in the manager org.
2. **Work in a managed org** — the manager org owner sends `X-Managed-Account-Id: <org>` on every request; the managed org's owner acts with full access, scoped to that key. A scoped key enters a managed org only if its scope allows `managed_account.impersonate`.
3. **Give customer users limited roles** — write role statements and grants in the managed org, all carrying the `X-Managed-Account-Id` header; `PATCH /v2/iam/settings` enables IAM there. Customer users then get only what their roles allow and cannot change any role or grant.
4. **Let manager org users in** — grant manager org users a role allowing `managed_account.impersonate`. Their access in a managed org is decided by their roles in the manager org, not the managed org's roles, though the managed org's guardrail still applies once IAM is enabled.
5. **Give each manager org team a default** — set the grants every delegation starts with (Owner for owners, Developer for builders, Read-only for support).
6. **Narrow one managed org** — narrow one delegation so every manager org user gets Read-only there while other managed orgs keep the defaults.
7. **Set guardrails customer users cannot loosen** — `POST /v2/iam/guardrail/statements` in the managed org with the header; an allow `*` followed by a deny (for example `number.*`) stops anyone in the org from releasing its phone numbers. A guardrail can also be set on every managed org from the manager org, and a manager-org rule (such as no API keys) holds inside every managed org too.
8. **Offboard a manager org user everywhere at once** — because delegations name roles and groups, not people, removing the user via the identity provider and SCIM ends access to every managed org at the same moment.

---
