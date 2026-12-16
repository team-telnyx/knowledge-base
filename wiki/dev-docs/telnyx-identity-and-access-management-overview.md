---
title: Telnyx Identity and Access Management Overview
summary: Telnyx IAM centralizes identity, authentication, and authorization for the
  Telnyx API by managing principals, credentials, and roles to replace legacy permission
  systems.
sources:
- url: https://developers.telnyx.com/docs/iam
updated_at: 2026-12-15T16:03:42Z
---

# Telnyx Identity and Access Management Overview

Telnyx IAM centralizes identity, authentication, and authorization for the Telnyx API by managing principals, credentials, and roles to replace legacy permission systems.

## Introduction

Telnyx IAM manages identity, authentication, and authorization for the Telnyx API. The users, groups, and service accounts of an organization act as its principals. A credential proves which principal sends a request, while the roles granted to that principal define its authorized actions.

Note: Items marked as Preview are not yet available. Their documentation describes intended behavior and APIs, which may change before general availability.

## Identity Management

IAM does not manage enterprise identity directly. Instead, the enterprise brings its own identity provider to manage people, groups, and sign-in. IAM integrates with these groups as principals, allowing a role to be granted to a group once, with membership determining who holds the role.

### Comparison: Without vs. With IAM

| Aspect | Without IAM | With IAM |
| :--- | :--- | :--- |
| Identity Groups | Mapped to portal permission groups | Principals that take roles; one grant reaches every member |
| Membership Changes | Reached via SAML sign-in | Same, plus immediate updates via SCIM (Preview) |
| User Lifecycle | Created/removed in Telnyx | Managed by IdP via SCIM (Preview); immediate access revocation |
| CI Pipelines | Long-lived stored tokens | Tokens issued by the CI platform; nothing stored |

## Access Management

IAM replaces distributed legacy permission systems (portal groups, user policies, service account lists) with a unified role-based approach. Instead of broad resource categories, IAM uses specific actions (e.g., `number.update`) for precise control.

### Key Improvements

- **Granularity:** Permissions are defined as single actions rather than broad categories.
- **Default Deny:** Users are refused all actions until explicitly allowed by a role, unlike legacy systems that often provided unrestricted access to certain products.
- **Exceptions:** Deny statements override allows, enabling specific exceptions to general permissions.
- **Transparency:** Denied requests include the specific action needed and the roles that caused the denial.
- **Narrowing Keys:** API keys can be scoped to specific actions and networks (Preview), not just allowed networks.
- **Environment Separation:** Production and staging can coexist in one organization using Projects (Preview), eliminating the need for separate organizations.
- **Governance:** Guardrails bind all users, including owners, to org-wide rules.
- **Testing:** Changes can be simulated and explained before being applied.

## Managing IAM

The organization owner manages IAM via the API at `/v2/iam`. Once enabled, any user with roles permitting IAM management actions can also configure it.

- **Phased Rollout:** Roles and grants can be configured while IAM is disabled. Changes take effect only when the owner enables IAM, allowing gradual migration.
- **Backwards Compatibility:** Existing organizations retain current behavior until IAM is explicitly enabled.

## Getting Started

- **Quick Start Walkthroughs:**
  - Okta Group: Grants a role to an Okta group.
  - Service Account: Configures a service account with specific actions for a release pipeline.
- **Core Concepts:**
  - How IAM Works: Explains request decision logic.
  - IAM and Permission Groups: Details migration of existing Mission Control Portal permission groups to roles.
- **Scenarios:**
  - Setting up a new organization.
  - Migrating an existing account.
  - Managing customer organizations (multi-tenant).
