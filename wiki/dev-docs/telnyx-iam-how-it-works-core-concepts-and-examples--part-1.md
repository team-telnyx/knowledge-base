---
title: 'Telnyx IAM How It Works: Core Concepts and Examples'
summary: Telnyx Identity and Access Management (IAM) evaluates every API request by
  checking who is acting, what action they want, which resource and project are involved,
  and the request context such as source IP or auth method. Checks run in a fixed
  order at the edge and the first refusal answers the request, so a denied request
  never reaches the product.
sources:
- url: https://developers.telnyx.com/docs/iam/how-it-works
- url: https://developers.telnyx.com/docs/iam/how-it-works/okta-group
- url: https://developers.telnyx.com/docs/iam/how-it-works/service-account
updated_at: 2026-12-15T16:03:36Z
---

# Telnyx IAM How It Works: Core Concepts and Examples

*Part 1 of 2 — see also: [Part 2](telnyx-iam-how-it-works-core-concepts-and-examples--part-2.md)*

Telnyx Identity and Access Management (IAM) evaluates every API request by checking who is acting, what action they want, which resource and project are involved, and the request context such as source IP or auth method. Checks run in a fixed order at the edge and the first refusal answers the request, so a denied request never reaches the product.

## Core Concepts

Every request to the Telnyx API is decided on the same questions, whatever product it reaches.

- **Who is acting.** A principal, proven by a credential.
- **What it wants to do.** An action, one per API operation.
- **Which resource, and its project.** Anything the organization owns, named `type/id`, optionally grouped inside a project.
- **In what context.** Source IP on role statements (`conditions.ip`), and API-key authentication method on guardrail statements (`conditions.auth_methods`).
- **Other context.** Such as role-level authentication method or principal type.

| Object | What It Is |
| --- | --- |
| [Principal](https://developers.telnyx.com/docs/iam/principals/users) | Who acts. A user, a [group](https://developers.telnyx.com/docs/iam/principals/groups), or a service account of one organization. |
| [Credential](https://developers.telnyx.com/docs/iam/credentials) | How a principal proves who it is. A user holds an API key, a session, or an OAuth token. A service account holds a service account token or a [workload token](https://developers.telnyx.com/docs/iam/principals/trusted-workloads). |
| [Action](https://developers.telnyx.com/docs/iam/access/actions) | What can be done. One per API operation, named for the resource and the verb, such as `number.update`. |
| [Role](https://developers.telnyx.com/docs/iam/access/roles) | A named set of [statements](https://developers.telnyx.com/docs/iam/access/statements), each allowing or denying a list of actions, optionally only from listed IP addresses or CIDRs. |
| [Grant](https://developers.telnyx.com/docs/iam/access/grants) | A role given to a principal. The only way a role reaches a principal. |
| Entitlement | What Telnyx lets the organization use at all, through its [account level and capabilities](https://developers.telnyx.com/docs/account-setup/levels-and-capabilities). Checked before any role. |
| Resource | Anything the organization owns, named `type/id`, such as `phone_number/+13125550100`. |
| [Project](https://developers.telnyx.com/docs/iam/access/projects) | An optional boundary inside the organization that groups resources, such as `prod`. |
| [Guardrail](https://developers.telnyx.com/docs/iam/access/guardrails) | Statements on the whole organization that every request must pass while IAM is enabled, the owner's included. |

## The Request Flow

The owner configures IAM before any request. At request time, Telnyx runs its checks in a fixed order at the edge of the Telnyx API, and the first refusal answers the request, so a refused request never reaches the product.

| Check | Refusal |
| --- | --- |
| Credential: the token is valid and resolves to its principal. | `401` |
| Entitlement: the organization's account level includes the product. | `403` |
| IAM: a granted role (direct or via a [group](https://developers.telnyx.com/docs/iam/principals/groups)) allows the route's action and none denies it, and when the request uses an API key, its [scope](https://developers.telnyx.com/docs/iam/credentials/scoped-keys) allows it too (an explicit scope is required if `v2_api_key_rules.require_scope` is enabled). A statement with an IP condition counts only when the request comes from one of its addresses. The organization's [guardrail](https://developers.telnyx.com/docs/iam/access/guardrails) must also allow the action (matching `conditions.auth_methods` when set), for the owner too. The owner needs no role. IAM does not decide in an organization that has not enabled IAM. | `403` |

Two examples follow a request through these checks. The **[Okta Group](#okta-group-example)** follows a user whose access comes from a group synced from Okta, and the **[Service Account Example](#service-account-example)** follows a release pipeline.

For users, the [permission groups](https://developers.telnyx.com/docs/iam/permission-groups) set in Mission Control Portal still apply as well, inside the product and on the categories it checks, until they retire. Service accounts are decided by their roles alone.

## Okta Group Example

The role `okta-admins` is granted to the group `telnyx-demo-admins`, which is synced from Okta. A user in that group holds no grant of their own and gets the role through the group. Listing API keys is allowed while the user belongs to the group, and refused at IAM once the user is removed from it in Okta and signs in again. The [Okta Group Quick Start](https://developers.telnyx.com/docs/iam/quickstart/okta-group) sets this up step by step.

Before a request, the organization connects Okta SAML with security group provisioning enabled and configures IAM:

1. The user signs in through Okta SAML carrying `groups: ["telnyx-demo-admins"]`; Mission Control provisions the group and IAM syncs it within five minutes.
2. `POST /v2/iam/roles` creates the role `okta-admins`.
3. `POST /v2/iam/roles/{role_id}/statements` adds an allow statement for `api_keys.*` and a deny statement for `api_keys.delete`.
4. `POST /v2/iam/grants` grants the role `okta-admins` to the group `telnyx-demo-admins`, with `principal_type: "group"` and the group's Mission Control UUID.
5. `PATCH /v2/iam/settings` with `{"enabled": true}` enables IAM. Changes apply within five seconds.

**Request 1** — `GET /v2/api_keys` from a user in the group `telnyx-demo-admins`, needs `api_keys.read`. The credential and entitlement checks pass, IAM resolves the user's group membership and finds the group grant allowing `api_keys.read` with no deny, and the product answers `200`.

**Request 2** — after removing the user from the group in Okta and having them sign in again via SSO, Mission Control prunes the group membership and IAM syncs the removal within five minutes. The same `GET /v2/api_keys` request passes credential and entitlement checks, IAM finds no direct or group grant allowing `api_keys.read`, and answers `403` with the detail `no grant allows api_keys.read`.

## Service Account Example

The service account `test-number-ci` holds the role `test-number-provisioner`. Assigning a number is allowed because that role allows the action `number.update`. Editing a SIP connection is refused at IAM because no role of the service account allows the action `connection.update`. The [Service Account Quick Start](https://developers.telnyx.com/docs/iam/quickstart/service-account) sets this up step by step.

Before a request, the organization owner configures IAM:

1. `POST /v2/iam/roles` creates the role `test-number-provisioner`.
2. `POST /v2/iam/roles/{role_id}/statements` adds a statement allowing `phone_numbers.list`, `number_order.create`, and `number.update`.
3. `POST /v2/iam/grants` grants the role to the service account `test-number-ci`.
4. `PATCH /v2/iam/settings` with `{"enabled": true}` enables IAM. Changes apply within five seconds.

At request time, Telnyx runs its [checks](#the-request-flow) in order, and the first refusal answers the request.

**Request 1** — `PATCH /v2/phone_numbers/{id}` from the service account, needs `number.update`. Every check passes, and the product answers `200`.

**Request 2** — `PATCH /v2/credential_connections/{id}` from the same service account, needs `connection.update`. The credential and entitlement checks pass. IAM finds no granted role that allows the action and answers `403` with the detail `no grant allows connection.update`.
