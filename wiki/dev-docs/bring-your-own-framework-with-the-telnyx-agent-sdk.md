---
title: Bring Your Own Framework with the Telnyx Agent SDK
summary: Guidance for plugging a custom framework, a hand-written model loop, or the
  Telnyx Agent Harness into a Conversation class, covering receive/queue turn taking,
  the Messages log history shapes, channel entry via receiveVia, and RPC authorization.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/examples/bring-your-own-framework
updated_at: 2026-12-15T16:34:13Z
---

# Bring Your Own Framework with the Telnyx Agent SDK

Guidance for plugging a custom framework, a hand-written model loop, or the Telnyx Agent Harness into a Conversation class, covering receive/queue turn taking, the Messages log history shapes, channel entry via receiveVia, and RPC authorization.

## Write the Glue

The `Conversation` class extends `Agent<Env>` and owns the conversation state. Turn taking lives in `process`, which produces each reply. `receive` records the inbound message and `queue` schedules the work so it runs with retries and survives restarts.

```ts
import { Agent, type Env } from "@telnyx/edge-runtime";

export class Conversation extends Agent<Env> {
  async receive(text: string): Promise<void> {
    await this.messages.add("user", text);
    await this.queue("process");
  }

  async process(): Promise<void> {
    const history = await this.messages.toOpenAI();
    const reply = await takeTurn(history);
    await this.messages.add("assistant", reply);
  }
}
```

- `receive` records the message in the Messages log and returns within the 30-second inbound call budget.
- Queue runs `process` as a task, which has retries on failure and survives restarts.
- `process` reads the history in the shape the turn taking expects and records the reply so the next turn sees it.

`takeTurn` is the slot. The log exposes history in three shapes for it: `toOpenAI()`, `toAnthropic()`, and `toLangChain()`.

## Write the Loop by Hand

The smallest turn taking is one model call. The Telnyx inference endpoint is reached through the `TELNYX` binding on Env with the account credential, so the loop holds no key.

```ts
import { Agent, type Env } from "@telnyx/edge-runtime";
import type Telnyx from "telnyx";

type ChatResponse = { choices: Array<{ message: { content: string } }> };

export class Conversation extends Agent<Env & { TELNYX: Telnyx }> {
  async process(): Promise<void> {
    const history = await this.messages.toOpenAI();
    const res = (await this.env.TELNYX.ai.openai.chat.createCompletion({
      model: "zai-org/GLM-5.3-Flash",
      messages: [{ role: "system", content: "Answer in one or two sentences." }, ...history] as never,
    })) as ChatResponse;
    await this.messages.add("assistant", res.choices[0].message.content);
  }
}
```

`Env` types no bindings, so the class adds `TELNYX`, and the history and response are cast, as `managed/model.ts` does. A loop with tools calls the model again after each tool result, recording each call and result with `append()`, and `toOpenAI()` returns them on the next read.

## Plug In a Framework

A framework takes the same `process` slot. LangGraph reads `toLangChain()` history as is.

```bash
npm install @langchain/openai @langchain/langgraph @langchain/core zod
```

```ts
import { Agent, type Env } from "@telnyx/edge-runtime";
import { ChatOpenAI } from "@langchain/openai";
import { createReactAgent } from "@langchain/langgraph/prebuilt";
import { tool } from "@langchain/core/tools";
import { z } from "zod";

const lookupOrder = tool(
  async ({ orderId }) => JSON.stringify({ orderId, status: "shipped" }),
  { name: "lookup_order", description: "Look up an order by its id.", schema: z.object({ orderId: z.string() }) },
);

const graph = createReactAgent({
  llm: new ChatOpenAI({
    model: "zai-org/GLM-5.3-Flash",
    apiKey: process.env.TELNYX_API_KEY,
    configuration: { baseURL: "https://api.telnyx.com/v2/ai/openai" },
  }),
  tools: [lookupOrder],
});

export class Conversation extends Agent<Env> {
  async process(): Promise<void> {
    const history = await this.messages.toLangChain();
    const out = await graph.invoke({
      messages: [{ role: "system", content: "Answer in one or two sentences." }, ...history],
    });
    await this.messages.add("assistant", String(out.messages.at(-1)?.content ?? ""));
  }
}
```

- A framework makes its own HTTP calls, so it authenticates like any client. Its key reaches the class as an environment variable.
- Only the final reply reaches the Messages log; tool calls inside the run stay with the framework, and `append()` records them when a later turn needs them.

## Channel Entry and RPC Wiring

Under the `deploy` entry, a text or email reaches the class's `receiveVia(text, from, key, via)`, so a class wired to channels implements `receiveVia`, while `receive` is the RPC door. A client reaches it once `receive` is marked with RPC and Authorize grants the client the `rpc` claim.

## Agent Harness SDK

The Agent Harness SDK is Telnyx's own turn taking and takes the same slot as a framework. Create Harness builds it inside the class.

Full reference: [Bring Your Own Framework](https://developers.telnyx.com/docs/agent-sdk/examples/bring-your-own-framework).
