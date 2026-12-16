---
title: 'Agent Contract: Addresses, Transports, and Entry Points'
summary: A deployed agent exposes a single address, transport selection by request
  shape, and entry points inherited from Edge Compute's StatefulActor, governed by
  two authorization gates and a shared alarm-driven task scheduler.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/contract/address-and-transports
- url: https://developers.telnyx.com/docs/agent-sdk/contract/entry-points
updated_at: 2026-12-15T16:33:25Z
---

# Agent Contract: Addresses, Transports, and Entry Points

*Part 2 of 2 — see also: [Part 1](agent-contract-addresses-transports-and-entry-points--part-1.md)*

A deployed agent exposes a single address, transport selection by request shape, and entry points inherited from Edge Compute's StatefulActor, governed by two authorization gates and a shared alarm-driven task scheduler.

## The Alarm Entry

The instance has one alarm. The task scheduler sets it through `ctx.storage`, to the earliest due task:

```ts
// agent/tasks.ts
async rearm(_now) {
  const due = await taskEarliestDue(this.storage);
  if (due === undefined) {
    await this.storage.deleteAlarm();
    return;
  }
  await this.storage.setAlarm(due);
}
```

- [`ctx.storage.setAlarm`](/docs/edge-compute/stateful-actors/alarms) receives the earliest due time, in milliseconds since the epoch. Setting it again replaces the previous time, so every task shares the one alarm.
- [`ctx.storage.deleteAlarm`](/docs/edge-compute/stateful-actors/alarms) clears the alarm when no task is pending.

When the alarm fires, the class's `alarm` drains every due task and re-arms:

```ts
// agent/agent.ts
async alarm(_info) {
  const dispatch = (task) => this._dispatch(task);
  // …
  for (;;) {
    const now = this.now();
    const earliest = await taskEarliestDue(this.ctx.storage);
    if (earliest === undefined || earliest > now)
      break;
    // …
    await this._tasks.runDue(now, dispatch);
  }
  // …
  await this._tasks.rearm(this.now());
}
```

- [`alarm(info)`](/docs/edge-compute/stateful-actors/api-reference/base#alarm-alarminfo) is the entry the platform calls when the alarm fires. Every task the drain dispatches runs inside it, under the alarm's [time budget](/docs/edge-compute/stateful-actors/alarms#limits).
