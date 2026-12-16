---
title: Telnyx IAM Access Control
summary: Telnyx IAM is a permission system for controlling access to Telnyx APIs.
  It uses actions (individual API operations), roles (named sets of statements), grants
  (linking roles to principals), guardrails (organization-wide rules), projects (resource
  boundaries), and delegations (managed organization access). Permissions evaluate
  through a combination of role statements, API key scopes, and guardrail statements,
  with denies taking precedence and the organization owner having full access.
sources:
- url: https://developers.telnyx.com/docs/iam/access/actions
- url: https://developers.telnyx.com/docs/iam/access/delegations
- url: https://developers.telnyx.com/docs/iam/access/grants
- url: https://developers.telnyx.com/docs/iam/access/guardrails
- url: https://developers.telnyx.com/docs/iam/access/projects
- url: https://developers.telnyx.com/docs/iam/access/roles
- url: https://developers.telnyx.com/docs/iam/access/statements
updated_at: 2026-12-15T16:03:15Z
---

# Telnyx IAM Access Control

*Part 2 of 3 — see also: [Part 1](telnyx-iam-access-control--part-1.md), [Part 3](telnyx-iam-access-control--part-3.md)*

Telnyx IAM is a permission system for controlling access to Telnyx APIs. It uses actions (individual API operations), roles (named sets of statements), grants (linking roles to principals), guardrails (organization-wide rules), projects (resource boundaries), and delegations (managed organization access). Permissions evaluate through a combination of role statements, API key scopes, and guardrail statements, with denies taking precedence and the organization owner having full access.

## Guardrails

A **guardrail** is a list of statements applied to the whole organization. While the organization has enabled IAM, every request in it must pass the guardrail — the owner's included. It is where an organization writes the rules nobody may break. A request passes when a statement allows the action and no statement denies it.

A guardrail with no statements adds no limit (effectively allow `*`). The guardrail only **narrows** — it never allows an action that the principal's roles and API key scope do not already allow.

_guardrail statements live under `/v2/iam/guardrail/statements`_:

| Route | Action | Purpose |
|---|---|---|
| `GET /v2/iam/guardrail/statements` | `iam_guardrail.read` | List statements, oldest first |
| `POST /v2/iam/guardrail/statements` | `iam_guardrail.update` | Add a statement |
| `PUT /v2/iam/guardrail/statements/{statement_id}` | `iam_guardrail.update` | Replace a statement |
| `DELETE /v2/iam/guardrail/statements/{statement_id}` | `iam_guardrail.update` | Delete a statement |
| `DELETE /v2/iam/guardrail` | `iam_guardrail.update` | Delete all statements (204) |

Guardrail statements support `effect` (`allow`/`deny`), `actions`, `conditions.auth_methods`, `projects`, and `conditions.ip`. A matching deny wins over any allow. Example deny:

```json POST /v2/iam/guardrail/statements
{
  "effect": "deny",
  "actions": ["api_keys.create"]
}
```

### Keeping the Guardrail Editable

Telnyx refuses any change that would leave the guardrail not allowing `iam_guardrail.update`. The first statement must allow it (via `*`, `iam_guardrail.*`, or `iam_guardrail.update`), and a later deny, replace, or delete removing that allowance is refused.

### When the Guardrail Applies

- On requests, only while the organization has enabled IAM. Statements saved before enabling take effect when IAM turns on.
- To every principal, the owner included — though the seven default signed-in user actions are not narrowed except for the owner.
- In a **managed organization**, the managed organization's own guardrail applies to requests sent into it (when that org has enabled IAM), not the sender's home org. The sender's own guardrail still decides `managed_account.impersonate`.
- [Explain](/docs/iam/troubleshooting/explain-and-simulate) applies the guardrail as a real request does; [Simulate](/docs/iam/troubleshooting/explain-and-simulate) always applies it.

A refused request answers `403` with detail like `the organization's guardrail denies <action>`.

### Up to Three Guardrails

(Preview) A request must pass every guardrail that applies:

1. The organization's own.
2. The one its **manager organization** sets, if it is a managed organization. The manager binds everyone there (manager org users included) and only the manager can change it.
3. The requester's **home organization's**, when someone works in another organization through a delegation.

A manager sets a guardrail on one managed organization at `PUT /v2/iam/delegations/{id}/guardrail`, or on all of them at `PUT /v2/iam/delegation_defaults/guardrail`.

### Retiring API Keys

Adding an unconditional deny for all actions with `conditions: { auth_methods: ["v2_api_key"] }` turns off API-key authentication on regular IAM requests. Session/OAuth users and service account tokens are unaffected.

### Condition Updates

Omitting `conditions`, supplying `{}`, or setting `auth_methods` to `null` leaves a statement unconditional. On replacement, omission clears prior conditions. `conditions: null`, an empty `auth_methods` array, or unsupported methods return `422`. Unknown condition fields are ignored.

## Projects (Preview)

A project is a boundary inside an organization that groups resources (e.g. `prod` and `staging`). Grants, scopes, guardrails, and statements can say where a role or rule applies. Projects are optional — an organization that never creates one keeps everything in `default`.

Only **resources** sit in projects; users, service accounts, and roles belong to the organization, and a grant says which projects each reaches. Each resource sits in exactly one project. Access given in `staging` never reaches a resource in `prod`.

### Setup

1. Create the project: `POST /v2/iam/projects` with a name. Requires `iam.projects.create`.
2. Build new resources into it — the product's create request names the project, and the requester needs permission in that project. A resource created without a project lands in `default`.
3. Move existing resources at `POST /v2/iam/projects/{id}/resources` — needs permission in both old and new projects.

### Where Projects Are Used

- In a **grant**: a role applies only to resources in the named projects.
- In a **scope**: an API key is held to the named projects, even when its user reaches further.
- In a **guardrail**: a deny protects a project from everyone, the owner included.
- In **lists** like `GET /v2/phone_numbers`: returns only resources in projects the requester may read.

## Delegations

A **delegation** governs access between a **manager organization** and a **managed organization** (which the manager runs for one of its customers, with its own bill and resources). Users of the manager org work inside the managed org as themselves, and IAM decides whether each may enter and do what there. A delegation names who may enter, with a role each.

### Entering a Managed Organization

A request names the managed organization with the `X-Managed-Account-Id` header:

```http
POST /v2/messaging_profiles
Authorization: Bearer <API key>
X-Managed-Account-Id: f65ceda4-6522-4ad6-aede-98de83385123
Content-Type: application/json

{"name": "Appointment reminders"}
```

Once the manager org has enabled IAM, the requester needs a granted role allowing `managed_account.impersonate` (the action of the `X-Managed-Account-Id` header). The request is then decided on the **route's action** (`messaging_profile.create` here) for the same principal and roles in the manager org. The managed organization's own roles never apply to it.

When the managed organization has also enabled IAM, the request must pass **that organization's guardrail**. The manager org's guardrail applies only to `managed_account.impersonate`. A refusal is `403` like any denied request. The manager org's **owner** enters every managed organization with full access, narrowed by the managed organization's guardrail once it has enabled IAM.

### A Delegation

A delegation is created with each managed organization and names the manager org's principals that may work there, with a role each:

```json GET /v2/iam/delegations/{id}
{
  "managed_org": "f65ceda4-6522-4ad6-aede-98de83385123",
  "grants": [
    { "principal": "org:manager/role:Owner", "role": "Owner" }
  ]
}
```

Delegation grant principals are named as `org:<org>/group:<group>`, `org:<org>/role:<role>`, or `org:<org>` for everyone in the manager org. A new managed organization starts by granting its Owner role to whoever holds Owner in the manager org, and no other manager org user gets in until granted.

### Defaults and Narrowing

`PUT /v2/iam/delegation_defaults` sets the grants every new delegation starts with. `PUT /v2/iam/delegations/{id}/grants` narrows one managed organization — down to read-only for the manager org owner if a customer requests it.
