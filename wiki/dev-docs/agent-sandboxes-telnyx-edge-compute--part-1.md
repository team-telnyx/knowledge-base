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

*Part 1 of 2 — see also: [Part 2](agent-sandboxes-telnyx-edge-compute--part-2.md)*

Agent Sandboxes are full Linux virtual machines on the Telnyx Edge Compute platform, booted from OCI images rather than shared-kernel containers. The platform provides the kernel, a Telnyx init process, and the disks, while the image supplies the userland. They support the common control plane—create, pause/resume, connect, terminate, wait, fork, snapshots, and templates—via the API or the telnyx-edge CLI, and include per-organization templates and secrets, region-scoped isolation and quotas, and HTTP/HTTPS ingress to per-port public URLs.

## Overview

Agent Sandboxes are Linux virtual machines on Telnyx Edge Compute, booted from OCI images — never containers sharing a host kernel. The platform provides the kernel, a Telnyx init process, and the disks; the image provides the userland. They support the common control plane (create, pause/resume, connect, terminate, wait, fork, snapshots, templates) via the API or the `telnyx-edge` CLI. See the [Quick Start](https://developers.telnyx.com/docs/edge-compute/sandboxes/quick-start).

## Linux Virtual Machines

Each sandbox runs its own Linux kernel in its own VM; hardware virtualization separates it from the host and other sandboxes, so root inside a sandbox is root in that VM only. Components: an 8 GiB ext4 root disk built from the image, a `/workspace` ext4 disk (5 GiB default, 1–20 GiB), a single IPv4 interface (no IPv6), x86-64 architecture, and port `49983` reserved for the platform. A disk that fills returns `ENOSPC` but the sandbox keeps running; address disks by mount point (`/dev/vdb` or `/dev/vdc` behind `/workspace`).

The image's `ENTRYPOINT` and `CMD` are never run, but its `USER`, `ENV`, and `WORKDIR` are defaults. The root disk keeps file capabilities, extended attributes except `overlay.*`, device nodes, FIFOs, and special mode bits; `system.*` and `security.*` (except `security.capability`) are not kept. Each sandbox gets a new machine ID, SSH host keys, and reseeded RNG at first boot or when created from a template/snapshot/fork. Environment variables arrive in layers: platform defaults (​`PATH`, `HOME=/root`, `LANG=C.UTF-8`, certificate variables) → image `ENV` → create `env` → `secrets_env` → exec `env`, with later layers replacing earlier names of the same var. Reserved names (`TELNYX_SANDBOX_*`, `/.telnyx`, port `49983`) are fixed; a `TELNYX_SANDBOX_*` env is refused with `422 invalid_env`.

Image requirements: must offer `linux/amd64`; layers may be gzip, zstd, or plain tar (foreign layers refused; zstd windows over 32 MiB fail); the unpacked image must fit the 8 GiB root disk; the reference must name its registry host (a bare `python:3.12-slim` is refused with `422 registry_not_allowed`).

## Regions

A sandbox runs in one region for its whole life. The five regions are `us-east-1` (default), `eu-west-1`, `eu-west-2`, `ap-southeast-2`, and `me-central-1`, with data-plane base `https://api.<region>.sandbox.telnyxcompute.com`. Each region holds its own sandboxes, snapshots, templates, names, and quotas — nothing moves between regions, though a list across regions is one merged page. IDs carry region context: sandbox `sb-<region>-<id>`, template `tpl-<region>-<uuid>`, snapshot `snap-<uuid>`. Requests by ID route automatically; creates run where `region` names (default `us-east-1`). Templates and snapshots are looked up in the create's region only.

## Composition and Limits

A sandbox has 1 or 2 vCPU, 256 to 4096 MiB of memory, an 8 GiB root disk, and a 1–20 GiB workspace disk. Per region, an organization runs up to 20 sandboxes `starting` or `running` and holds up to 20 templates; exceeding returns `429 quota_exceeded`. A fork's source holds its slot, so the largest fork is 19 siblings. The control plane accepts 20 requests/second per API key (`429`); the data plane has no rate limit. Each sandbox holds up to 3 snapshots, kept with it. Environment variables are capped at 256 entries, 32 KiB each, 256 KiB total; request bodies are 1 MiB (file writes up to 512 MiB); batch creates do 1–10, forks 1–20; `Idempotency-Key` is 1–255 chars, kept 24 hours; tokens last 1 hour. See the [Limits](https://developers.telnyx.com/docs/edge-compute/sandboxes/platform/limits) and [Limitations](https://developers.telnyx.com/docs/edge-compute/sandboxes/limitations) pages for full tables, including image-build limits (128 layers, 33 GiB compressed/decompressed, 255 path components, etc.).

## Organization Resources

Templates and secrets belong to the organization and outlive the sandboxes that use them. A template is a named image the platform boots once, runs a start command, runs a ready check, and checkpoints when ready; a sandbox created from it resumes that checkpoint with the server already listening. Template names are 1–64 chars, unique per region, not starting with `tpl-`; `env` cannot hold secret markers (`422 template_env_secret`). Templates support build/start logs, rebuild (re-pulls and re-checkpoints), and are managed at `/v2/compute/sandbox/template`.

Secrets let sandbox code use credentials the platform never places inside it. The host injects a secret's value into outbound HTTPS requests to named hosts via `network.rules`, which map a host to headers templated with `{{secrets.NAME}}` markers. Every marker must resolve or the header is omitted; rules apply to TLS on port 443 only and support exact hosts plus `*.domain` wildcards (at most 32 hosts, 16 headers each, 2,048-byte template). The sandbox trusts the platform's CA from first instruction, appended to the system bundle and exposed via `SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS`, and similar variables; clients that pin certificates or use their own trust store fail. `secrets_env` and `secrets_files` deliver values into the sandbox (16 variables + 16 files, 128 KiB total), read at create and present in snapshots/forks. See [Secrets](https://developers.telnyx.com/docs/edge-compute/sandboxes/organization-resources/secrets).

## Persistence

A sandbox keeps its disk for its whole life and its memory/processes while paused; nothing survives termination, snapshots included. The root and workspace disks survive every pause; a paused sandbox uses no CPU and does not count against the concurrency quota. Snapshots are named copies of live memory and disks (up to 3 per sandbox); forks create independent siblings sharing a `swarm` ID. Retention: `timeout` defaults to 300s with `on_timeout` ending (or pausing); `idle_timeout` defaults to none with `on_idle` pausing (or terminating); paused retention is 7 days; lifecycle events are kept 7 days.

## Scale

Sandboxes are sized at create and fixed for their life; a create naming a size beside a template is refused (`422 template_field_conflict`). Fleet scaling uses batch creates (up to 10), templates (ready state), snapshots (prepared state), and forks (live state, up to 20 siblings); a fork answers at once with siblings in `starting`. No host room yields `503 no_capacity`. Each sandbox can run up to 32 concurrent execs (`409 exec_limit`); exec output is capped at 8 MiB kept for the 32 most recent finished execs. Warm pools are coming soon.

## Network and Ports

Outbound, inbound, and sandbox-to-sandbox traffic are controlled separately. By default the internet is reachable while private ranges and the platform deny set are blocked; outbound is shaped by `network.egress`, `allow_out`, secret rules, and an optional private Network. Inbound: every TCP port a process listens on gets its own public URL `https://<sandbox_id>-<port>.<region>.sandbox.telnyxcompute.com`; no port is declared in advance. `network.public_traffic` (fixed at create) controls access: `true` (default) lets anyone with the URL reach it; `false` requires the sandbox's `traffic_token` in a `Telnyx-Sandbox-Traffic-Token` header (`403 traffic_token_required`). `url_prefix` (1–12 lowercase letters/digits) gives a port a second name while the `sb` URL stays; a fork gets its own token.

A sandbox with `auto_resume: true` is woken by a port request, held up to 30s. Wake failures return `429 quota_exceeded`, `503 resume_failed`, or `504 wake_timeout`. Port states: `502 sandbox_not_running`, `502 port_closed`, `502 port_unreachable`, `503 too_many_connections` (>256 connections across all ports). Cookies set on `telnyxcompute.com` cross every sandbox and Edge Compute function unless scoped to a port host name.
