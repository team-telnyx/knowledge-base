---
title: SIM Card Groups
summary: SIM card groups apply ongoing policy to SIMs that inherit the group's settings.
  Every account has a default group, and assigning SIMs to groups lets you manage
  data limits and network access centrally instead of updating individual SIMs.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/sim-card-groups
updated_at: 2026-12-15T16:12:02Z
---

# SIM Card Groups

SIM card groups apply ongoing policy to SIMs that inherit the group's settings. Every account has a default group, and assigning SIMs to groups lets you manage data limits and network access centrally instead of updating individual SIMs.

## Overview

Every SIM belongs to a group and inherits its settings. Set policy on the group rather than updating individual SIMs. Groups represent ongoing policy that a SIM inherits for as long as it remains a member, whereas bulk operations are one-time actions applied to an explicit list of SIMs.

## Default Group

Every account has a default group. SIMs that are not explicitly assigned to a group land in the default group automatically. Deleting a group moves its SIMs back to the default group. Note that moving SIMs between groups after they are active can briefly interrupt connectivity.

## Group Settings

Group settings are configurable via [`PATCH /sim_card_groups/{id}`](https://api-reference.sim-card-groups/update-a-sim-card-group):

| Setting | Description |
|---------|-------------|
| `name` | Display name for the group. |
| `data_limit` | Data cap defined by an `amount` and `unit`. SIMs exceeding this limit enter a `data_limit_exceeded` state until the limit is raised or the billing cycle resets. |

## Group Actions

The following actions are applied to a SIM card group. Each is asynchronous and returns an action ID that can be tracked via [`GET /sim_card_groups/{id}/actions`](https://api-reference/sim-card-group-actions/list-sim-card-group-actions):

- [Assign Private Wireless Gateway](https://api-reference.sim-card-groups/request-private-wireless-gateway-assignment-for-sim-card-group)
- [Remove Private Wireless Gateway](https://api-reference.sim-card-groups/request-private-wireless-gateway-removal-from-sim-card-group)
- [Assign Wireless Blocklist](https://api-reference.sim-card-groups/request-wireless-blocklist-assignment-for-sim-card-group)
- [Remove Wireless Blocklist](https://api-reference.sim-card-groups/request-wireless-blocklist-removal-from-sim-card-group)
