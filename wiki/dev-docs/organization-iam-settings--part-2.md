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

*Part 2 of 2 — see also: [Part 1](organization-iam-settings--part-1.md)*

IAM is enabled per organization and controls authorization for all principals. Until the owner enables it, existing Mission Control Portal and service-account permissions decide every request while roles, grants, scopes, and guardrail statements have no effect. This page covers enabling and disabling IAM, what changes when it is on, organization settings fields, the enterprise template, single sign-on, and SCIM provisioning.

## Identity Provider and Single Sign-On

Single sign-on through an identity provider is optional, and IAM decides requests the same way with or without it. The organization connects its identity provider in Mission Control Portal and chooses there whether sign-in through it is mandatory. The [Okta setup guide](https://support.telnyx.com/en/articles/5335562-okta-setting-up-okta-saml-identity-provider-with-telnyx) and other SAML providers are documented on the support site. IAM decides a request the same way whether the user signed in with a password or through the identity provider.

Organization groups in Mission Control—including groups provisioned from your identity provider during SAML sign-in—sync into IAM every five minutes and can be named directly in Grants as Groups using each group's Mission Control UUID (`GET /v2/organizations/groups`). Until SCIM is available, identity-provider group membership changes reach Mission Control on the user's next SAML sign-in, and IAM within five minutes after that.

## SCIM Provisioning

SCIM (automatic user and group provisioning) is in Preview. Automatic user and group provisioning via SCIM is not available yet.

With SCIM, the identity provider creates and removes Telnyx users and keeps group membership in step immediately, so nobody touches Telnyx when people join, move, or leave.

```json
PATCH /v2/iam/settings
{
  "scim": { "enabled": true }
}
```

The response holds configuration to paste into the identity provider:

```json
{
  "scim": {
    "enabled": true,
    "base_url": "https://api.telnyx.com/v2/iam/scim",
    "token": "scim_tok_..."
  }
}
```

Someone removed in the identity provider loses Telnyx access at once, including open sessions, and a person who leaves a manager organization loses access to every Delegations at the same moment.
