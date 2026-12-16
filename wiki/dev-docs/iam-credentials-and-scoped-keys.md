---
title: IAM Credentials and Scoped Keys
summary: A credential proves which principal sends a request and never augments that
  principal's roles. This page covers credential types for users and service accounts,
  what credentials carry, the order of checks at request time, and how to narrow an
  API key with scoped keys — including scope statements, endpoint CRUD, network restrictions,
  and the organization settings that enforce scopes.
sources:
- url: https://developers.telnyx.com/docs/iam/credentials
- url: https://developers.telnyx.com/docs/iam/credentials/scoped-keys
updated_at: 2026-12-15T16:05:08Z
---

# IAM Credentials and Scoped Keys

A credential proves which principal sends a request and never augments that principal's roles. This page covers credential types for users and service accounts, what credentials carry, the order of checks at request time, and how to narrow an API key with scoped keys — including scope statements, endpoint CRUD, network restrictions, and the organization settings that enforce scopes.

## Overview

A credential proves which principal is sending a request, and IAM then decides the request for that principal. The credential never augments what the principal's roles allow, apart from the Actions every signed-in user holds that a session and an OAuth token carry. Every credential belongs to exactly one principal — either a user or a service account — and has a status plus an optional expiry. Revoking a credential, or disabling its principal, refuses every request it sends.

## Credential Types

### A user's credentials

| Credential | What it is |
| --- | --- |
| API key | Proves the user who created it. Long-lived, with an optional expiry. |
| Session | Proves the user signed in to Mission Control Portal. Short-lived. |
| OAuth token | Proves the user who authorized an application, such as the Telnyx CLI or an AI agent acting for that person. Narrowed to the scope the user approved for that application. |

### A service account's credentials

| Credential | What it is |
| --- | --- |
| Service account token | Proves the service account it was issued to. Long-lived. |
| Workload token | Proves a service account that trusts the workload. Signed by the workload's own platform (e.g. GitHub Actions) and short-lived. |

An API key never belongs to a service account, and a service account token never belongs to a user. An AI agent is never a principal; the principal is the person or service account, and the agent simply holds a credential on its behalf.

## What a Credential Carries

Beyond status and an optional (preview) expiry, a user's API key may also carry a scope — one or more statements added at `POST /v2/iam/api_keys/{id}/scopes` that narrow what it may do. A service account's credentials carry no scope and instead do what the service account's roles allow, within the organization's guardrails, so each job gets a service account of its own.

## Order of Checks

Telnyx authenticates the credential before anything else. An invalid, expired, or revoked credential answers `401` regardless of roles. After IAM allows the request, an OAuth token's approved scope still applies, so a token approved for fewer actions than the user holds stays narrower.

## Scoped Keys

A scoped key is an API key that carries statements narrowing what it may do. The key still needs an allow from its user's grants, and the scope narrows that allowance — it never augments it. This is how an owner gives an agent or script a key that does less than the owner. Only API keys take a scope; a service account token does what its roles allow within the guardrails, so a job that needs less gets its own service account with a narrower role.

A scope applies once the organization has enabled IAM. While IAM is off, a scoped key does whatever its user may do. The organization owner (or, once IAM is enabled, a user whose roles allow `organization_api_keys.update`) adds statements to any API key, one statement per request; a key with no scope statements may do everything its user may do.

## Managing Scope Statements

You manage statements for an API key with endpoints under `/v2/iam/api_keys/{id}/scopes`. POST a list of `actions` (for example `phone_numbers.list`, `number_order.create`, and `number.update`) to create a statement; the response records it with an `effect` (e.g. `allow`), the `actions`, and IDs for the key and scope. The other endpoints are:

- `GET /v2/iam/api_keys` lists the organization's API keys and their IDs.
- `GET /v2/iam/api_keys/{id}/scopes` lists a key's statements.
- `PUT /v2/iam/api_keys/{id}/scopes/{scope_id}` replaces one and takes both `effect` and `actions`.
- `DELETE /v2/iam/api_keys/{id}/scopes/{scope_id}` removes one.

A request with a scoped key needs an allow from the user's grants and an allow from the scope; a deny statement in the scope refuses its actions. The scope never augments the grants — even if a scope listed `connection.*`, the key still could not touch connections unless a granted role allowed them. A read-only user who scopes a key to every action gets a read-only key, and the owner's keys need no grant, although their scope still narrows them. A refused request answers `403` with detail `the credential's scope does not allow <action>` or `the credential's scope denies <action>` (see denied requests).

## Network Restrictions

A key can name the networks it accepts requests from. A request from any other address answers `401`. When creating a key, supply `allowed_ips`, for example `["198.51.100.0/24"]` in the `POST /v2/iam/api_keys` request body. A service account token names its networks the same way when issued at `POST /v2/iam/service_accounts/{id}/tokens`.

## Key Rules and Organization Settings

The organization can require API-key scopes and cap credential lifetimes through organization settings (for example, when `v2_api_key_rules.require_scope` is enabled, requests without scopes are refused). API keys are created as before, in Mission Control Portal or at `/v2/api_keys`; a new key has no scope and does whatever its user may do until scope statements are added.
