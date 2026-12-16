---
title: Telnyx Edge Compute Configuration Reference
summary: Comprehensive reference for configuring Telnyx Edge Compute projects, covering
  TOML manifests, environment variables, secrets, bindings, routing, versions, and
  deployment workflows.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/configuration
- url: https://developers.telnyx.com/docs/edge-compute/configuration/environment-variables
- url: https://developers.telnyx.com/docs/edge-compute/configuration/routing
- url: https://developers.telnyx.com/docs/edge-compute/configuration/secrets
- url: https://developers.telnyx.com/docs/edge-compute/configuration/versions
updated_at: 2026-12-15T16:44:17Z
---

# Telnyx Edge Compute Configuration Reference

*Part 1 of 2 — see also: [Part 2](telnyx-edge-compute-configuration-reference--part-2.md)*

Comprehensive reference for configuring Telnyx Edge Compute projects, covering TOML manifests, environment variables, secrets, bindings, routing, versions, and deployment workflows.

## Manifests and Project Forms

Every Edge Compute project has a TOML manifest at its root that declares what `telnyx-edge ship` deploys and the bindings resolved onto `env`. There are two forms:

- **`func.toml`** (classic): a single function written by `telnyx-edge new-func`, which registers the function server-side, pre-filling `func_id`. Declares `[env_vars]`, `[telnyx]`, `secrets`, `[storage.kv.<NAME>]`, `[storage.cloudstorage.<NAME>]`, `[storage.sqldb.<NAME>]`, and `ratelimits`.
- **`telnyx.toml`** (umbrella): a JavaScript/TypeScript project with a top-level `main` entry, bundled client-side on `ship`. Declares the same binding blocks plus `actors`, which classic projects cannot.

`telnyx-edge types` reads either form and writes `telnyx-env.d.ts`, typing `env.<binding>` for each declaration. Configuration changes take effect on the next `telnyx-edge ship` — there is no live update.

### [edge_compute] — identity

| Key | Value |
|-----|-------|
| `func_id` | The function's UUID, written by `new-func` when registering server-side. This is what `ship` deploys. Swapping `func.toml` files switches deploy targets. |
| `func_name` | The function name, first part of the invoke URL: `https://{func_name}-{func_id-prefix}.telnyxcompute.com`. |

### telnyx.toml keys

| Key | Value |
|-----|-------|
| `name` | Function name; platform registers the function. |
| `main` | Entry module; root of the client-side esbuild bundle. |
| `compatibility_date` | Runtime compatibility pin. |
| `actors` | Actor bindings: `binding` is the `env` property, `type` the class per name. |
| `ratelimits` | Rate limiter bindings: `name` becomes `env` property, `limit` per-key budget, `period` window. |

## Environment Variables

Functions run as real containers, so configuration reaches your code as ordinary process environment variables — `process.env`, `os.environ`, `os.Getenv`, `System.getenv`. There is no separate configuration API to learn.

### What's in the environment

| Variable | Where it comes from |
|----------|---------------------|
| `PORT` | Set by the platform; HTTP server listens on it. |
| Every `[env_vars]` key | Declared in manifest; injected verbatim on each deploy. |
| Every secret key | `telnyx-edge secrets add` injects into all functions in organization. |
| `TELNYX_API_KEY` | Injected when function declares a `[telnyx]` binding. |

### Declaring variables

Define non-sensitive config under `[env_vars]` in `func.toml` or `telnyx.toml`:

```toml
[edge_compute]
func_id   = "7819cf01-39a8-400e-9bce-3d792ffa4017"
func_name = "demo-ts"

[env_vars]
LOG_LEVEL   = "info"
MAX_RETRIES = "3"
DEBUG       = "false"
```

Three behavioral contracts:

- **All values are strings.** Parse numbers/booleans in code.
- **Changes take effect on next `ship`.**
- **Names share `env` namespace with bindings.** Same name as a binding (or named `SECRETS` while `secrets` declared) → `ship` warns and proceeds; rename one. A binding named `SECRETS` or duplicate `secrets` handle → hard error.

`[env_vars]` values are plaintext in manifest/git. Put credentials in secrets instead.

### Reading variables

```ts
const port = Number(process.env.PORT ?? 8080);
const logLevel = process.env.LOG_LEVEL ?? "info";
const maxRetries = Number(process.env.MAX_RETRIES ?? "3");
const debug = process.env.DEBUG === "true";
```

### Scoped variables for actors

In `telnyx.toml`, `env_vars.scoped` applies to specific actors. Each `actors` block can have its own env_vars. Keys directly under `[env_vars]` reach only the function.

| Declared in | Reaches |
|-------------|---------|
| `[env_vars]` (top-level keys) | The function |
| `[env_vars.function]` | The function |
| `[env_vars.shared]` | Function and every actor type |
| `[env_vars.actor]` | Every actor type, not the function |
| `env_vars = { ... }` on `actors` | That one actor type |

Resolution precedence by specificity layer:

- Function: `[env_vars.shared]` → `[env_vars]` → `[env_vars.function]`
- Actor type: `[env_vars.shared]` → `[env_vars.actor]` → that type's `actors` env_vars

Conflicts: ship fails if `actors` blocks binding same `type` have differing env_vars. Local `dev` validates with same rules as ship. Reserved names: `TELNYX_RUNTIME_BINDINGS`, `TELNYX_ACCOUNT_ID`, `TELNYX_BINDINGS_JSON`, `EC_ACTOR_ROUTER_URL`, `EC_ACTOR_WS_DIAL`. Actor scopes additionally reserve `ACTOR_ENTRY`, `BUNDLE_REF`, `POD_IP`, `SQLITE_SIDECAR_PORT`, `TELNYX_ACTOR_DATA_DIR`, `TELNYX_ACTOR_METHOD_TIMEOUT_MS`, `TELNYX_ACTOR_STATE_STORE`, `TELNYX_API_BASE_URL`, `TELNYX_BUILTIN_ACTOR_TYPE`, `TELNYX_CONFIG_PATH`, `TELNYX_OBJECTSTORE_BUCKET`, `TELNYX_OBJECTSTORE_HOST`, `TELNYX_OBJECTSTORE_REGION`, `TELNYX_SECRETS_BINDING`, `TELNYX_SQL_ENGINE`, `TELNYX_WS_DIAL_AUTH`, `TELNYX_WS_DIAL_AUTH_KEY`, `TELNYX_WS_DIAL_AUTH_KEY_PREVIOUS`.

### Names, values and limits

`ship` rejects manifest breaking these, naming each offending key:

- Names: letters/digits/underscores, start with letter/underscore, max 255 chars.
- Values: strings max 10,000 bytes, may not begin with `{{`.
- At most 50 variables per workload after resolution.

## Secrets

Secrets are key-value pairs for API keys, passwords, signing keys. Scoped to organization, stored server-side, never shown by CLI. Every function receives them.

### Managing secrets

```bash
telnyx-edge secrets add STRIPE_API_KEY "sk_live_abc123"
telnyx-edge secrets list
telnyx-edge secrets delete OLD_API_KEY
```

Injected at deploy time — ship each function after add/update.

### Reading secrets

As environment variables (every language): no declaration needed; just read `process.env.<KEY>`. Through typed binding (TypeScript only): declare `secrets` in manifest, run `telnyx-edge types`, then read `env.SECRETS.get("<binding>")` — returns `Promise<string>`. Binding handle is decoupled from stored key name; typo'd handle fails compile.

### Rotating a secret

`add` with existing key overwrites value; then `ship` each function that uses it.

### Scoping

Organization-scoped; no per-env scoping. Use key name encoding if needed. No local emulation in CLI.

## Bindings Catalogue

Each binding block resolves to a handle on `env`:

### secrets — secret bindings

| Key | Value |
|-----|-------|
| `binding` | Handle passed to `env.SECRETS.get()`. |
| `name` | Stored secret key from `telnyx-edge secrets add`. |

### [telnyx] — Telnyx API binding

| Key | Value |
|-----|-------|
| `binding` | `env.<binding>` is a pre-authenticated Telnyx SDK client (TypeScript). Also injects `TELNYX_API_KEY` env var. |

### [storage.kv.\<NAME\>] — KV namespace binding

| Key | Value |
|-----|-------|
| block key | Handle — `env.<NAME>` is a KvNamespace (get/put/delete/list). |
| `id` | KV namespace UUID from `telnyx-edge storage kv create`. |

### [storage.cloudstorage.\<NAME\>] — Cloud Storage bucket binding

| Key | Value |
|-----|-------|
| block key | Handle — `env.<NAME>` is a CloudStorageBucket (get/put/head/delete/list). TS-only, @telnyx/edge-runtime >= 0.3.0. |
| `bucket_name` | Name of existing Cloud Storage bucket. |
| `region` | Bucket region: us-central-1, us-east-1, us-west-1, eu-central-1, ap-southeast-1, ca-central-1. |

### [storage.sqldb.\<NAME\>] — SQL database binding

| Key | Value |
|-----|-------|
| block key | Handle — `env.<NAME>` is a SqlDatabase (prepare/batch/exec). TS-only, @telnyx/edge-runtime >= 0.9.0. |
| `id` | Database UUID from `telnyx-edge storage sqldb create`. |

### actors — actor bindings (umbrella only)

| Key | Value |
|-----|-------|
| `binding` | Property on env — handle to actor instance. |
| `type` | Class to instantiate per name. |

### ratelimits — per-key rate limiting

| Key | Value |
|-----|-------|
| `name` | Binding handle; uppercased, hyphens become underscores. |
| `limit` | Max successful checks per key/window. |
| `period` | Window duration in seconds; only 10 or 60 allowed. |
| `namespace_id` | Optional; shared counter namespace across functions. |
