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

*Part 2 of 4 — see also: [Part 1](telnyx-edge-compute-cli-reference--part-1.md), [Part 3](telnyx-edge-compute-cli-reference--part-3.md), [Part 4](telnyx-edge-compute-cli-reference--part-4.md)*

The `telnyx-edge` CLI scaffolds, deploys, and manages Edge Compute functions, storage, actors, networks, and CPU Sandboxes. It is distributed via GitHub Releases and provides command groups for the full function lifecycle, observability, and local development.

## Observability

### logs

> **Requires CLI v0.5.1 or newer.**

```bash
telnyx-edge logs my-func                  # last 1h, up to 50 lines
telnyx-edge logs my-func --since 10m       # last 10 minutes
telnyx-edge logs my-func --last 200        # up to 200 lines
telnyx-edge logs my-func --json           # JSON output
```

Prints a deployed function's recent stdout and stderr, oldest line first. Reads a window of history and exits — it does not stay attached. Lines reach the platform a few seconds after the function writes them, so make a request, wait a moment, then run this. Each line prints as `[timestamp] [level] message`. The level is best-effort and frequently wrong on stack traces.

| Flag | Description |
|------|-------------|
| `--since` | How far back to read (Go duration: `10m`, `2h`; default `1h`, max `24h`) |
| `-n`, `--last` | Maximum lines to print (default `50`, max `250`) |
| `--json` | Output the result as a JSON object instead of formatted lines |
| `--type` | Log type to fetch: `runtime` or `invocations` |
| `--tail` | Stream new log lines live instead of reading history (requires CLI v0.5.3 or newer; see [Logs](/docs/edge-compute/observability/logs#tail-logs-live)) |

`--since` and `--last` are clamped rather than refused when they exceed the maximum. Warnings (incomplete result, truncated output) go to stderr so they never contaminate piped output.

### log-export

> **Requires CLI v0.5.3 or newer.**

```bash
telnyx-edge log-export set my-func --endpoint https://api.honeycomb.io/v1/logs --header x-honeycomb-team=abc123
telnyx-edge log-export set my-func --endpoint https://collector.example.com/v1/logs
telnyx-edge log-export set my-func --endpoint https://collector.example.com/v1/logs --invocations
telnyx-edge log-export get my-func
telnyx-edge log-export delete my-func
```

Configure where a function's runtime and/or invocation logs are pushed — an external OTLP endpoint (Honeycomb, Datadog, Grafana, your own collector) — as they happen. See [Log export](/docs/edge-compute/observability/log-export).

| Subcommand | Description |
|------|-------------|
| `set <function>` | Configure (or replace) a function's log export destination |
| `get <function>` | Show the current destination and which log types are exported |
| `delete <function>` | Stop exporting; idempotent |

`set` flags:

| Flag | Description |
|------|-------------|
| `--endpoint` | HTTPS URL to push logs to (required) |
| `--header` | Header attached to every push as `KEY=VALUE` (repeatable); encrypted at rest and never returned |
| `--runtime` | Export runtime logs; naming this flag alone exports runtime only |
| `--invocations` | Export invocation logs; naming this flag alone exports invocations only |

### metrics

> **Requires CLI v0.5.2 or newer.** Shows a deployed function's recent request and resource metrics: request count, success/error rates, latency percentiles (p50/p95/p99), CPU, and memory over a `--since` window (default `24h`, max `168h`).

```bash
telnyx-edge metrics <function>              # last 24 hours
telnyx-edge metrics <function> --since 1h --json
```

Full metric definitions and the window budget live in [Observability](/docs/edge-compute/observability).

### deployments

> **Requires CLI v0.5.2 or newer.** Shows a function's deploy history including why deploys failed — each ship's build, deploy, and rollback outcome.

```bash
telnyx-edge deployments <function>
```

## Storage, secrets, and bindings

### secrets

Secrets are organization-scoped key-value pairs. The arguments are positional — there are no `--name`/`--value` flags:

```bash
telnyx-edge secrets add STRIPE_API_KEY "sk_live_abc123"
telnyx-edge secrets list      # keys only — values are never shown
telnyx-edge secrets delete OLD_API_KEY
```

`add` on an existing key overwrites it. Values are injected at deploy time, so `ship` each function that uses a changed secret. Functions read secrets two ways, and both are always true: every secret is injected as a plain environment variable into **all** functions in your organization, and TypeScript functions can additionally declare a `secrets` binding and read through the typed `env.SECRETS.get()` — see [Secrets](/docs/edge-compute/configuration/secrets).

### bindings

Manages the org-level Telnyx credential (one per organization). The per-function flow needs none of these commands — declaring `[telnyx]` in `func.toml` wires the binding automatically on `ship`.

```bash
telnyx-edge bindings create     # provision the org credential (one per organization)
telnyx-edge bindings get        # binding metadata
telnyx-edge bindings validate   # check the credential works
telnyx-edge bindings update     # regenerate — use if you suspect compromise
telnyx-edge bindings delete     # remove; functions lose automatic Telnyx API access
```

### types

```bash
telnyx-edge types                  # writes telnyx-env.d.ts at the project root
telnyx-edge types -f ./my-func     # or point at another project directory
```

Generates TypeScript types for the `env` surface from your manifest (`func.toml` or `telnyx.toml`), folding every declared binding into one global `Env` interface:

| Declaration | Generated type |
|-------------|----------------|
| `[telnyx]` | `env.<BINDING>` is the Telnyx client class from the `telnyx` npm package |
| `secrets` | `env.SECRETS.get()` accepts the literal union of declared handles → `Promise<string>`; a typo'd handle fails to compile |
| `[storage.kv.<NAME>]` | `env.<NAME>` is `KvNamespace` from `@telnyx/edge-runtime` (v0.2.3+) |
| `[storage.cloudstorage.<NAME>]` | `env.<NAME>` is `CloudStorageBucket` from `@telnyx/edge-runtime` (v0.2.4+) |
| `[storage.sqldb.<NAME>]` | `env.<NAME>` is `SqlDatabase` from `@telnyx/edge-runtime` (SDK 0.9.0+) |
| `actors` | `env.<BINDING>` exposes the bound actor class's public method signatures (umbrella `telnyx.toml` projects only) |
| `ratelimits` | `env.<NAME>` is `RateLimiter` from `@telnyx/edge-runtime` (v0.4.0+, SDK 0.9.2+) |

Declarations only — no JavaScript, no runtime glue, no source edits. Re-run after changing any binding. `types` generates a `.d.ts` consumed by `tsc` — it has no effect on `js`, `go`, `python`, or `quarkus` runtimes; bindings on those runtimes are reached over REST — see [Bindings](/docs/edge-compute/runtime/bindings).

### storage

```bash
telnyx-edge storage kv create --name my-cache
telnyx-edge storage kv key put <namespace-id> user/123 "hello" --ttl 30s
telnyx-edge storage sqldb create --name links-db
telnyx-edge storage sqldb execute links-db --remote --command "SELECT 1"
telnyx-edge storage sqldb export links-db --remote --output ./database.sql
```

Manages KV storage namespaces and keys. `storage kv` covers namespace create/list/get/delete, and `storage kv key` covers put/get/list/delete including server-side TTL and prefix listing. Full flags and examples live in the [KV CLI reference](/docs/edge-compute/kv/cli).

`storage sqldb` manages SQL databases: create/list/get/delete, `execute` for running SQL out-of-band, `export` for dumping as `.sql`, and `migrations` for versioned schema files. Requires **CLI v0.3.0 or newer** — see the [SQL Databases CLI reference](/docs/edge-compute/sqldb/cli).
