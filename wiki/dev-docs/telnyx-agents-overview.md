---
title: Telnyx Agents Overview
summary: Telnyx supports building conversational agents with either a declarative
  configuration approach managed by Telnyx or a code-driven approach implemented as
  a TypeScript class using the Agent SDK, with both methods sharing common control
  plane APIs.
sources:
- url: https://developers.telnyx.com/docs/agents
updated_at: 2026-12-15T16:36:21Z
---

# Telnyx Agents Overview

Telnyx supports building conversational agents with either a declarative configuration approach managed by Telnyx or a code-driven approach implemented as a TypeScript class using the Agent SDK, with both methods sharing common control plane APIs.

## Building Agents

There are two approaches to building agents, differing in who sets up the harness and implements turn taking.

### Way 1: Declarative Configuration

Telnyx handles the harness and turn-taking logic. The user configures and deploys the agent using the `telnyx-acp` CLI without writing code.

### Way 2: Code Implementation

The user implements turn-taking in code as a TypeScript class on the [Agent SDK](/docs/agent-sdk), deployed with `telnyx-acp`. There are [three ways to implement an agent in code](/docs/agent-sdk#three-ways-to-implement-an-agent-in-code), ranging from extending the managed harness to building from the runtime layer.

See [Limitations](/docs/agents/limitations) for what the current release does not support yet.

Regardless of how agents are built, they share a common set of control plane APIs and their provenance is indistinguishable to the runtime platform.
