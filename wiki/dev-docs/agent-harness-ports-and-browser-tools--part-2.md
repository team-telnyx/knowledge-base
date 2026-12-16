---
title: Agent Harness Ports and Browser Tools
summary: Reference for the Agent Harness ports (events, identity, messages, sql, state,
  tasks, version) built by the runtime adapter from the protected host members of
  the Agent class, plus the browserTools() suite for driving Agent Browser within
  a harness run.
sources:
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/events
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/identity
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/messages
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/sql
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/state
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/tasks
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/ports/version
- url: https://developers.telnyx.com/docs/agent-sdk/harness-sdk/tools/browser
updated_at: 2026-12-15T16:34:35Z
---

# Agent Harness Ports and Browser Tools

*Part 2 of 2 — see also: [Part 1](agent-harness-ports-and-browser-tools--part-1.md)*

Reference for the Agent Harness ports (events, identity, messages, sql, state, tasks, version) built by the runtime adapter from the protected host members of the Agent class, plus the browserTools() suite for driving Agent Browser within a harness run.

## Browser Tools

`browserTools()` is exported from `@telnyx/agent-harness/tools` from 0.1.0-beta.3. The tools call [Agent Browser](/docs/agent-browser) through `transport`, the Telnyx API client; in a deployed function that is the `TELNYX` binding.

```ts
import { createHarness } from "@telnyx/agent-harness";
import { browserTools } from "@telnyx/agent-harness/tools";

const harness = createHarness({
  ports,
  model,
  limits: { steps: 8 },
  tools: { ...browserTools({ transport: env.TELNYX }) },
});
```

### Tool Effects

| Tool | Effect |
|---|---|
| `browser_open` | Opens a URL and returns the page. Opening the URL the session is on reads the page again without reloading it. |
| `browser_click` | Clicks an element by its ref and returns the resulting page. |
| `browser_fill` | Types a value into an input by its ref, replacing its content. The value is never logged. |
| `browser_select` | Chooses an option of a dropdown by its ref, by the option's value or label. |
| `browser_press` | Presses one of [`BROWSER_KEYS`](#browser_keys). `Enter` submits the focused form. |
| `browser_scroll` | Scrolls by `dy` pixels, from -5000 to 5000, and returns what is in view. |
| `browser_screenshot` | Takes a screenshot and returns its `artifactId`, `downloadUrl`, `contentType` and `bytes`. The model does not see the image. |

A page is a [`BrowserPage`](#browserpage): the URL, the title, the element refs (e.g. `e13: link "Learn more"`) and the text tree, cut at 20,000 characters and 300 refs. A stale observation is refreshed once. A ref that is gone is answered with the page read again. A failure, such as a link to another site or a site that refuses to load, comes back to the model as text, not as a failed run.

### Sessions

- **Per run.** Each durable run holds at most one [session](/docs/agent-browser/sessions), keyed by the run's id. The tools learn the run from the harness; the host wires nothing. A run paused for approval keeps its session until it ends.
- **Per site.** The session's domain policy is the host of the first URL the model opens and its subdomains, plus the bare host when the URL starts with `www.` (see [`siteDomains()`](#sitedomains)). Opening another site closes the session and opens one for that site. `browser_open` waits up to 45 seconds for a new session to be ready.
- **Cleanup.** The session is closed when the run ends: completed, failed or canceled. The harness operation that ended the run waits for the close for at most 10 seconds, the harness's run-end timeout. If the API does not answer within it, the operation returns with the session possibly live, and the session's idle timeout (`idleTimeoutS`) or lifetime (`lifetimeS`) ends it.
- **Reopen.** A session the platform ended is reopened once per run.
- **Without a run.** Under a plain [`turn()`](/docs/agent-sdk/harness-sdk/harness/turn) the tools share one session, which only its idle timeout closes.
- **Budget.** A run takes at most `actions` browser actions, 40 by default.

### Options and Limits

The relevant option and constant types include `BrowserToolsOptions`, `BrowserTransport`, `BrowserPage`, `BrowserObservation`, `browserToolNames()`, `BROWSER_TOOL_NAMES`, `BrowserToolName`, `BROWSER_KEYS`, `siteDomains()`, `trimPage()`, `DEFAULT_BROWSER_ACTIONS`, `BROWSER_LIFETIME_DEFAULT_S`, `BROWSER_IDLE_TIMEOUT_DEFAULT_S`, `BROWSER_TREE_MAX_CHARS`, and `BROWSER_MAX_REFS`.
