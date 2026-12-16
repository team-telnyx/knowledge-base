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

*Part 3 of 3 — see also: [Part 1](telnyx-iam-access-control--part-1.md), [Part 2](telnyx-iam-access-control--part-2.md)*

Telnyx IAM is a permission system for controlling access to Telnyx APIs. It uses actions (individual API operations), roles (named sets of statements), grants (linking roles to principals), guardrails (organization-wide rules), projects (resource boundaries), and delegations (managed organization access). Permissions evaluate through a combination of role statements, API key scopes, and guardrail statements, with denies taking precedence and the organization owner having full access.

## Managing IAM

Managing IAM is itself expressed as actions. The **organization owner** may always send `/v2/iam` requests. Once the organization has enabled IAM, a user whose roles allow the action may also do so — the catalog and service account routes included. While IAM is off, only the owner may. Applying the [enterprise template](/docs/iam/organization/enterprise-template) remains owner-only, and a service account token is refused on every `/v2/iam` route.

`GET /v2/iam/actions?filter[path][contains]=/v2/iam` lists these actions:

- `iam_roles.*` and `iam_grants.*` — write a role and grant it to anyone (including self). Grant only to access administrators.
- `iam_settings.update` — turn IAM off. Grant carefully.
- `organization_api_keys.*`, `service_accounts.*`, `service_account_tokens.*` — manage API keys and service accounts on older routes too. Grant to a service account only when it's that account's job.

## Actions Every Signed-In User Holds

A user sending a request with a **session or OAuth token** holds seven actions without a grant, so a user with no role can still sign in to Mission Control Portal. No role can deny them. An API key and a service account token hold none of them.

| Action | What It Covers |
|---|---|
| `account_levels.read` | The organization's account level |
| `in_app_notification.read` | The user's own notifications in Mission Control Portal |
| `organization.read` | The organization, its users, and permission categories |
| `self.read` | The user's own information |
| `self.update` | The user's own information (email, password) |
| `whoami.read` | `GET /v2/whoami` |
| `workspace.read` | The user's workspace memberships |

## Routes Without an Action

Every authenticated route declares one action, apart from a few exempt routes — portal, OAuth consent, and agent sign-in routes — that need no permission. IAM does not decide them, so no role is needed to reach them.

## Evaluation Sequence

A request is allowed when it has an allow from the role's statements and no deny, plus an allow from the API key scope (if one is set), plus an allow from every applicable organization guardrail with no deny in any. A matching deny wins over any allow. For full details on how statements resolve in conflict, see [Evaluation Sequence](/docs/iam/troubleshooting/evaluation-sequence).
