---
title: Telnyx Edge Compute CLI Reference
summary: The `telnyx-edge` CLI scaffolds, deploys, and manages Edge Compute functions,
  storage, actors, networks, and CPU Sandboxes. It is distributed via GitHub Releases
  and provides command groups for the full function lifecycle, observability, and
  local development.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/reference/cli
updated_at: 2026-12-15T16:00:05Z
---

# Telnyx Edge Compute CLI Reference

*Part 4 of 4 — see also: [Part 1](telnyx-edge-compute-cli-reference--part-1.md), [Part 2](telnyx-edge-compute-cli-reference--part-2.md), [Part 3](telnyx-edge-compute-cli-reference--part-3.md)*

The `telnyx-edge` CLI scaffolds, deploys, and manages Edge Compute functions, storage, actors, networks, and CPU Sandboxes. It is distributed via GitHub Releases and provides command groups for the full function lifecycle, observability, and local development.

## CPU Sandboxes

> **Requires CLI v0.6.0 or newer** and a Sandbox-enabled Telnyx account.

Use `sandbox-cpu` to manage isolated, persistent CPU Sandboxes. The CLI handles authentication, regional routing, and sandbox data-plane tokens. Run `telnyx-edge sandbox-cpu --help` for the complete command list and options.

```bash
telnyx-edge sandbox-cpu create --image docker.io/library/python:3.12-slim --name example-sandbox --timeout 1800
telnyx-edge sandbox-cpu exec example-sandbox -- python3 -c "print(1 + 1)"
telnyx-edge sandbox-cpu cp ./input.csv example-sandbox:/workspace/input.csv
telnyx-edge sandbox-cpu pause example-sandbox
telnyx-edge sandbox-cpu resume example-sandbox
telnyx-edge sandbox-cpu terminate example-sandbox --yes
```

| Command | What it does |
|---------|--------------|
| `create` | Create a sandbox from a container image |
| `list`, `get` | Find sandboxes and inspect their state |
| `update` | Change a sandbox's URL prefix, metadata, and tags (v0.6.1+) |
| `exec`, `connect` | Run commands and connect to sandboxes |
| `exec attach` | Attach to an existing exec and optionally forward stdin |
| `cp`, `ls`, `stat`, `mkdir`, `mv`, `rm` | Transfer and manage files |
| `pause`, `resume`, `terminate` | Manage sandbox lifecycle |
| `fork`, `snapshot`, `template`, `batch` | Reuse environments and create copies |
| `network` | Configure sandbox networking |
| `logs`, `metrics`, `events` | Inspect sandbox activity |
| `api` | Make requests to the Sandbox API |

New sandboxes have a short ID, `sb-<region>-<26 characters>`. CLI v0.6.1 or newer reads it wherever a command takes a sandbox; an older version reads it as a sandbox name and finds no sandbox, so [upgrade the CLI](#update) first.

For an end-to-end walkthrough including file upload and API equivalents, see the [CPU Sandbox Quick Start](/docs/edge-compute/sandboxes/quick-start). See also the [CPU Sandbox documentation](/docs/edge-compute/sandboxes).

### sandbox-cpu private networking

With CLI v0.8.0 or later, use `--private-network` on `create`, `fork`, or `network set` to attach a [private Network (Preview)](/docs/edge-compute/sandboxes/private-network). Pass the Network UUID, not its name. Use `--private-network none` to detach with `network set` or to fork without inheriting the attachment. `network set` replaces the internet egress policy, so repeat the egress mode and any `--allow-out` entries to keep. `get` shows the attached Network and its status.

### sandbox-cpu exec attach

```bash
telnyx-edge sandbox-cpu exec attach -i <sandbox> <exec-id>
```

The `-i` (`--interactive`) option forwards stdin. In CLI v0.7.3, `sandbox-cpu exec -i` does not allocate a terminal, and `-t`, `-it`, and `--tty` are unsupported. To open an interactive terminal, create a PTY exec through the API and then attach using the [temporary CLI workaround](/docs/edge-compute/sandboxes/data-plane-operations/execs#interactive-terminal-using-the-cli).

### sandbox-cpu template logs

> **Requires CLI v0.7.3 or newer.**

```bash
telnyx-edge sandbox-cpu template logs doc-web                  # the build log
telnyx-edge sandbox-cpu template logs doc-web -f               # follow the build until ready or failed
telnyx-edge sandbox-cpu template logs doc-web --source start   # the start command's output
```

Reads every page of a template's [logs](/docs/edge-compute/sandboxes/organization-resources/templates#logs). The argument is a template ID or name. A line that is not printable text is printed quoted. If the build starts again during the read, the read starts over, and a line on stderr marks it.

| Flag | Description |
|------|-------------|
| `--source` | `build` (default), the image build's lines for the current build attempt, or `start`, the start command's output |
| `--region` | The template's region, when its name is in use in several regions |
| `-f`, `--follow` | Read the build log every second until the template is `ready` (exit `0`) or `failed` (exit `1`, after the last lines, with the failure and its `failure_detail` as the error). Takes `--source build` only |
| `--json` | Print an array of the API's log lines, or with `-f`, newline-delimited `log` frames ended by an `end` frame whose `reason` is `completed`, or `failed` for a failed template |

`template create --wait` prints the build log's lines on stderr as they come. A failed template's error names its `failure` and `failure_detail`, such as `Template tpl-… failed: build_failed (image_path_too_deep)`. After `start_failed` or `ready_timeout`, the start command's last output follows on stderr under `The start command's last output:`. Under `--json`, neither is printed.

`template get` shows `Failure` and `Failure detail` for a failed template, with `-` when `failure_detail` is `null`.

## CLI management

### status

```bash
telnyx-edge status
```

Self-diagnostics: config file existence, authentication status, and connectivity to `https://api.telnyx.com`. Run it first when any other command misbehaves.

### config

Views and changes persistent CLI preferences stored in `~/.telnyx-edge/config.toml` (for example, confirmation-prompt behavior). Authentication and endpoint settings are managed by [auth](#auth) and shown by [status](#status), not by this command.

---

**Related:**
- [Configuration](/docs/edge-compute/configuration) — every `func.toml` / `telnyx.toml` key the CLI reads
- [CI/CD](/docs/edge-compute/deploy) — install, authenticate, and ship from a pipeline
- [Versions & Rollback](/docs/edge-compute/configuration/versions) — how revisions and rollback behave
- [KV CLI](/docs/edge-compute/kv/cli) — the full `storage kv` surface
- [SQL Databases CLI](/docs/edge-compute/sqldb/cli) — the full `storage sqldb` surface, including `execute`, `export`, and `migrations`
- [Stateful Actors](/docs/edge-compute/stateful-actors) — the projects behind `--actor` and the `actors` command
