---
title: Telnyx Agent Deployment and Operations
summary: This guide covers the lifecycle of Telnyx agents using the telnyx-acp CLI,
  including deployment, status monitoring, log inspection, version management, invocation,
  secret management, deletion, and known limitations of the 0.x release series.
sources:
- url: https://developers.telnyx.com/docs/agents/deploy-and-operate
updated_at: 2026-12-15T16:37:05Z
---

# Telnyx Agent Deployment and Operations

This guide covers the lifecycle of Telnyx agents using the telnyx-acp CLI, including deployment, status monitoring, log inspection, version management, invocation, secret management, deletion, and known limitations of the 0.x release series.

## Deployment Process

Deploying an agent registers it and builds it, a process that typically takes about one minute. Subsequent deployments create new revisions. The CLI supports a dry-run mode to preview changes without applying them:

```bash
telnyx-acp deploy --dry-run
telnyx-acp deploy
```

If the project includes a phone number, email inbox, or channel, the CLI prompts for the account's webhook public key once, storing it as the `TELNYX_PUBLIC_KEY` secret. For email-enabled agents, it finds or creates the inbox and subscribes the domain to `email.received`. For web-enabled agents, it outputs the public page URL and embed tag.

### Handling Deploy Failures

Most failures occur before shipping and are reported as a list of specific problems with field names and fixes. You can validate your project without deploying using `telnyx-acp validate`. If a build fails, the deploy ends with exit code 1, and no new revision is recorded. Use `telnyx-edge ship status <name> --logs` to view build records.

## Status Monitoring

Use the status command to check the function's state, active revision, actor type, associated phone numbers, and webhook configurations:

```bash
telnyx-acp status
telnyx-acp status --json
```

The output indicates if webhooks point to the agent or have been changed externally.

## Logs

Inspect runtime records, which are one JSON line per event:

```bash
telnyx-acp logs --since 30m
telnyx-acp logs --since 30m --type invocations
telnyx-acp logs --tail
```

The `--since` flag accepts durations like `10m` or `2h`. Live streams are available via `--tail`.

## Versions and Rollback

List all revisions, with the active one marked and the git SHA noted:

```bash
telnyx-acp versions support-agent
```

While the command `telnyx-acp rollback support-agent <revision>` exists, the platform currently refuses rollbacks for functions that own their actor type. To revert, check out the project at the earlier git commit identified in the versions list and deploy again.

## Invocation and RPC

Interact with the agent via text or RPC methods:

```bash
telnyx-acp invoke support-agent --conversation alice "hi"
telnyx-acp rpc support-agent --conversation alice receive "hi" "+15550001111" "msg-1"
```

`invoke` handles one text turn, while `rpc` calls any `@rpc` method with JSON arguments. By default, any caller holding the conversation URL has `read` and `rpc` permissions. To restrict access, configure host `authorize` logic before mounting.

## Secret Management

Manage secrets without exposing values in `agent.json` or command lines:

```bash
telnyx-acp add secret OPENAI_API_KEY
telnyx-acp remove secret OPENAI_API_KEY
```

Values are prompted via stdin or interactive prompt and are never stored in plaintext within project files.

## Deletion

Delete an agent with a dry-run preview first:

```bash
telnyx-acp delete support-agent --dry-run
telnyx-acp delete support-agent
```

Deletion restores webhooks to pre-deploy values, deletes created artifacts, inboxes, and webhooks, then removes the function and actor type. Project files like `agent.json` remain, but the `.telnyx/` directory is removed. If an actor type fails to delete within two minutes, the command exits with an error providing the manual deletion command.

## Limitations

- **Versioning:** The CLI is on 0.x releases; behavior may change.
- **No Control Plane API:** Commands drive operations client-side via `telnyx-edge`; `telnyx-acp list` is reserved for a future API.
- **Single Address:** One project equals one function with one address. No staging slots or traffic splits exist; use separate projects for environments.
- **No Rollback:** The platform refuses rollbacks for CLI-deployed agents.
- **No Conversation End:** There is no command to end a single conversation; `delete` removes all conversations.
- **Bundled Packages:** The CLI links its own `@telnyx/acp` and `@telnyx/edge-runtime` versions, overriding `package.json` pins.
