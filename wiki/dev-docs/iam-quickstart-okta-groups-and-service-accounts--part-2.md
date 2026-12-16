---
title: 'IAM Quickstart: Okta Groups and Service Accounts'
summary: Introduces two Telnyx IAM quickstarts — granting roles to an Okta SAML-synced
  group and to a dedicated service account — covering SAML setup, group provisioning,
  role and statement creation, grants, enabling IAM, verification, and revocation.
sources:
- url: https://developers.telnyx.com/docs/iam/quickstart/okta-group
- url: https://developers.telnyx.com/docs/iam/quickstart/service-account
updated_at: 2026-12-15T16:05:02Z
---

# IAM Quickstart: Okta Groups and Service Accounts

*Part 2 of 2 — see also: [Part 1](iam-quickstart-okta-groups-and-service-accounts--part-1.md)*

Introduces two Telnyx IAM quickstarts — granting roles to an Okta SAML-synced group and to a dedicated service account — covering SAML setup, group provisioning, role and statement creation, grants, enabling IAM, verification, and revocation.

## Grant Access to a Service Account

This flow gives a release pipeline its own service account, a role with exactly the actions it needs, and nothing else.

### 1. Create a Service Account

The pipeline gets a [service account](/docs/iam/principals/service-accounts) of its own instead of a person's key:

```json
POST /v2/iam/service_accounts
{ "name": "test-number-ci", "description": "Orders test numbers from the release pipeline" }
```

### 2. Issue Its Token

```json
POST /v2/iam/service_accounts/{id}/tokens
{ "name": "release-pipeline" }
```

Telnyx shows the token value in this response only. The pipeline stores it and sends it as `Authorization: Bearer <token>`.

### 3. Write the Role

The `test-number-provisioner` role holds exactly the three actions the pipeline needs — searching, ordering, and assigning numbers:

```json
POST /v2/iam/roles
{ "name": "test-number-provisioner", "description": "Searches, orders and assigns test numbers" }

POST /v2/iam/roles/{role_id}/statements
{
  "effect": "allow",
  "actions": ["phone_numbers.list", "number_order.create", "number.update"]
}
```

### 4. Grant the Role

A [grant](/docs/iam/access/grants) gives the role `test-number-provisioner` to the service account `test-number-ci`:

```json
POST /v2/iam/grants
{
  "role_id": "8c4a9715-0246-4c6f-9eca-390e13bd8af0",
  "principal_type": "service_account",
  "principal_id": "e6cd1ff6-6e3a-4ff3-88d5-2234142c1df2"
}
```

### 5. Check the Grants

Before turning IAM on, every principal that must keep working needs a grant, because a principal without one is refused everything apart from the [actions every signed-in user holds](/docs/iam/access/actions#actions-every-signed-in-user-holds):

```json
GET /v2/iam/grants
```

### 6. Enable IAM

```json
PATCH /v2/iam/settings
{ "enabled": true }
```

From here on, roles decide every request from the organization's users and service accounts. The owner holds no roles and is never refused for a missing grant, but a [scope](/docs/iam/credentials/scoped-keys) on one of the owner's API keys now narrows that key. See [Enable IAM](/docs/iam/organization/enable-iam).

### 7. Verify

With the service account's token, the pipeline searches for numbers. The request needs `phone_numbers.list`, the role allows it, and the numbers come back. The same token then tries to edit a SIP connection:

```http
GET /v2/available_phone_numbers?filter[country_code]=US   → 200
PATCH /v2/credential_connections/1850335226672022881       → 403, "no grant allows connection.update"
```

The pipeline searches, orders, and assigns test numbers. It cannot change connections, outbound voice profiles, billing, or anything else, and the response says which action it lacked. See [Evaluation Sequence](/docs/iam/troubleshooting/evaluation-sequence).
