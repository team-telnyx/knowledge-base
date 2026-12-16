---
title: webSocket() Interface
summary: Documentation for the webSocket() interface provided by Telnyx, including
  the AgentSocketsNotEnabledError that may be raised when agent sockets are not enabled.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/interface/webSocket
updated_at: 2026-12-15T16:35:26Z
---

# webSocket() Interface

Documentation for the webSocket() interface provided by Telnyx, including the AgentSocketsNotEnabledError that may be raised when agent sockets are not enabled.

## Overview

The `webSocket()` interface is part of the Telnyx Agent SDK and is used to establish a WebSocket connection for real-time communication between an agent and the Telnyx platform. This interface enables bidirectional messaging over a persistent connection, allowing the agent to receive instructions and send responses to the Telnyx API.

## AgentSocketsNotEnabledError

When attempting to use the `webSocket()` interface, the SDK may raise an `AgentSocketsNotEnabledError`. This error indicates that the agent sockets feature is not enabled for the current account or configuration. To resolve this, ensure that agent socket functionality has been activated and properly configured within your Telnyx dashboard.

For detailed implementation guidance and configuration requirements, refer to the [official Telnyx documentation](https://developers.telnyx.com/docs/agent-sdk/interface/webSocket).
