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

*Part 3 of 4 — see also: [Part 1](telnyx-edge-compute-cli-reference--part-1.md), [Part 2](telnyx-edge-compute-cli-reference--part-2.md), [Part 4](telnyx-edge-compute-cli-reference--part-4.md)*

The `telnyx-edge` CLI scaffolds, deploys, and manages Edge Compute functions, storage, actors, networks, and CPU Sandboxes. It is distributed via GitHub Releases and provides command groups for the full function lifecycle, observability, and local development.

## Stateful Actors

```bash
telnyx-edge actors list               # the account's registered actor types
telnyx-edge actors inspect Account    # one type, its attached functions, + live instance count
telnyx-edge actors instances Account  # list persisted instances (type/id pairs)
telnyx-edge actors logs Counter       # recent runtime + invocation logs
telnyx-edge actors metrics Counter    # recent request + resource metrics
telnyx-edge actors delete Account     # delete an account-scoped type
```

Inspects and manages the [Stateful Actor](/docs/edge-compute/stateful-actors) types registered to your account (account-scoped, keyed by type). `inspect` reports the actor type's live instance count; `instances` lists the persisted instances (type/id pairs, e.g. `Counter/alice`); `logs` and `metrics` show recent activity — see [Stateful Actor observability](/docs/edge-compute/stateful-actors/observability). Output renders backend state — never inferred from local files.

### actors logs

> **Requires CLI v0.5.8 or newer; `--tail` requires CLI v0.5.10 or newer.**

```bash
telnyx-edge actors logs Counter                       # both streams, interleaved
telnyx-edge actors logs Counter --type runtime        # console.log/error output only
telnyx-edge actors logs Counter --type invocations    # one record per method call
telnyx-edge actors logs Counter --type invocations --instance alice
telnyx-edge actors logs Counter --since 10m --last 200 --json
telnyx-edge actors logs Counter --tail                   # stream new lines live
```

Prints a StatefulActor type's recent logs, oldest line first. Reads a window of history and exits — does not stay attached. Without `--type`, both streams print interleaved by time: `runtime` is the `console.log`/`error` output from your own method bodies; `invocations` is one platform-recorded record per method call (auto-RPC, `fetch()`, or `alarm()`), so it reports traffic even for a type that logs nothing.

With `--tail`, the command switches to live mode instead: it stays attached and streams new lines as they arrive (`Ctrl-C` stops cleanly). `--since` and `--last` are ignored in live mode; `--type` and `--instance` filter it the same way as history mode. With `--json`, live mode emits one JSON object per line. Sessions are severed roughly every 10 minutes by the API edge proxy; the CLI reconnects automatically with backoff, but lines emitted during the gap are lost — use history mode when completeness matters.

| Flag | Description |
|------|-------------|
| `--type` | Log type to fetch: `runtime` or `invocations` (omit for both, interleaved) |
| `--instance` | Keep only this instance's records; valid only with `--type invocations` |
| `--since` | How far back to read (Go duration: `10m`, `2h`; default `1h`, max `24h`) |
| `-n`, `--last` | Maximum lines to print (default `50`, max `250`) |
| `--tail` | Stream new log lines live instead of reading history (`--since`/`--last` ignored) |
| `--json` | Output the result as a JSON object instead of formatted lines |

Runtime lines print as `[timestamp] [level] message`. Invocation lines print as `[timestamp] instance method outcome <duration>ms`, where outcome is `ok` or an error outcome.

### actors metrics

> **Requires CLI v0.5.8 or newer.**

```bash
telnyx-edge actors metrics Counter
telnyx-edge actors metrics Counter --since 6h
telnyx-edge actors metrics Counter --json
```

Shows a StatefulActor type's recent request and resource metrics: request count, success/error rates, latency (p50/p95/p99/average), average request/response byte sizes, CPU, memory, and stored state size. Defaults to the last `24h`.

Stored state is the type's total `ctx.storage.sql` size across all its instances over the window, not a per-instance figure — per-instance point-in-time size stays on `actors instances`.

`--since` is capped at `90h`: past the backend's invocation-window budget, request/latency/byte-size fields would come back null while CPU, memory, and storage kept reporting, so the CLI refuses wider windows rather than return a partial response.

| Flag | Description |
|------|-------------|
| `--since` | How far back to summarize (e.g. `1h`, `24h`, `90h`; default `24h`, max `90h`) |
| `--json` | Output the raw metric aggregate response as JSON |

## Local development

### dev

> **Requires CLI v0.5.6 or newer.** Runs a `telnyx.toml` project locally in Docker — the function runtime and its StatefulActors (KV, SQL, alarms) — served at `http://127.0.0.1:8787`, with hot reload on save. Needs Docker with Compose v2.17 or later; the first run downloads about 1 GB of runtime images.

```bash
telnyx-edge dev                # boot + watch
telnyx-edge dev --no-watch     # boot and return (scripts, CI)
```

Local state persists between runs. Bindings that need the platform (`secrets`, `[telnyx]`, `[storage.*]`, `ratelimits`) are not available locally and are listed at startup. See [Local Development](/docs/edge-compute/stateful-actors/local-development) for the full guide, including how to reset the local environment and delete persisted state.

## Networking and connectivity

### domains

Manages custom domains for a function. After adding a hostname, verify domain ownership and upload your own TLS certificate before serving HTTPS traffic.

```bash
telnyx-edge domains list
telnyx-edge domains add api.example.com <function_id>
telnyx-edge domains verify api.example.com
telnyx-edge domains cert upload api.example.com --cert <cert-file> --key <key-file>
telnyx-edge domains delete api.example.com
```

See [Custom Domains](/docs/edge-compute/custom-domains) for DNS and certificate setup.

### tunnel

> **Requires CLI v0.5.14 or newer.**

Creates tunnels and runs the tunnel process that connects a host within the user's network to Telnyx.

```bash
telnyx-edge tunnel create chicago-dc
telnyx-edge tunnel list
telnyx-edge tunnel get chicago-dc
telnyx-edge tunnel run --token tnl_…
telnyx-edge tunnel rotate-token chicago-dc
telnyx-edge tunnel delete chicago-dc
```

`create` and `rotate-token` print the token once. `run` needs only the token, from `--token` or `TELNYX_TUNNEL_TOKEN`. See [Tunnel](/docs/network/tunnel).

### network

> **Requires CLI v0.5.16 or newer.** `network route` needs only v0.5.14; the DNS and peer subcommands need v0.5.17 or newer.

Manages the [Networks](/docs/network/overview) your functions join through a `network.*` binding: create, list, inspect, rename, and delete Networks; attach DNS resolvers, WireGuard Interfaces and peers, Tailscale Subnet Routers; and manage the tunnel routes that send a subnet to a tunnel. Networks are named by name or ID.

```bash
telnyx-edge network create acme-prod
telnyx-edge network list
telnyx-edge network get acme-prod
telnyx-edge network rename acme-prod acme-vpn
telnyx-edge network regions --service cloud_vpn
telnyx-edge network interface create acme-prod --region ashburn-va --wait
telnyx-edge network dns create acme-prod --region ashburn-va --wait
telnyx-edge network peer create acme-prod-ashburn-va laptop
telnyx-edge network router create acme-prod --region ashburn-va --route 172.27.0.0/24 --auth-key-file key.txt --wait
telnyx-edge network route add acme-prod 10.20.0.0/16 --tunnel chicago-dc
telnyx-edge network route list acme-prod
telnyx-edge network route delete <route_id>
telnyx-edge network delete acme-prod --yes
```

Deleting a Network asks for confirmation first; pass `--yes` to skip the prompt in scripts and CI — without a terminal the CLI exits with an error rather than prompting. The interface, resolver, peer, and router deletes accept `--yes` as well. A Network that still has a WireGuard Interface or a Tailscale Subnet Router is refused: delete those first.

See [Network](/docs/network/overview), [WireGuard Interface](/docs/network/wireguard-interfaces), [Private Ingress](/docs/edge-compute/private-ingress), [Routes](/docs/network/tunnel/features/routes), and [Tailscale Subnet Router](/docs/network/tailscale-subnet-router).
