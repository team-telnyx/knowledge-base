---
title: Agent Socket Server, HTTP Server, and Mount
summary: The Telnyx Agent SDK exposes the server half of its socket protocol through
  AgentSocketServer, with AgentHttpServer as an HTTP-compatible encoder (SSE + RPC)
  over the same server, and mountAgents replacing hand-written routing so a single
  function can host many agents on a shared address shape.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/constructor
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/handleCall
- url: https://developers.telnyx.com/docs/agent-sdk/internals/socket/watcherCount
- url: https://developers.telnyx.com/docs/agent-sdk/internals/the-http-server
- url: https://developers.telnyx.com/docs/agent-sdk/internals/the-mount
- url: https://developers.telnyx.com/docs/agent-sdk/internals/the-socket-server
updated_at: 2026-12-15T16:36:51Z
---

# Agent Socket Server, HTTP Server, and Mount

*Part 2 of 2 — see also: [Part 1](agent-socket-server-http-server-and-mount--part-1.md)*

The Telnyx Agent SDK exposes the server half of its socket protocol through AgentSocketServer, with AgentHttpServer as an HTTP-compatible encoder (SSE + RPC) over the same server, and mountAgents replacing hand-written routing so a single function can host many agents on a shared address shape.

## Authorization: Two Gates

The mount's `authorize` does not replace the agent's own `authorize(token, req)` — it **composes** with it, and both run:

1. **At the edge, before any actor wakes** — `authorize(req, route)` sees the inbound request and what the mount resolved (`mount`, `name`, `actorId`, `transport`, and for RPC the `method`). Return a `Response` to reject (nothing is forwarded, no actor is woken), return headers to stamp identity onto the request, or return nothing to admit as-is. It runs identically on all three transports.
2. **Inside the agent** — the caller's credential rides through untouched (`?token=` or an `Authorization` header), so `Agent.authorize` resolves this connection's claims from it exactly as it would unmounted, and `onAttach` may still veto.

Stamp identity at the mount; decide grants in the agent:

```ts
fetch: mountAgents<Env>((env) => ({ conversation: env.CONVERSATION }), {
  authorize: async (req, { mount, name }) => {
    const user = await verify(req.headers.get("authorization"));
    if (!user) return new Response("unauthorized", { status: 401 });
    if (user.id !== name) return new Response("forbidden", { status: 403 });
    return { "x-desk-user": user.id }; // stamped — overwrites any caller header
  },
}),
```

A stamped header always wins: it overwrites a header of the same name the caller sent, so a client cannot forge an identity the agent trusts. Headers the mount does not stamp are forwarded as the caller sent them, so the agent trusts only what the mount stamps.

## Names

A routing name is what a caller writes in the address; an **actor id** is what the platform files an instance's state and timers under, and only ASCII letters, digits, `-`, `_`, and `.` are addressable. `mountAgents` runs every name it resolves through `encodeActorName`, so natural names (a phone number, an email, a composite key, a name with accents or emoji) reach a persistent instance without the caller thinking about encoding. The instance reads its actor id as `ctx.id`. The ceiling is on the id once URL-escaped — 225 ASCII characters — so over-long ids fail only after an eviction rather than on first use.

## Related Methods

The referenced methods `handleCall()` and `watcherCount` are part of the socket server's dispatch and subscription bookkeeping. The captured source pages for these items provided only headings with no further detail, so their signatures and behavior should be confirmed against the SDK source or the linked internal documentation.

## References

- [AgentSocketServer (Telnyx docs)](https://developers.telnyx.com/docs/agent-sdk/internals/the-socket-server)
- [AgentHttpServer (Telnyx docs)](https://developers.telnyx.com/docs/agent-sdk/internals/the-http-server)
- [mountAgents (Telnyx docs)](https://developers.telnyx.com/docs/agent-sdk/internals/the-mount)
- [new AgentSocketServer() constructor (Telnyx docs)](https://developers.telnyx.com/docs/agent-sdk/internals/socket/constructor)
