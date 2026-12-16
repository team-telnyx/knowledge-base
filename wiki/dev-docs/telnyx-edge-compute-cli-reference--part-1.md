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

*Part 1 of 4 — see also: [Part 2](telnyx-edge-compute-cli-reference--part-2.md), [Part 3](telnyx-edge-compute-cli-reference--part-3.md), [Part 4](telnyx-edge-compute-cli-reference--part-4.md)*

The `telnyx-edge` CLI scaffolds, deploys, and manages Edge Compute functions, storage, actors, networks, and CPU Sandboxes. It is distributed via GitHub Releases and provides command groups for the full function lifecycle, observability, and local development.

## Installation

The CLI is distributed through [GitHub Releases](https://github.com/team-telnx/edge-compute/releases), not npm. Download the latest release for your OS/architecture — each command fetches the latest published release at install time, so there is no manual version step. Linux installs to `/usr/local/bin` with `sudo`, so in-place updates may also need `sudo telnyx-edge update`. To install a specific version, replace the version-resolution line with e.g. `VERSION=v0.7.0`. Windows users download the `.zip`, extract `telnyx-edge.exe`, and place it on `PATH`. In-place updates require CLI v0.5.13 or newer; older binaries must be manually reinstalled once first.

## update

> **Requires CLI v0.5.13 or newer.**

```bash
telnyx-edge update          # upgrade the CLI in place
telnyx-edge update --yes    # no confirmation prompt — for scripts and CI
```

Downloads the latest release for your platform, checks it against the release's published SHA-256 checksums, confirms the new binary runs, and replaces the current one. If already on the latest release it does nothing. If installed in a non-user-writable directory (e.g. `/usr/local/bin`), run `sudo telnyx-edge update`. For passwordless updates, install the binary in a user-writable directory on your `PATH`.

## auth

```bash
telnyx-edge auth login                       # OAuth 2.0 in the browser
telnyx-edge auth api-key set "KEY..."        # or persist a Telnyx API key
telnyx-edge auth status                      # verify the stored credential
```

Use either `auth login` or `auth api-key set` to authenticate, then `auth status` to confirm the credential works.

## Function lifecycle

### new-func

```bash
telnyx-edge new-func -l ts -n my-func
```

Creates a new function project. `-l`/`--language` selects the runtime (`ts`, `js`, `go`, `python`, `quarkus`); `-n`/`--name` sets the function name. On success the API response contains the function's UUID `func_id`. Rapid successive calls can hit HTTP 429 rate limits. Each scaffold includes a `func.toml` manifest plus language-specific files — see [HTTP handler](/docs/edge-compute/runtime/http-handler) for the entrypoint contract.

### ship

```bash
telnyx-edge ship                       # deploy the function in the current directory
telnyx-edge ship --from-dir ../other   # or any relative, absolute, or ~/ path
```

| Flag | Description |
|------|-------------|
| `-f`, `--from-dir` | Path to the function directory (default: current directory) |
| `-t`, `--timeout` | Deployment monitoring timeout as a Go duration (`2m`, `300s`; default `5m0s`) |

`ship` uploads, builds, pushes, and deploys the function named by the directory's `func.toml`. There is no environment flag — staging and production are [separate functions](/docs/edge-compute/deploy#staging-and-production). Umbrella projects (`telnyx.toml`) are bundled client-side before upload: the module graph rooted at `main` is compiled into a single file with esbuild (TypeScript/JavaScript only), and the manifest is included so the platform can deploy any `actors` it declares. Each successful ship produces an immutable revision and prints the live URL `{func-name}-{func-id-prefix}.telnxcompute.com`, stable across deploys — see [Routes & Domains](/docs/edge-compute/configuration/routing).

### ship status

```bash
telnyx-edge ship status my-func
telnyx-edge ship status my-func --logs
```

Reports the outcome of a function's latest ship, classified by where it failed. Prints one actionable line: an icon plus the reason from the platform. A build- or deploy-stage failure additionally shows a short title naming the stage, with the reason below it. `--logs` adds a snippet underneath when the platform sent one — always for a build failure, and for a deploy failure only when it was a startup crash.

| Flag | Description |
|------|-------------|
| `--logs` | Also print the build log or crash output, when the platform sent one |

The `<function>` argument accepts a function name or id (resolved like `inspect`). Read-only.

### list

```bash
telnyx-edge list
telnyx-edge list --page 2 --page-size 50
```

Lists your functions — id, name, status, creation time, and invoke URL. Paginated: `--page` (default 1) and `--page-size` (default 25).

### inspect

```bash
telnyx-edge inspect my-func
```

Shows one function's status, invoke URL, and timestamps, plus the actor types it binds — each binding's type, status, and owner/reference role. Accepts a name or an id (first column of `list`).

### revisions

```bash
telnyx-edge revisions list my-func
```

Lists the most recent revisions for a function, newest first, with each revision's id, ship time, author, and deploy status; the revision currently serving traffic is marked. Every successful `ship` produces an immutable revision — see [Versions & Rollback](/docs/edge-compute/configuration/versions).

### rollback

```bash
telnyx-edge rollback my-func a1b2c3d
```

Instantly retargets traffic to an existing, immutable revision across all clusters — no rebuild, no re-upload. Only revisions that reached `deploy_ok` can be rolled back; get ids from `revisions list`. Your source tree is untouched — the next `ship` deploys whatever is on disk, as a new revision.

### reset-func

```bash
telnyx-edge reset-func broken-func
```

Tears down a failed function's deployed resources and returns it to the `created` state — preserving its id, name, and config. Allowed only from terminal failure states (`build_failed`, `deploy_failed`, `delete_failed`). A healthy function can't be reset (use `delete-func`), and an in-progress operation must finish first.

### delete-func

```bash
telnyx-edge delete-func my-old-func
```

Deletes a function by name. This cannot be undone — the function, its revisions, and its URL are gone.
