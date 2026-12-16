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

*Part 1 of 2 — see also: [Part 2](iam-quickstart-okta-groups-and-service-accounts--part-2.md)*

Introduces two Telnyx IAM quickstarts — granting roles to an Okta SAML-synced group and to a dedicated service account — covering SAML setup, group provisioning, role and statement creation, grants, enabling IAM, verification, and revocation.

## Prerequisites and the IAM Lockout Risk

Both walkthroughs assume an API key belonging to the [organization owner](/docs/iam/principals/organization-owner). **Enabling IAM before roles and grants exist locks out every user and service account without a grant.** Create and confirm grants before calling `PATCH /v2/iam/settings` with `{"enabled": true}`.

## Grant Access to an Okta SAML Group

This flow grants an IAM role to a group synced from Okta, so members inherit access and lose it on removal in Okta.

### 1. Connect Okta SAML and Enable Group Provisioning

1. In Okta, configure the Telnyx SAML 2.0 application (see the [Okta setup guide](https://support.telnyx.com/en/articles/5335562-okta-saml-identity-setup)) and add a **Group attribute statement** named `groups` (lowercase) matching the groups to sync (for example, `Starts with telnyx-demo`).

   ![The Okta SAML application's group attribute statement named groups, with a filter on the group name prefix](/assets/images/iam-okta-saml-group-attribute.png)

2. Add your target user to an Okta group such as `telnyx-demo-admins` and assign them to the Telnyx SAML app. Keep them in a baseline unprivileged group matching the same filter (for example, `telnyx-demo-members` with no IAM grants) so Okta still sends a non-empty `groups` attribute if you later remove them from `telnyx-demo-admins`.

   ![The Okta group's People tab listing one active member](/assets/images/iam-okta-group-members.png)

3. In Mission Control Portal → **Account Settings → Single Sign-On**, enter Okta's IdP settings and check both **Enable Single Sign-On** and **Provision security groups**.

   ![The Enable Single Sign-On and Provision security groups checkboxes in Mission Control Portal, both checked](/assets/images/iam-sso-provision-security-groups.png)

### 2. Sign In via Okta and Find the Synced Group UUID

Have a member of `telnyx-demo-admins` sign in through your organization's SSO link (`https://api.telnyx.com/sso/<short_name>`). Mission Control creates the group on sign-in, and IAM copies groups and active members every five minutes. The group then appears under **Member Permissions**.

   ![The synced group in Mission Control Portal with one member on its Members tab](/assets/images/iam-mission-control-synced-group.png)

List your organization's groups to retrieve the UUID of `telnyx-demo-admins`:

```json
GET /v2/organizations/groups
```

```json
{
  "data": [
    {
      "id": "2c8c1f2e-7b3a-4d91-9e6a-1f4b8c3d2e10",
      "name": "telnyx-demo-admins",
      "created_by_authentication_provider": true
    }
  ]
}
```

### 3. Write the Role

Create the role `okta-admins`, which allows managing API keys while explicitly denying deletion — demonstrating wildcard allow overridden by an explicit deny:

```json
POST /v2/iam/roles
{ "name": "okta-admins", "description": "Manage API keys without deleting them" }
```

Add an allow statement (`api_keys.*`) and a deny statement (`api_keys.delete`). Explicit deny statements always override allow statements:

```json
POST /v2/iam/roles/{role_id}/statements
{ "effect": "allow", "actions": ["api_keys.*"] }

POST /v2/iam/roles/{role_id}/statements
{ "effect": "deny", "actions": ["api_keys.delete"] }
```

### 4. Grant the Role to the Okta Group

Grant `okta-admins` to the synced [group](/docs/iam/principals/groups) using its Mission Control UUID. Wait up to five minutes after the group first appears for IAM to sync it.

```json
POST /v2/iam/grants
{
  "role_id": "6d1a2c40-93d5-4b5e-9b8e-5e0f7b2a1c33",
  "principal_type": "group",
  "principal_id": "2c8c1f2e-7b3a-4d91-9e6a-1f4b8c3d2e10"
}
```

### 5. Check the Grants and Enable IAM

Confirm the group grant, then enable IAM:

```json
GET /v2/iam/grants?filter[principal_type]=group
PATCH /v2/iam/settings
{ "enabled": true }
```

Mission Control lists each person with the count of roles granted to them directly. Both users show 0 here since the only grant names the group, and the organization owner shows full access.

   ![The Users page in Mission Control Portal listing two users with 0 roles and the organization owner with full access](/assets/images/iam-portal-users-no-direct-roles.png)

### 6. Verify Allowed and Denied Requests

With an API key created by that user (who holds zero direct grants) or their Portal session:

```http
GET /v2/api_keys                  → 200  (role allows api_keys.*)
GET /v2/balance                   → 403  (no grant allows balance.read)
DELETE /v2/api_keys/{id}          → refused  (explicit deny overrides allow)
```

Any signed-in user outside the group `telnyx-demo-admins` is refused `GET /v2/api_keys` as well.

### 7. Revoke Access from Okta

Remove the user from the group `telnyx-demo-admins` in Okta, so the group no longer lists them, and have them sign in again via SSO.

   ![The Okta group's People tab showing no members after the removal](/assets/images/iam-okta-group-member-removed.png)

Mission Control removes the user from the group at sign-in, and within five minutes IAM removes their inherited grant. Repeating `GET /v2/api_keys` now answers `403` with `no grant allows api_keys.read`.

Until [SCIM provisioning](/docs/iam/organization/identity-provider#scim) is available, Okta group membership changes reach Mission Control on the user's next SSO sign-in and sync to IAM within five minutes.
