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

*Part 2 of 2 — see also: [Part 1](telnyx-edge-compute-configuration-reference--part-1.md)*

Comprehensive reference for configuring Telnyx Edge Compute projects, covering TOML manifests, environment variables, secrets, bindings, routing, versions, and deployment workflows.

## Resources configured outside the manifest

The manifest references resources existing outside it by name or ID — created separately:

- **Secret values**: stored via `telnyx-edge secrets`.
- **KV namespaces**: created with `telnyx-edge storage kv create`.
- **Cloud Storage buckets**: created via portal or [S3 API](https://developers.telnyx.com/docs/cloud-storage/quick-start).
- **SQL databases**: created with `telnyx-edge storage sqldb create`.
- **Rate limiters**: exception — `ratelimits` block creates platform-managed binding during deploy; no separate resource.

## Ship-time validation

Binding handles and `[env_vars]` names share one env namespace. `ship`/`types` enforce:

- Duplicate `secrets` handles: hard rejection.
- Binding/actor named `SECRETS` when `secrets` declared: hard rejection.
- Collision between `[env_vars]` and binding (or `[env_vars]` entry named `SECRETS`): warns only.
- `ratelimits` validation: non-empty `name`, no duplicates, `limit` positive, `period` is 10 or 60.

## Routes and Domains

Every function gets a public HTTPS URL. [Private Ingress](https://developers.telnyx.com/docs/edge-compute/private-ingress) delivers from a Network; `private = true` removes public URL. Requests time out after 30s default (60s max).

### Public URL pattern

```
https://{func-name}-{func-id-prefix}.telnyxcompute.com
```

`func-id-prefix` is the first 10 chars of `func_id`. `ship` prints the URL; `list` shows all invoke URLs.

Custom domains: see [Custom Domains guide](https://developers.telnyx.com/docs/edge-compute/custom-domains).

## Versions and Rollack

Each successful `ship` produces an immutable revision. `revisions list` shows history. `rollback` retargets traffic to previous revision without rebuild or upload.

```bash
telnyx-edge revisions list my-func
telnyx-edge rollback my-func a1b2c3d
```

Constraints:

- Target must have reached `deploy_ok`.
- Rollback doesn't touch source; next `ship` deploys disk contents as new revision.

For terminal failure states, use `telnyx-edge reset-func` to tear down deployed resources and return to `created` state, preserving ID/name/config.

## Next Steps

- Stateful Actors — actor bindings and configuration
- Rate limiting — detailed rate limiter docs
- KV Namespace — KV quick start
- Cloud Storage Binding — object storage bindings
- SQL Databases — SQL database quick start
- HTTP Handler — entrypoint contract
- Limits — timeout and payload constraints
- CLI Reference — full CLI command docs

## Related Documentation

- [Configuration](/docs/edge-compute/configuration) — full manifest reference
- [Environment variables](/docs/edge-compute/configuration/environment-variables) — container environment details
- [Secrets](/docs/edge-compute/configuration/secrets) — secret management
- [Telnyx API binding](/docs/edge-compute/telnyx-api) — `[telnyx]` block
- [KV quick start](/docs/edge-compute/kv/quick-start) — `[storage.kv.”] usage
- [Cloud Storage binding](/docs/cloud-storage/bindings) — `[storage.cloudstorage.`"] usage
- [SQL Databases](/docs/edge-compute/sqldb) — `[storage.sqldb.`"] usage
- [Stateful Actors configuration](/docs/edge-compute/stateful-actors/api-reference/configuration) — `actors` block
- [Rate limiting](/docs/edge-compute/rate-limiting) — `ratelimits` block
- [Custom domains](/docs/edge-compute/custom-domains) — custom domain setup
- [Private Ingress](/docs/edge-compute/private-ingress) — private network delivery
- [CI/CD](/docs/edge-compute/deploy) — pipeline deployment
- [Bindungs catalogue](/docs/edge-compute/runtime/bindings#catalogue) — all bindings overview
- [Limits](/docs/edge-compute/platform/limits) — timeouts and payload limits
