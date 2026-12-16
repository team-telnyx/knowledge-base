---
title: Edge Compute Observability
summary: Edge Compute provides visibility into function execution through runtime
  logs, invocation logs, metrics, deployment history, ship status, health checks,
  and log export — accessible via the telnyx-edge CLI or the Edge Compute API.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/observability
- url: https://developers.telnyx.com/docs/edge-compute/observability/api-reference
- url: https://developers.telnyx.com/docs/edge-compute/observability/deployment-history
- url: https://developers.telnyx.com/docs/edge-compute/observability/health-checks
- url: https://developers.telnyx.com/docs/edge-compute/observability/log-export
- url: https://developers.telnyx.com/docs/edge-compute/observability/logs
- url: https://developers.telnyx.com/docs/edge-compute/observability/metrics
updated_at: 2026-12-15T15:58:33Z
---

# Edge Compute Observability

*Part 1 of 2 — see also: [Part 2](edge-compute-observability--part-2.md)*

Edge Compute provides visibility into function execution through runtime logs, invocation logs, metrics, deployment history, ship status, health checks, and log export — accessible via the telnyx-edge CLI or the Edge Compute API.

## What you can observe

| Area | What it tells you | CLI |
| --- | --- | --- |
| Runtime logs | stdout/stderr, `console.log`, errors, uncaught exceptions | `telnyx-edge logs <function>` |
| Invocation logs | One record per HTTP request served | `telnyx-edge logs <function> --type invocations` |
| Metrics | Request counts, HTTP rates, latency, CPU, memory | `telnyx-edge metrics <function>` |
| Latest ship outcome | Whether latest ship succeeded, running, or failed, with stage and reason | `telnyx-edge ship status <function>` |
| Deployment history | Previous ships, status, build duration, active revision, per-ship failures | `telnyx-edge deployments <function>` |
| Health checks | Application-level health via a `/health` route | Your `/health` route + external checker |

The CLI also provides read-only views of function inventory: `telnyx-edge list` (every function: id, name, status, creation time, invoke URL), `telnyx-edge inspect <function>` (one function's status, invoke URL, timestamps, actor bindings), and `telnyx-edge status` (CLI self-diagnostics: config, auth, connectivity). Add `-v` for verbose client-side logging when a command itself misbehaves.

## Logs

Two log types are exposed through the same CLI command and API:

| Type | Source | Contains |
| --- | --- | --- |
| `runtime` | Your function | stdout/stderr such as `console.log`, `console.error`, uncaught exceptions |
| `invocations` | Edge Compute platform | One record per HTTP request served |

```bash
telnyx-edge logs my-func                    # runtime, default
telnyx-edge logs my-func --type runtime
telnyx-edge logs my-func --since 10m
telnyx-edge logs my-func --last 200
telnyx-edge logs my-func --json
telnyx-edge logs my-func --type invocations --since 10m
```

Each line prints as `[timestamp] [level] message`, oldest first. The level is best-effort and can be inaccurate on stack traces; a multi-line error arrives as several separate entries. `--since` defaults to `1h` (capped at `24h`); `--last` defaults to `50` (capped at `250`). Invocation records include timestamp, HTTP method, path, status code, duration, request/response size, and serving region.

### Tail logs live (CLI v0.5.3+)

```bash
telnyx-edge logs my-func --tail
telnyx-edge logs my-func --tail --type invocations
telnyx-edge logs my-func --tail --json
```

`--tail` switches from reading a time window to live streaming over WebSocket — no polling and no history. Only lines written while you are attached arrive. In tail mode, `--since` and `--last` are silently ignored; an unset `--type` shows both log types interleaved as they arrive. If the connection drops, the CLI reconnects with capped backoff and keeps streaming. With `--json`, each line is one JSON object in the shape of the record.

### Custom events to your own sink

Runtime and invocation logs cover platform-retained logs. For application-specific structured events, send them over HTTPS to a collector you control. Store the collector credential as a [secret](https://developers.telnyx.com/docs/edge-compute/configuration/secrets), never in code.

In `func.toml`:

```toml
secrets
binding = "LOG_SINK_KEY"
name    = "LOG_SINK_KEY"
```

```bash
telnyx-edge secrets add LOG_SINK_KEY "<your collector's API key>"
telnyx-edge types
```

Keep telemetry off the response's critical path, apply an outbound timeout, and do not let a failed telemetry request fail the function response. Log metadata rather than sensitive request payloads.

## Metrics

```bash
telnyx-edge metrics my-func
telnyx-edge metrics my-func --since 6h
telnyx-edge metrics my-func --errors
telnyx-edge metrics my-func --json
```

Accepts a function name or id and defaults to the last `24h`. The summary includes request count, HTTP 2xx/4xx/5xx rates, p50/p95/p99/avg latency, CPU usage, and memory usage. `--errors` gives the HTTP-error view; `--json` returns the raw aggregate API response. The API surface is `GET /v2/compute/funcs/{id}/metric_aggregates`.

## Log export

Pushes a function's logs to an external HTTPS endpoint over HTTPS as they happen in [OpenTelemetry OTLP](https://opentelemetry.io/docs/specs/otlp/) format. Any OTLP-compatible destination works: Honeycomb, Datadog, Grafana, or your own OpenTelemetry Collector. Requires CLI v0.5.3+. One function has at most one destination; setting a new one replaces the old.

```bash
telnyx-edge log-export set my-func --endpoint https://api.honeycomb.io/v1/logs --header x-honeycomb-team=abc123
```

`log-export set` is a full replace, not a patch.

| Flags passed | What is exported |
| --- | --- |
| neither `--runtime` nor `--invocations` | both runtime and invocation logs (the default) |
| `--runtime` only | runtime logs only |
| `--invocations` only | invocation logs only |
| `--runtime` and `--invocations` together | each flag sets its type explicitly, e.g. `--runtime=false --invocations=true` |

| Flag | Description |
| --- | --- |
| `--endpoint` | HTTPS URL to push logs to (required) |
| `--header` | Header as `KEY=VALUE` (repeatable); encrypted at rest, never returned |
| `--runtime` | Export runtime logs |
| `--invocations` | Export invocation logs |

```bash
telnyx-edge log-export get my-func          # shows endpoint + log types; headers never shown
telnyx-edge log-export delete my-func       # idempotent: succeeds even when unconfigured
```

With `--json`, `get` returns `{"configured": true, "data": {...}}` or `{"configured": false, "data": null}`.

### Delivery and security

- Delivery is continuous and near-real-time — not a batch. Export is a fan-out from storage, so configuring export never stops logs from being stored and readable with `logs`. A temporarily unreachable destination does not lose stored logs; export retries with a bounded retry policy. No history replay: export begins with logs generated after the destination is configured.
- Runtime and invocation logs can both be exported to the same destination, interleaved; each record carries the function's identity.
- The endpoint must be HTTPS. Header values (such as collector auth tokens) are encrypted at rest and never returned by the API or CLI.
- Export the minimum you need: invocation records contain request metadata, and runtime logs contain whatever your code prints. Do not log sensitive payloads.

## Deployment history and ship status

### Latest ship outcome

```bash
telnyx-edge ship status my-func
telnyx-edge ship status my-func --logs
```

`ship status` reports whether the latest ship succeeded, is still building, or failed. A failure is classified by stage: build, deploy, platform, pre-build, or security review, and includes a customer-facing reason. `--logs` prints the platform-provided snippet when one is available.

### Deployment history

```bash
telnyx-edge deployments my-func
telnyx-edge deployments my-func --json
```

One row per ship, newest first: when it was shipped, who shipped it, how it ended, build duration, the active revision, and — for failed ships — the failure stage and reason. Each failed ship keeps its own failure reason. A build that fails before producing an image has no revision id and is not a rollback target. For rollback behavior, see [Versions and rollback](https://developers.telnyx.com/docs/edge-compute/configuration/versions).
