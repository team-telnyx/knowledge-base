---
title: IAM Principals
summary: IAM principals are the users, groups, service accounts, trusted workloads,
  and the organization owner that grants can target in Telnyx IAM. This page explains
  how each principal is identified and managed, how grants assign roles to them, how
  they authenticate, and how group sync, guardrails, and owner-only behaviors work.
sources:
- url: https://developers.telnyx.com/docs/iam/principals/groups
- url: https://developers.telnyx.com/docs/iam/principals/organization-owner
- url: https://developers.telnyx.com/docs/iam/principals/service-accounts
- url: https://developers.telnyx.com/docs/iam/principals/trusted-workloads
- url: https://developers.telnyx.com/docs/iam/principals/users
updated_at: 2026-12-15T16:05:28Z
---

# IAM Principals

IAM principals are the users, groups, service accounts, trusted workloads, and the organization owner that grants can target in Telnyx IAM. This page explains how each principal is identified and managed, how grants assign roles to them, how they authenticate, and how group sync, guardrails, and owner-only behaviors work.

## Principal Types

In Telnyx IAM, a grant targets a principal. The principal types are people (users), the groups those people belong to, and workloads (service accounts), all overseen by the organization owner — the user who created the organization, a special principal needing no grant. Users authenticate with a session, an API key, or an OAuth token; service accounts authenticate with their own bearer tokens; and a trusted workload authenticates as a service account using a token its own platform signs, so no Telnyx credential is ever stored for it. See Roles for how role statements decide each request.

## Identity and Lifecycle

Groups are managed in Mission Control Portal or the Organization Groups API, not under `/v2/iam`. IAM copies the organization's groups and their active members from Mission Control every five minutes, preserving each group's UUID; pending invitations that have no user yet, and service accounts, are not copied. Membership changes made in Mission Control — or updated from an identity provider at the next SAML sign-in — reach IAM within five minutes, and with the SCIM provisioning preview from Identity Provider they apply in real time, open sessions included. Deleting a group in Mission Control drops its synced memberships and its IAM group grants on the next sync.

Users are identified by the `id` the Organization Users API returns, which is the `principal_id` of a grant. The organization owner is excluded from that list and cannot hold a grant.

Service accounts belong to one organization and are created with a name and description via `POST /v2/iam/service_accounts`. `GET /v2/iam/service_accounts` lists them, `PATCH .../{id}` renames one, and `POST .../{id}/actions/disable` revokes every token it holds until `.../actions/enable`.

## Grants and Role Assignment

A grant pairs one role with one principal, naming it with `principal_type` and `principal_id`. A group grant uses the group's Mission Control UUID:

```json
{ "role_id": "6d1a2c40-93d5-4b5e-9b8e-5e0f7b2a1c33",
  "principal_type": "group",
  "principal_id": "2c8c1f2e-7b3a-4d91-9e6a-1f4b8c3d2e10" }
```

A group can hold up to ten roles, as can a user or service account, and a user holds the union of their direct grants and the grants of every group they belong to. Simulation ("explain", see Explain and Simulate) for a user includes those group grants, and deny statements still win across all direct and group grants. A grant cannot name the organization owner — the API returns error `10027`.

Until IAM is enabled via Enable IAM, the organization owner is the only principal who can manage IAM; everyone else's IAM endpoints answer `403`. Once enabled, a user whose roles allow IAM Actions can do the same work, but a service account token is always refused for IAM management. After enablement, only a service account's Grants decide its requests — its pre-IAM `action_ids`/`role_ids` no longer apply, and a grantless service account is refused every action.

## Credentials, Scope, and Authentication

Whatever credential a user presents — a Mission Control Portal session, an API key they created, or an OAuth token an application holds (such as the Telnyx CLI) — IAM decides the request for that user. A scope on a user's API key (see Scoped Keys) narrows the key below the user's roles, and an approved OAuth scope narrows it again after IAM allows it; neither credential augments the roles except carrying the actions every signed-in user holds (a session and OAuth token carry them, an API key does not).

Service account tokens are returned only at creation; they carry no scope, so a tighter job gets its own service account with a narrower role. When a SAT lifetime cap is in effect, token creation requires `expires_at` within the cap.

## Trusted Workloads

A trusted workload is an external job — a GitHub Actions run, for instance — that acts as a service account without a stored Telnyx credential. A federated credential names one platform (currently `github`) and its `params` (`owner` and `repository` required and case-insensitive; `ref` optional, matching any ref when omitted).

```json
{ "type": "github",
  "params": { "owner": "acme", "repository": "voice-ivr", "ref": "refs/heads/main" } }
```

The credential is created at `/v2/iam/service_accounts/{id}/federated_credentials`; it is not edited — delete and re-add one — and requires an API key or Mission Control session (OAuth tokens are rejected), with the service account active. Only workflow runs matching the credential's repository and ref are accepted.

There is no exchange: the workload asks its platform for a token whose audience is `https://api.telnyx.com/v2/iam/service_accounts/{id}` (a GitHub job needs `id-token: write`), and sends it as `Authorization: Bearer <token>`. Telnyx accepts it where it accepts a service account token when the platform signed it and it has not expired, the audience names an active service account, and one of that account's federated credentials matches the token's repository and ref claims. Any other token answers `401` without naming the failing check, and the service account's Grants then decide the request — deleting the credential or disabling the account refuses the next request.

## Owner-Only and Special Behaviors

The owner writes roles and grants them, scopes the organization's API keys, enables and disables IAM, and reads every role, grant, and access log. Before IAM is enabled the owner holds every action in the organization; after enablement each request must pass the organization's guardrail (and an API-key request also that key's scope), and the owner is never refused for a missing grant. To share the load, the owner can grant the ready-made owner role to a second person, and when single sign-on is made mandatory the creating user stays exempt and keeps a password plus multi-factor authentication as a fallback if the identity provider is down. The Permission Groups from Mission Control Portal keep applying to a user on top of their roles until they retire.

Source documents: [Groups](https://developers.telnyx.com/docs/iam/principals/groups), [Organization Owner](https://developers.telnyx.com/docs/iam/principals/organization-owner), [Service Accounts](https://developers.telnyx.com/docs/iam/principals/service-accounts), [Trusted Workloads](https://developers.telnyx.com/docs/iam/principals/trusted-workloads), [Users](https://developers.telnyx.com/docs/iam/principals/users).
