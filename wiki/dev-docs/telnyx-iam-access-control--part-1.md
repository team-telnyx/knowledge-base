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

*Part 1 of 3 — see also: [Part 2](telnyx-iam-access-control--part-2.md), [Part 3](telnyx-iam-access-control--part-3.md)*

Telnyx IAM is a permission system for controlling access to Telnyx APIs. It uses actions (individual API operations), roles (named sets of statements), grants (linking roles to principals), guardrails (organization-wide rules), projects (resource boundaries), and delegations (managed organization access). Permissions evaluate through a combination of role statements, API key scopes, and guardrail statements, with denies taking precedence and the organization owner having full access.

## Core Concepts

Telnyx IAM decides whether a request is allowed by checking it against **actions** — individual API operations named `<resource>.<verb>` (e.g. `number_order.create`, `phone_numbers.list`). Every API route declares one action (except a few exempt routes needing no permission). Roles are written in actions, and every request is decided on the action its route declares.

An action can cover several operations (e.g. `api_keys.read` covers both listing and fetching a single key). Wildcard action IDs like `number_order.*` cover every action sharing that prefix, and `*` covers everything. Unknown actions or malformed wildcards (e.g. `number_order*`) are rejected.

The **action catalog** is at `GET /v2/iam/actions`, which lists every action with its methods and routes. You can search it with `filter[search]`, `filter[product_id]`, `filter[path]`, and `filter[path][contains]`, plus pagination via `page[size]` and `page[number]`. Fetch a single action at `GET /v2/iam/actions/{id}`. To find which actions back a route, search by its path.

## Statements

A **statement** is the building block of IAM rules. It has an effect (`allow` or `deny`, defaulting to `allow`) and a list of actions. Statements can also carry:

- `conditions.ip` — an array of IPv4/IPv6 addresses or CIDR ranges; the statement counts only for requests from listed sources.
- `projects` (Preview) — restricts where the statement applies.
- `resources` (Preview) — `type/id` patterns like `network/*` or specific resources like `phone_number/+13125550100`.
- `conditions.auth_methods` (Preview, guardrail statements only) — currently supports `["v2_api_key"]`.

A statement matches as a whole, not field by field. Saving a statement validates that every action exists in the catalog or is a matching wildcard; unknown actions return a `422` error. Duplicates are dropped, and each statement holds at least one action.

An action can appear in multiple statements within a role — this is how a broad `allow` (e.g. `number.*`) sits alongside a narrowing `deny` (e.g. `number.delete`).

## Roles

A **role** is a named set of statements, unique within the organization without regard to case, with an optional description. An organization writes its own roles and gives them to users, groups, and service accounts via grants.

_roles live under `/v2/iam/roles`_ and their statements under `/v2/iam/roles/{role_id}/statements`:

| Route | Action | Purpose |
|---|---|---|
| `POST /v2/iam/roles` | — | Create a role |
| `GET /v2/iam/roles` | — | List roles, newest first |
| `GET /v2/iam/roles/{id}` | — | Returns one role |
| `PATCH /v2/iam/roles/{id}` | — | Change name or description |
| `GET /v2/iam/roles/{role_id}/statements` | — | List statements, oldest first |
| `POST /v2/iam/roles/{role_id}/statements` | — | Add a statement |
| `PUT /v2/iam/roles/{role_id}/statements/{statement_id}` | — | Replace a statement |
| `DELETE /v2/iam/roles/{role_id}/statements/{statement_id}` | — | Remove a statement |
| `DELETE /v2/iam/roles/{id}` | — | Delete a role (fails if granted) |

`DELETE` on a role fails while any grant still names it. A new role allows nothing until it has a statement. A change to a role or its statements applies to new requests from every principal holding it within **five seconds**.

### Deny Statements

A statement with `"effect": "deny"` refuses its actions to everyone who holds the role, regardless of other allows. No role can deny the seven actions every signed-in user holds by default. Deny is how a broad role keeps specific things off-limits.

### Ready-Made Roles (Preview)

Telnyx provides managed roles kept up to date as products evolve. An organization grants them like its own roles.

| Role | What It Holds |
|---|---|
| Owner | Every action in every project. |
| Org Admin | Runs IAM for the organization — roles, grants, settings included. |
| Project Admin | Runs access inside one project. |
| Developer | Builds with every product, without changing IAM or billing. |
| Read-only | Reads everything, changes nothing. |
| Billing Viewer | Balance and invoices. |
| Messaging Sender | Sends messages. |

## Grants

A **grant** gives one role to one principal. It is the only way a role reaches a user, service account, or group — nothing attaches directly to a principal. A principal can hold up to ten roles (one grant each), and their statements add up. A user holds both direct grants and every grant from [groups](/docs/iam/principals/groups) they belong to.

A grant names a role of the organization and a principal of the same organization:

```json POST /v2/iam/grants
{
  "role_id": "8c4a9715-0246-4c6f-9eca-390e13bd8af0",
  "principal_type": "service_account",
  "principal_id": "e6cd1ff6-6e3a-4ff3-88d5-2234142c1df2"
}
```

| Field | Value |
|---|---|
| `role_id` | A role of the organization. |
| `principal_type` | `user`, `service_account`, or `group`. |
| `principal_id` | The user's, service account's, or group's UUID in lower case. |
| `projects` (Preview) | The projects the role applies in. Left out, every project. |

Telnyx refuses grants with `422`, naming the faulty field:

- A principal that does not exist in the organization (including a group not yet synced within the five-minute sync window).
- The organization owner, who holds no roles.
- A role the principal already holds.
- An eleventh grant for the same principal.

### Listing and Revocation

`GET /v2/iam/grants` lists grants newest first, filterable by `filter[role_id]` (who holds a role — check this before deleting) or `filter[principal_id]`. `DELETE /v2/iam/grants/{id}` revokes a grant, returning it. The principal loses the role's statements for new requests within five seconds. Once IAM is enabled, a principal whose last grant is revoked is refused every action until it holds a role again — though users with a session or OAuth token retain the default signed-in user actions.
