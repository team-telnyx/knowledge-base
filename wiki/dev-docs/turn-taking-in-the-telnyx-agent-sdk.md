---
title: Turn-Taking in the Telnyx Agent SDK
summary: How the Telnyx ACP managed agent dispatches harness tasks, records run outcomes
  in state, delivers replies through messaging or email channels with retry logic,
  and handles voice calls via STT/TTS turn engines.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/inside/turn-taking/delivery
- url: https://developers.telnyx.com/docs/agent-sdk/inside/turn-taking/run
- url: https://developers.telnyx.com/docs/agent-sdk/inside/turn-taking/voice-loop
updated_at: 2026-12-15T16:36:02Z
---

# Turn-Taking in the Telnyx Agent SDK

How the Telnyx ACP managed agent dispatches harness tasks, records run outcomes in state, delivers replies through messaging or email channels with retry logic, and handles voice calls via STT/TTS turn engines.

## Task Dispatch and Outcome Tracking

The harness's tasks arrive at `onTask` in `managed/agent.ts`, which hands them to the harness. Task names starting with `HARNESS_TASK_PREFIX` are dispatched; `DELIVERY_TASK` triggers the next reply attempt. Other tasks fall through to the runtime default.

```ts
async onTask(name, payload, info) {
  if (name === DELIVERY_TASK) { await this.retryDelivery(payload); return; }
  if (!name.startsWith(HARNESS_TASK_PREFIX)) { await super.onTask(name, payload, info); return; }
  const harness = await this.ready();
  const before = (await this.messages.last())?.seq ?? 0;
  const run = await harness.dispatch({ name, payload });
  await this.noteRun(run, before);
}
```

`messages.last()` returns the newest message's seq; since runs dispatch one at a time, everything past that seq belongs to this run. `getState()` returns already-noted runs so a redelivered task is not noted twice.

Inside `dispatch`, the model is called with the instructions and the message log, tools run subject to their approvals, and each assistant message is appended to the log as it lands. When `dispatch` returns, `noteRun` writes the outcome to state through `setState()`.

The outcome decides which keys are written:

- **Completed with a reply**: `lastReply`, `lastRunId`, and a `pendingDeliveries` entry under the run id when the message came in through a channel
- **Completed with nothing to say**: `lastRunId`, `failedRunId`, `lastError` set to EMPTY_REPLY
- **Failed**: `lastRunId`, `failedRunId`, `lastError` with the model's own message
- **Paused on an ask**: `awaitingApprovalRunId`

With memory on, a completed run's exchange is pushed to Agent Memory under the run's id.

## Delivery and Retry

A completed run's reply is delivered through the `deliver` method, which uses `this.env.TELNYX` (declared by the `[telnyx]` table in `telnyx.toml`). For messaging, it calls `telnyx.messages.send`; for email, it posts to the inbox's reply action. A `deliver` that throws never fails the run's task; the reply has a retry window of its own.

```ts
const DELIVERY_RETRY_SECONDS = [30, 60, 120, 300, 600, 1200, 1800];
```

- `retryableDelivery` is true for no answer, a 429, or a 5xx; any other 4xx is final at once
- Each try logs one line: `delivery: failed` with `retryInSeconds`, or `delivery: gave up`
- `deliveryErrors[run.id]` tracks `status`, `message`, `attempts`, `nextAt` while a try is due, `final` once given up; it is cleared when the reply goes out
- The `DELIVERY_TASK` fires through `schedule()` and arrives at `onTask`, which calls `retryDelivery` to find the pending delivery and call `sendPending` with the next attempt
- After the seventh wait the pending entry is dropped and `final` is set on its error

`noteRun` finds the `via` that `receiveVia` stored under the message's idempotency key, records the reply in `pendingDeliveries[run.id]`, and hands it to `sendPending`. State entries like `replyTo`, `pendingDeliveries`, `runStarts`, and `deliveredRuns` ensure a redelivered task continues its attempt count instead of starting a second chain. A reply to `invoke` or `chat` is never delivered anywhere since it had no channel; it is read from the state stream.

## Voice Calls

A call does not pass through `admit`. The `voice()` mixin from `@telnyx/edge-runtime/voice` runs STT and TTS, takes each end of turn from STT, and asks the class for a turn engine. By default that is the direct engine in `managed/direct-turn.ts`, which sends turns straight to the model with the conversation held in memory.

With `voice.harness` true, the harness itself is the engine. Each turn then runs the harness's model and tools as a direct turn, at the cost of a second or more before the first word. That harness leaves out every tool marked `ask`, since a call cannot wait for an approval.

`defineManagedVoiceAgent` in `managed/voice.ts` wraps the managed class with the voice mixin, adding hooks like `greeting`, `turnEngine`, `reply`, `turnEnded`, `callEnded`, and `warmCall`. The `reply` hook wraps the mixin's own reply in `withFiller` from `managed/filler.ts`. When the caller is confirmed done and `voice.filler.afterMs` pass without a word from the model, one short phrase is spoken as its own sentence and the reply follows. That phrase is spoken, never written, so it reaches neither the message log nor the caller's memory.

A reply the caller cuts short is still a turn. The direct engine remembers the caller's words and what was said of the reply before the cut, noting `[cut off by the caller]` after it, in its history and journal. Once playback reports what the caller heard, the entry is corrected. The next turn's context holds both, so an interrupted reply and the caller's follow-up line up.
