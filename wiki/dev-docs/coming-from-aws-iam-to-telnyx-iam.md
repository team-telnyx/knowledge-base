---
title: Coming From AWS IAM to Telnyx IAM
summary: Telnyx IAM shares concepts with AWS IAM but treats roles as sets of permissions
  a principal holds continuously rather than identities to assume. This guide maps
  AWS IAM vocabulary to Telnyx equivalents and explains key behavioral differences
  such as grant-based access, scoped API keys, and delegated identity.
sources:
- url: https://developers.telnyx.com/docs/iam/coming-from-aws
updated_at: 2026-12-15T16:03:20Z
---

# Coming From AWS IAM to Telnyx IAM

Telnyx IAM shares concepts with AWS IAM but treats roles as sets of permissions a principal holds continuously rather than identities to assume. This guide maps AWS IAM vocabulary to Telnyx equivalents and explains key behavioral differences such as grant-based access, scoped API keys, and delegated identity.

## Vocabulary Mapping

Telnyx IAM deliberately reuses AWS IAM concepts with a key difference: a Telnyx role is a set of permissions a principal holds, never an identity anyone assumes. Most AWS terms map one to one.

| AWS IAM | Telnyx IAM |
| --- | --- |
| Account | Organization |
| Root user | [Organization owner](/docs/iam/principals/organization-owner) |
| IAM user | [User](/docs/iam/principals/users) |
| Application with access keys | [Service account](/docs/iam/principals/service-accounts) with a token |
| Identity-based policy | [Role](/docs/iam/access/roles), attached by a [grant](/docs/iam/access/grants) |
| Policy statement | [Statement](/docs/iam/access/statements) in a role |
| Action, such as `ec2:StartInstances` | [Action](/docs/iam/access/actions), such as `number.update` |
| Resource ARN | `type/id`Preview in a statement |
| Condition | `conditions.ip` in a role [statement](/docs/iam/access/statements) (source IP addresses or CIDRs) and `conditions.auth_methods` in a [guardrail](/docs/iam/access/guardrails) (`v2_api_key`). Other condition keysPreview |
| Session policy, permissions boundary | [Scope](/docs/iam/credentials/scoped-keys) on an API key |
| Service control policy | [Guardrail](/docs/iam/access/guardrails) |
| Assume a role, cross-account role | No equivalent. A [delegation](/docs/iam/access/delegations#a-delegation)Preview names principals from the manager organization |
| OIDC identity provider for CI | [Trusted workload](/docs/iam/principals/trusted-workloads) on a service account |
| Policy simulator | [Explain and simulate](/docs/iam/troubleshooting/explain-and-simulate) |

## Role Assumption

Telnyx IAM has no role assumption. An AWS principal assumes a role to work with that role's permissions for a while. A Telnyx principal holds its roles all the time, through [grants](/docs/iam/access/grants), and every request is decided on them. The jobs that assuming a role does in AWS have their own tools.

- A workload outside Telnyx, such as a CI job, sends the token its own platform signs for it and acts as a [service account](/docs/iam/principals/trusted-workloads) that trusts it. There is no call to trade that token for another.
- Preview A person who works in a customer's organization does it as themselves, through a [delegation](/docs/iam/access/delegations#a-delegation) that names them with a role.
- An API key that needs less than its user holds carries a [scope](/docs/iam/credentials/scoped-keys). A job that needs less gets a service account of its own.

## Evaluation

Requests are decided the way AWS decides them. Nothing is allowed by default, apart from the [actions every signed-in user holds](/docs/iam/access/actions#actions-every-signed-in-user-holds), an allow in any granted role is enough, and an explicit deny wins over any allow. An API key's [scope](/docs/iam/credentials/scoped-keys) narrows the result the way session policies and permission boundaries do, and the organization's [guardrail](/docs/iam/access/guardrails) narrows it the way service control policies do. See [Evaluation Sequence](/docs/iam/troubleshooting/evaluation-sequence).
