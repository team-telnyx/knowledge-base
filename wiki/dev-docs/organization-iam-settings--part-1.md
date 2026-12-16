---
title: Organization IAM Settings
summary: IAM is enabled per organization and controls authorization for all principals.
  Until the owner enables it, existing Mission Control Portal and service-account
  permissions decide every request while roles, grants, scopes, and guardrail statements
  have no effect. This page covers enabling and disabling IAM, what changes when it
  is on, organization settings fields, the enterprise template, single sign-on, and
  SCIM provisioning.
sources:
- url: https://developers.telnyx.com/docs/iam/organization/enable-iam
- url: https://developers.telnyx.com/docs/iam/organization/enterprise-template
- url: https://developers.telnyx.com/docs/iam/organization/identity-provider
- url: https://developers.telnyx.com/docs/iam/organization/settings
updated_at: 2026-12-15T16:04:19Z
---

# Organization IAM Settings

*Part 1 of 2 — see also: [Part 2](organization-iam-settings--part-2.md)*

IAM is enabled per organization and controls authorization for all principals. Until the owner enables it, existing Mission Control Portal and service-account permissions decide every request while roles, grants, scopes, and guardrail statements have no effect. This page covers enabling and disabling IAM, what changes when it is on, organization settings fields, the enterprise template, single sign-on, and SCIM provisioning.

## The IAM Switch

`GET /v2/iam/settings` returns the organization's IAM settings. An organization starts with `enabled: false`. Only the Organization Owner can read or change the setting while IAM is off. Once IAM is enabled, a user whose roles allow `iam_settings.read` reads the setting, and one whose roles allow `iam_settings.update` changes it—including turning IAM off. Applying the Enterprise Template remains owner-only, and service account tokens are refused. A change applies to new requests within five seconds.

```json
PATCH /v2/iam/settings
{
  "enabled": true
}
```

While IAM is disabled, setting `enabled: true` makes roles decide requests, turns on the Scoped Keys of the organization's API keys, and activates the organization's Guardrails. Until then, grants, scopes, and guardrail statements exist but change nothing. Setting `enabled: false` returns every principal to its existing permissions within five seconds, and API-key scopes and the guardrail stop applying. Roles, grants, scopes, and guardrail statements remain as they are, so IAM can be re-enabled without rewriting anything.

## What Changes When IAM Is Enabled

| Principal | IAM Off | IAM On |
| --- | --- | --- |
| The owner | Everything | Everything the guardrail allows, within the scope of the API key it uses |
| User or service account with a role | Existing permissions | Its Roles, within the guardrail and the scope of the API key it uses |
| User or service account without a role | Existing permissions | Nothing, apart from the Actions every signed-in user holds |

The organization owner holds no roles and is never refused for a missing grant. Once IAM is on, the guardrail narrows every request of the owner, and a scope on one of the owner's API keys still narrows that key. A guardrail without statements adds no limit.

Every signed-in user always holds seven actions that no role can remove: `account_levels.read`, `in_app_notification.read`, `organization.read`, `self.read`, `self.update`, `whoami.read`, and `workspace.read`. They let a user with no role still sign in to Mission Control Portal. The guardrail does not narrow them for any user other than the owner. An API key and a service account token hold none of them.

For users, the Permission Groups set in Mission Control Portal still apply as well, until they retire. A user then needs both a role that allows the action and, where the product checks a category, a group that allows it. Service accounts are decided by their roles alone.

Working in a Delegations follows the same table, by the setting and the roles of the manager organization, never those of the managed one. The guardrail that applies to the route's action is the managed organization's, once that organization has enabled IAM. The manager organization's own guardrail applies only to `managed_account.impersonate`.

## Before Enabling IAM

The order that leaves no gap is short:

1. Write the Roles.
2. Grant one to each user and service account, and check the list with `GET /v2/iam/grants`.
3. Enable IAM.

Enabling IAM before the roles and grants exist locks out every user and service account without a grant. Every principal that must keep working needs a Grants before the switch is turned.

## Organization Settings

`GET /v2/iam/settings` reads the organization's settings; `PATCH /v2/iam/settings` updates them. Settings belong to the organization receiving the key or token. Rules apply when IAM is enabled and IAM enforcement is active; saving rules does not enable IAM.

| Field | Default | Behavior |
| --- | --- | --- |
| `enabled` | `false` | Enables IAM authorization. |
| `v2_api_key_rules.require_scope` | `false` | Rejects requests authenticated with an API key that has no explicit scope statements. |
| `v2_api_key_rules.max_lifetime_days` | `null` | Maximum API-key lifetime, checked on creation and user updates. |
| `service_account_token_rules.max_lifetime_days` | `null` | Maximum service account token lifetime, checked on creation. |

```json
PATCH /v2/iam/settings
{
  "v2_api_key_rules": {"require_scope": true, "max_lifetime_days": 90},
  "service_account_token_rules": {"max_lifetime_days": 90}
}
```

Omitted fields keep their current values, including fields within each rules object. Lifetime caps accept positive integers; set a cap to `null` to clear it. The rules objects themselves cannot be `null`, and `require_scope` must be a boolean.

With a lifetime cap, creation must supply `expires_at` within the configured number of days from creation. Updating an API key checks its expiry against its original creation time, even when updating other user-editable fields. Changing settings does not rewrite existing expiry dates or revoke existing credentials. SAT name and tag updates do not enforce the creation cap.

`require_scope` is checked when a key is used, not when it is created. Any explicit scope statement satisfies the presence requirement, including a deny statement; normal action evaluation still applies the scope's allow and deny rules. The presence requirement also applies to IAM-exempt requests. Explain and simulate do not check it because they do not evaluate an actual API key ID.

## Enterprise Template

The enterprise template denies API-key authentication on regular IAM requests, prevents API-key creation, and caps newly created service account tokens at 90 days. Only the Organization Owner can apply it.

```json
POST /v2/iam/settings/actions/apply_template
{"template": "enterprise"}
```

The template runs these steps in order:

| Step | Change |
| --- | --- |
| `seed_guardrail` | Adds an unconditional allow for `*` only if the guardrail is empty. |
| `deny_api_key_authentication` | Adds a deny for `*` with `conditions.auth_methods: ["v2_api_key"]`. |
| `deny_api_key_creation` | Adds an unconditional deny for `api_keys.create`. |
| `set_sat_lifetime` | Sets `service_account_token_rules.max_lifetime_days` to exactly `90`, replacing any previous cap. |

Existing custom guardrail statements remain. Reapplying the template reuses its existing statements. It preserves IAM enablement, `v2_api_key_rules.require_scope`, API-key lifetime rules, and unrelated settings.

A successful request returns `200`, with `data.record_type: "iam_template_application"`, `template`, `success`, and an ordered `steps` array. Each step includes its name and status; successful steps include an `id`, which is `null` when no statement ID applies. A failed step returns `422` with `success: false` and errors. Earlier successful steps remain applied; later steps are marked `skipped`. Correct the error and retry. An unsupported template returns `422`; a caller other than the owner receives `403`.

Applying the template does not enable IAM. Guardrails and lifetime rules take effect when IAM and its enforcement are enabled. Guardrail conditions apply to regular action evaluation; IAM-exempt requests remain exempt from guardrails. The SAT cap requires an explicit expiry within 90 days when creating a token; it does not modify existing tokens.

Because the template denies API-key authentication, move integrations from API keys to Service Accounts before applying it to an organization already enforcing IAM. Use an owner credential other than an API key for subsequent IAM administration. The template does not change single sign-on configuration; see Identity Provider.
