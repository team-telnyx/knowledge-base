---
title: IAM and Permission Groups Migration Guide
summary: Guidance for organizations currently using legacy permission groups in Mission
  Control Portal on transitioning to Telnyx IAM. Covers prerequisites, migration paths
  (self-managed or Telnyx-assisted), enabling IAM, and the eventual retirement of
  permission groups.
sources:
- url: https://developers.telnyx.com/docs/iam/permission-groups
updated_at: 2026-12-15T16:03:47Z
---

# IAM and Permission Groups Migration Guide

Guidance for organizations currently using legacy permission groups in Mission Control Portal on transitioning to Telnyx IAM. Covers prerequisites, migration paths (self-managed or Telnyx-assisted), enabling IAM, and the eventual retirement of permission groups.

## Overview

This page applies only to organizations that currently have permission groups. Such an organization sees its groups and members in the Mission Control Portal under Organizations, as detailed in [Get Started with Organizations](https://support.telnyx.com/en/articles/1189141-get-started-with-organizations). A full list of users with their groups is available via the [`GET /v2/organizations/users/users_groups_report`](/api-reference/organization-users/get-organization-users-groups-report) API endpoint. Organizations without permission groups can skip this page.

Permission groups are the legacy access control system in Mission Control Portal. **Telnyx will not deprecate this legacy system at this time.** IAM is the recommended access control system for all organizations, and mixing IAM and legacy permission groups is strongly discouraged.

## Important Considerations

Enabling IAM before the corresponding roles and grants exist will lock out every user and service account that does not already have a grant assigned to them. Organizations must ensure their roles and grants are properly configured before switching on IAM.

## Migration Paths

An organization that already has permission groups retains them; nothing changes on the day IAM becomes available. However, before enabling IAM, those groups must exist as [roles](/docs/iam/access/roles) and [grants](/docs/iam/access/grants). There are two migration approaches:

1. **Self-managed**: The organization writes its own roles and grants, mapping them from its existing permission groups.
2. **Telnyx-assisted**: The organization waits for Telnyx to migrate its groups into roles and grants automatically.

In both cases, the organization [enables IAM](/docs/iam/organization/enable-iam) once it is ready. Until IAM is enabled, roles and grants have no effect. After the switch is made, changes to permissions are managed exclusively through roles, while the legacy groups continue to apply to users until they are retired.

## Going Forward: Retirement of Permission Groups

Permission groups will be retired with advance notice, once every organization has transitioned to using roles. At that point, roles will become the sole source of permissions within Mission Control Portal. For full details on the retirement process and steps to complete the migration, see [Migrate an Existing Organization](/docs/iam/scenarios/existing-organization#retiring-permission-groups).
