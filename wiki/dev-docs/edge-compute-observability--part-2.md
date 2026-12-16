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

*Part 2 of 2 — see also: [Part 1](edge-compute-observability--part-1.md)*

Edge Compute provides visibility into function execution through runtime logs, invocation logs, metrics, deployment history, ship status, health checks, and log export — accessible via the telnyx-edge CLI or the Edge Compute API.

## Health checks

A function health check is implemented by your application, not by the Edge Compute control-plane API. The scaffolded TypeScript and JavaScript entrypoints answer `/health` before other routing:

```ts
if (req.url === '/health' || req.url?.startsWith('/health/')) {
  res.writeHead(200);
  res.end();
  return;
}
```

Keep this route dependency-free — no KV reads and no outbound calls — so an external checker can distinguish "function down" from "dependency down". In Go and Python, add an equivalent route yourself.

HTTP is the function trigger, so probing is external by design. Point an uptime monitor or scheduled job at your deployed function's health URL:

```text
https://<function-hostname>/health
```

`/health` is a recommended function-owned route and is not part of the Observability REST API.

## API reference

All endpoints are under `/v2/compute/funcs/{id}` and require a valid Telnyx API key in the `Authorization` header. `{id}` is the function id.

| Endpoint | Description |
| --- | --- |
| `GET /logs` | Function logs; `type` query param selects `runtime` (default) or `invocations`. Supports `start_time`, `end_time` (RFC 3339), and `limit`. |
| `GET /metric_aggregates` | Aggregate request, latency, CPU, memory, and resource-limit metrics. Requires `start_time` and `end_time`; supports edge-site and namespace filters and standard page parameters. |
| `GET /revisions` | Ship/deployment history newest first. Each entry describes that ship's build and deployment state. Failed ships include failure stage and reason; a build that failed before producing an image has no rollback revision id. |
| `GET /ship_inspection` | Latest ship outcome, classified by stage: `none` (success), `pending` (still in progress), or `build`/`deploy`/`platform`/`pre_build`/`security_review` (failure). Includes a customer-facing reason; a failure can also include a platform-provided snippet when available. `ship_inspection` is the customer-facing, stage-neutral name for this operation. |
