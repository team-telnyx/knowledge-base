---
title: IoT SIM Traffic Policy Profiles
summary: Traffic Policy Profiles define what network traffic your SIMs are allowed
  or denied, filtering traffic at the network level before it reaches your devices
  by applying whitelist, blacklist, or throttling rules.
sources:
- url: https://developers.telnyx.com/docs/iot-sim/traffic-policy-profiles
updated_at: 2026-12-15T16:12:27Z
---

# IoT SIM Traffic Policy Profiles

Traffic Policy Profiles define what network traffic your SIMs are allowed or denied, filtering traffic at the network level before it reaches your devices by applying whitelist, blacklist, or throttling rules.

## Profile Types

Traffic Policy Profiles support three filter modes:

- **whitelist**: Only listed traffic is allowed; everything else is blocked.
- **blacklist**: Listed traffic is blocked; everything else is allowed.
- **throttling**: Traffic is allowed but bandwidth-limited to a specified kilobits-per-second value.

## Filter Criteria

Each profile can include one or more of the following criteria. At least one is required when creating a profile:

- **services**: PCEF service IDs representing predefined traffic categories. Retrieve the full list using `GET /traffic/policy/profiles/services`.
- **ip_ranges**: IP networks in CIDR notation (e.g., `10.0.0.0/8`, `203.0.113.0/24`).
- **domains**: Domain names such as `example.com` or wildcard domains like `*.internal.corp` for DNS-level filtering.

## Profile Creation and Management

Create a profile using the `POST /traffic/policy/profiles` endpoint. The response includes a profile ID that uniquely identifies the configuration.

## Assigning Profiles

Profiles are assigned at the [SIM Card Group]([SIM Card Groups](sim-card-groups.md)) level rather than per individual SIM. After creating a profile, reference its ID when configuring the group to apply the policy to all SIMs within that group.

## Example: IoT Device Lockdown

A whitelist profile restricting a fleet of sensors to backend servers:

```json
{
  "type": "whitelist",
  "ip_ranges": ["10.100.0.0/16"],
  "domains": ["api.yourcompany.com", "telemetry.yourcompany.com"]
}
```

Devices can only reach the internal network and two API endpoints. All other traffic is dropped.

## Example: Bandwidth Throttling

Limiting data-hungry devices to control costs:

```json
{
  "type": "throttling",
  "limit_bw_kbps": 256
}
```

For complete API reference details, see the [Telnyx Traffic Policy Profiles documentation](https://developers.telnyx.com/docs/iot-sim/traffic-policy-profiles).
