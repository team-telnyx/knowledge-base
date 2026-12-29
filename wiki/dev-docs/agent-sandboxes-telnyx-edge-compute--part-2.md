---
title: Agent Sandboxes (Telnyx Edge Compute)
summary: Agent Sandboxes are full Linux virtual machines on the Telnyx Edge Compute
  platform, booted from OCI images rather than shared-kernel containers. The platform
  provides the kernel, a Telnyx init process, and the disks, while the image supplies
  the userland. They support the common control plane—create, pause/resume, connect,
  terminate, wait, fork, snapshots, and templates—via the API or the telnyx-edge CLI,
  and include per-organization templates and secrets, region-scoped isolation and
  quotas, and HTTP/HTTPS ingress to per-port public URLs.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/limitations
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/linux
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/organization-resources
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/organization-resources/secrets
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/organization-resources/templates
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/out-of-band-access/ports
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/platform-properties/isolation
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/platform-properties/persistence
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/platform-properties/regions
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/platform-properties/scale
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/platform/billing
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/platform/errors
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/platform/limits
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/private-network
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/quick-start
updated_at: 2026-12-15T16:01:01Z
---

# Agent Sandboxes (Telnyx Edge Compute)

*Part 2 of 2 — see also: [Part 1](agent-sandboxes-telnyx-edge-compute--part-1.md)*

Agent Sandboxes are full Linux virtual machines on the Telnyx Edge Compute platform, booted from OCI images rather than shared-kernel containers. The platform provides the kernel, a Telnyx init process, and the disks, while the image supplies the userland. They support the common control plane—create, pause/resume, connect, terminate, wait, fork, snapshots, and templates—via the API or the telnyx-edge CLI, and include per-organization templates and secrets, region-scoped isolation and quotas, and HTTP/HTTPS ingress to per-port public URLs.

## Private Network (Preview)

Attach a Network to reach private IPv4 TCP addresses over a Tunnel relay in the United States. Set `--private-network <uuid>` at create or via `sandbox-cpu network set`. Destinations see the tunnel host's address, so source-IP allowlists cannot distinguish sandboxes; use narrow routes and a customer firewall on the tunnel host. Reaches only `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (excluding `10.200.0.0/15`); no IPv6, no private DNS (use IPs or `/etc/hosts`), no UDP/ICMP. TCP handshakes can succeed to unrouted addresses, so verify an app response rather than a connect. First-byte latency is highest from `ap-southeast-2` (~1544 ms p50). Templates carry no Network; attach one when creating the sandbox. Errors: `unknown_private_network` (`422 90058`) and `private_network_unavailable` (`422 90059`).

## Isolation

Sandboxes are isolated by default: each is a separate VM with its own kernel, hard CPU/memory/disk limits, a separate network with the platform deny set, and organization-level token scoping on every request. A fork/snapshot/restore gets a new machine ID, SSH keys, and entropy. Secret rules keep values on the host and inject them only into outbound HTTPS headers to named hosts; a destination that echoes requests can return them, so scope credentials narrowly and avoid echo services.

## Access Control

Once an organization [enables IAM](https://developers.telnyx.com/docs/iam/organization/enable-iam), control-plane requests are gated on `compute_sandbox.*` actions, so a scoped key or role can limit them. Data-plane requests use a 1-hour `compute_sandbox.token` minted per sandbox that works on every sandbox of the organization with no scope and is absent from access logs. See [Authentication](https://developers.telnyx.com/docs/edge-compute/sandboxes/authentication).

## Lifecycle and Errors

A sandbox is `starting`, `running`, `paused`, `terminated`, or `failed`; pause/resume, snapshots, and forks all happen in the sandbox's region. Every create and lifecycle request accepts an `Idempotency-Key` for safe retries (same key + same request replays the first response; different request is `422 idempotency_key_reused`; in-flight is `409 request_in_progress`). Errors return an HTTP status and a Telnyx code (`900xx` for sandbox/port errors, `100x` for general); `503` carries `Retry-After`. Common causes: `quota_exceeded` (`429`), `no_capacity` (`503`), `name_conflict` (`409`), and validation codes like `registry_not_allowed`, `unknown_template`, `invalid_env`, and `template_env_secret`. Template build failures read `failed` with a `failure` code and `failure_detail` rather than an error response.

## Billing

Sandbox usage follows configured CPU/memory and lifecycle state: `starting` provisions resources, `running` uses them, `paused` preserves state without CPU, and `terminated` is removed. Resource usage is reported via lifecycle events and metrics; [terminate](https://developers.telnyx.com/docs/edge-compute/sandboxes/common-control-plane/user-controlled-lifecycle#terminate) a sandbox when no longer needed. Agent Sandboxes billing belongs to the organization's Telnyx account, with balance, payment methods, and invoices managed alongside other services via the [Balance API](https://api-reference/billing/get-user-balance-details) and charges summary.
