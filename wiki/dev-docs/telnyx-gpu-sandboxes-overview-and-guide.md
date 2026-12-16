---
title: Telnyx GPU Sandboxes Overview and Guide
summary: GPU Sandboxes allows users to rent entire GPU nodes for running containerized
  workloads on Telnyx bare-metal hardware. This guide covers the invite-only access
  model, lifecycle management, command execution, file operations, logging, metrics,
  networking, and billing conventions.
sources:
- url: https://developers.telnyx.com/docs/gpu-sandboxes
- url: https://developers.telnyx.com/docs/gpu-sandboxes/api-conventions
- url: https://developers.telnyx.com/docs/gpu-sandboxes/attach
- url: https://developers.telnyx.com/docs/gpu-sandboxes/errors
- url: https://developers.telnyx.com/docs/gpu-sandboxes/execs
- url: https://developers.telnyx.com/docs/gpu-sandboxes/files
- url: https://developers.telnyx.com/docs/gpu-sandboxes/images
- url: https://developers.telnyx.com/docs/gpu-sandboxes/lifecycle
- url: https://developers.telnyx.com/docs/gpu-sandboxes/limits
- url: https://developers.telnyx.com/docs/gpu-sandboxes/logs
- url: https://developers.telnyx.com/docs/gpu-sandboxes/metrics
- url: https://developers.telnyx.com/docs/gpu-sandboxes/networking
- url: https://developers.telnyx.com/docs/gpu-sandboxes/quickstart
- url: https://developers.telnyx.com/docs/gpu-sandboxes/resources
updated_at: 2026-12-15T16:05:11Z
---

# Telnyx GPU Sandboxes Overview and Guide

GPU Sandboxes allows users to rent entire GPU nodes for running containerized workloads on Telnyx bare-metal hardware. This guide covers the invite-only access model, lifecycle management, command execution, file operations, logging, metrics, networking, and billing conventions.

## Overview and Access
GPU Sandboxes is an invite-only preview feature for fully verified Telnyx accounts. It rents a whole GPU node, providing exclusive access to all GPUs, CPU, memory, and disk on that node. Billing is per-second while the sandbox is `running`. Check access via `GET /v2/ai/sandbox-access`; unauthorized accounts receive `403 sandboxes_not_whitelisted` or `403 sandboxes_require_verification`.

## API Conventions
All endpoints are under `https://api.telnyx.com/v2/ai` and require Bearer token authentication. Sandboxes (`sb-…`) and execs (`exec-…`) are organization-scoped. 
- **Idempotency:** Side-effecting endpoints accept an `Idempotency-Key` header to prevent duplicate resources on retry.
- **Long Polls:** `GET …/wait` endpoints hold for up to 10 seconds.
- **Streaming:** WebSockets and SSE streams may be cut after ~600 seconds; clients must implement reconnection logic.

## Lifecycle and States
Sandboxes progress through states: `queued` → `preparing` → `scheduled` → `starting` → `running` → `terminated`.
- **Timeouts:** `timeout` (default 300s, null for infinite) bounds lifetime; `idle_timeout` stops sandboxes with no activity; `queue_timeout` (default 600s) covers waiting for capacity.
- **Termination Reasons:** Include `exit`, `timeout`, `terminated_by_user`, `image_pull_failed`, `oom_killed`, `disk_limit_exceeded`, and `node_lost`.
- **Readiness:** Set via `readiness_probe` (TCP port or exec command).

## Execs and Interactive I/O
Execs are processes started in a running sandbox via `POST /v2/ai/sandboxes/{id}/execs`. They outlive client connections.
- **WebSocket Attach:** Use `wss://.../execs/{id}/attach?offset=0` for bidirectional I/O. Supports resuming from byte offsets.
- **Signals:** `POST /v2/ai/sandboxes/{id}/execs/{id}/kill` sends signals (default `SIGKILL`).
- **Output:** Exec output is not part of main logs; use the attach endpoint or retain last 64 MiB for replay.

## File Operations
File APIs allow reading, writing, listing, and deleting files within a running sandbox.
- **Limits:** 64 MiB per request, ~12s time budget.
- **Paths:** Absolute paths only. `/.telnyx` is reserved.
- **Persistence:** Files are non-persistent. For large data, use Telnyx Cloud Storage or S3-compatible stores.

## Logs and Metrics
- **Logs:** Main process stdout/stderr are stored in a Telnyx Cloud Storage bucket. Read via `GET /v2/ai/sandboxes/{id}/logs`. Supports paging and SSE live-following (`follow=true`).
- **Metrics:** `GET /v2/ai/sandboxes/{id}/metrics` returns CPU, memory, disk, network, and per-GPU utilization/memory. Samples every 15s, series resolution 60s. Retained for 30 days.

## Networking
Sandboxes have no inbound connections. Outbound access is controlled by `network_mode`:
- **public** (default): Full public internet access.
- **allowlist:** Only listed CIDRs.
- **blocked:** No network access.
Internal Telnyx addresses are always blocked.

## GPU Types and Billing
- **Types:** `GET /v2/ai/sandbox-gpu-types` lists available GPUs. Each sandbox rents a whole node (e.g., `B300:8`).
- **Resources:** CPU, memory, and disk are calculated as per-GPU defaults multiplied by the GPU count.
- **Root Disk:** Separate limit (`root_disk_gib`) for the root filesystem. Exceeding it terminates the sandbox.
- **Limits:** Organizations have per-GPU-type quotas. `429 quota_exceeded` is returned if limits are breached.
- **Billing:** Per node-second while `running`. Queue and preparation time is free.

## Key Constraints and Errors
- **Images:** Must be `linux/amd64`, publicly pullable, and glibc-based for full GPU driver support. Do not install NVIDIA drivers in the image.
- **Common Errors:** `409 sandbox_not_running` (operation requires running state), `422 invalid_env` (bad env vars), `403 permission_denied` (file ops).

For detailed endpoint specifications, refer to the [Telnyx GPU Sandboxes API Reference](https://developers.telnyx.com/docs/gpu-sandboxes).
