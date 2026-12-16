---
title: Telnyx Agent Control Plane Limitations
summary: Lists current constraints and unimplemented features of the Telnyx Agent
  Control Plane across releases, control plane, environments, conversations, packages,
  speech, TeXML, approvals, tools, MCP, and upcoming capabilities. Each entry links
  to its source documentation.
sources:
- url: https://developers.telnyx.com/docs/agents/limitations
updated_at: 2026-12-15T16:37:02Z
---

# Telnyx Agent Control Plane Limitations

Lists current constraints and unimplemented features of the Telnyx Agent Control Plane across releases, control plane, environments, conversations, packages, speech, TeXML, approvals, tools, MCP, and upcoming capabilities. Each entry links to its source documentation.

## Release and Versioning

`@telnyx/acp` is on a 0.x version, and a release can change documented behavior. The package may break or alter documented behavior between releases. [Deploy and Operate](https://developers.telnyx.com/docs/agents/deploy-and-operate#limitations)

## Control Plane

There is no control plane API yet, so `telnyx-acp list` is not available. Manage agents through the CLI or UI until an API is provided. [Deploy and Operate](https://developers.telnyx.com/docs/agents/deploy-and-operate#limitations)

## Environments

One project maps to one address, with no staging slot or traffic split capability. Promote changes by redeploying rather than splitting traffic. [Deploy and Operate](https://developers.telnyx.com/docs/agents/deploy-and-operate#limitations)

## Rollback

Rollback is refused for agents the CLI deploys. Re-deploy a prior build manually if you need to revert. [Deploy and Operate](https://developers.telnyx.com/docs/agents/deploy-and-operate#limitations)

## Conversations

One conversation cannot be ended on its own. Conversations terminate through the normal lifecycle rather than an explicit end action. [Deploy and Operate](https://developers.telnyx.com/docs/agents/deploy-and-operate#limitations)

## Packages

`deploy` bundles the CLI's own managed packages, regardless of what an exported project pins. Locally pinned versions may not match what actually deploys. [Deploy and Operate](https://developers.telnyx.com/docs/agents/deploy-and-operate#limitations)

## Speech

STT runs with its default language and model. TTS has no language or model setting; the voice, `Telnyx.<model>.<voice>`, determines both language and model. [Voice](https://developers.telnyx.com/docs/agents/voice#limitations)

## TeXML

`texml_application` channels answer with HTTP 501 Not Implemented. Use native voice channels instead. [Voice](https://developers.telnyx.com/docs/agents/voice#limitations)

## Approvals

A tool marked `ask` pauses a run under `dev` and on a deployed agent alike. Resolve the paused deployed run with the `rpc` `approve`/`deny` calls within 15 minutes of the pause. Expiry is enforced lazily: a mutating `approve` past expiry fails with `HARNESS_APPROVAL_EXPIRED`. [Tools](https://developers.telnyx.com/docs/agents/tools#approvals)

## Tools on Calls

Tools on a call require `voice.harness`, and a tool marked `ask` stays off calls. Approval-gated tools are unavailable while an agent is on a voice call. [Tools](https://developers.telnyx.com/docs/agents/tools#limits)

## MCP

Only remote servers over Streamable HTTP are supported, with a bearer token or API-key header, and only the server's tools are exposed. Local transports and other MCP primitives are not yet supported. [MCP Servers](https://developers.telnyx.com/docs/agents/tools/mcp-servers)

## On the Roadmap

Sandbox and File System tools are not available yet and are planned for a future release. [Tools](https://developers.telnyx.com/docs/agents/tools#on-the-roadmap)
