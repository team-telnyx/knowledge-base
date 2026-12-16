---
title: Telnyx Agent Sandboxes
summary: Agent Sandboxes is an isolated platform for running untrusted code at scale,
  featuring a distinct control plane for management and a data plane for in-sandbox
  operations, with support for snapshots, forks, and strict network isolation.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/architecture
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/authentication
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/common-control-plane/creation
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/common-control-plane/network-limits
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/common-control-plane/operations
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/common-control-plane/platform-managed-lifecycle
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/common-control-plane/snapshots
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/common-control-plane/user-controlled-lifecycle
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/composition
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/data-plane-operations/execs
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/data-plane-operations/files
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/data-plane-operations/lifecycle-events
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/data-plane-operations/main-command
- url: https://developers.telnyx.com/docs/edge-compute/sandboxes/data-plane-operations/metrics
updated_at: 2026-12-15T16:01:52Z
---

# Telnyx Agent Sandboxes

Agent Sandboxes is an isolated platform for running untrusted code at scale, featuring a distinct control plane for management and a data plane for in-sandbox operations, with support for snapshots, forks, and strict network isolation.

## Architecture and Authentication
Agent Sandboxes operates on two planes. The **control plane** (`api.telnyx.com`) manages lifecycle, creation, and configuration across all regions using a Telnyx API key. The **data plane** (`api.<region>.sandbox.telnyxcompute.com`) handles in-sandbox operations like execs and file I/O within a specific region using a short-lived sandbox token. Tokens are issued via the control plane and valid for one hour; data-plane requests are refused if the token is expired or missing.

## Sandbox Composition
Sandboxes are composed from independent parts at creation:
- **Source:** An OCI image, a template, or a snapshot.
- **Resources:** CPU (1 or 2 vCPU), Memory (256–4096 MiB), and Disk (1–20 GiB). Presets include `small`, `medium`, and `large`.
- **Environment:** Variables, working directory, and secret delivery.
- **Network:** Egress policy (`public`, `allowlist`, or `blocked`) and domain/CIDR allowlists.
- **Lifecycle:** Timeout and idle timeout settings that trigger pause or termination.

## Lifecycle Management
Sandboxes transition through four states: `starting`, `running`, `paused`, and `terminated`.
- **User-Controlled:** Users can pause, resume, terminate, or fork sandboxes. `connect` is used at the start of an agent turn to resume or extend lifetime.
- **Platform-Managed:** Sandboxes automatically pause or terminate based on `timeout` (running time) and `idle_timeout` (inactivity). Paused sandboxes expire after 7 days.
- **Forking:** A running sandbox can be forked into up to 20 siblings sharing a common `swarm` ID, each starting with the source's live state.
- **Snapshots:** Named copies of a running sandbox's memory and disks. New sandboxes can be created from snapshots, which must exist while the source sandbox is active.

## Data Plane Operations
The data plane provides direct access to the sandbox environment:
- **Execs:** Run commands as isolated processes. Supports PTY for interactive terminals. Output is streamed via WebSocket. A sandbox supports up to 32 concurrent execs.
- **Files:** Read, write, list, rename, and delete files directly without execs. Supports atomic writes and streaming for large files (up to 512 MiB).
- **Main Command:** If a sandbox is created with a `command`, it runs as the main process. Its logs, stdin, and exit code are accessible via specific data-plane routes.
- **Metrics and Events:** Metrics report CPU, memory, network, and disk usage at 60-second intervals. Lifecycle events track state changes and are retained for 7 days.

## Network Isolation
Outbound traffic is controlled by egress modes:
- **Public:** Default mode; allows all destinations except a platform deny set (RFC1918, link-local, etc.).
- **Allowlist:** Restricts traffic to specific CIDRs and domains. Domain entries match TLS/Host headers on TCP 443/80.
- **Blocked:** No internet egress.

Internet traffic exits via the host's public address. Private Network attachments (Preview) allow specific TCP traffic to private destinations.

## Platform Properties
- **Isolation:** Sandboxes are isolated from the host and other sandboxes.
- **Persistence:** Memory and disk state are preserved during pauses and snapshots.
- **Scale:** Organizations can run many sandboxes concurrently, subject to quota limits.
- **Regions:** Sandboxes run in specific regions; the control plane aggregates views across regions.

For exhaustive API details, limits, and error codes, refer to the [Telnyx Developer Documentation](https://developers.telnyx.com/docs/edge-compute/sandboxes).
