---
title: Telnyx AI Assistant Capabilities and Integrations
summary: Telnyx AI Assistants support multiple conversation channels and advanced
  features including vision for live camera and screen sharing, text-only web chat,
  browser-based WebRTC connections, structured call transfers with voicemail detection
  and warm acceptance, and programmable conversation workflows. This guide summarizes
  configuration, key options, and integration paths for each capability, with links
  to source documentation for exhaustive details.
sources:
- url: https://developers.telnyx.com/docs/inference/ai-assistants/vision
- url: https://developers.telnyx.com/docs/inference/ai-assistants/voicemail-detection-on-transfer
- url: https://developers.telnyx.com/docs/inference/ai-assistants/warm-transfer-acceptance
- url: https://developers.telnyx.com/docs/inference/ai-assistants/web-chat
- url: https://developers.telnyx.com/docs/inference/ai-assistants/webrtc-conversations
- url: https://developers.telnyx.com/docs/inference/ai-assistants/workflows
updated_at: 2026-12-15T16:08:01Z
---

# Telnyx AI Assistant Capabilities and Integrations

*Part 5 of 6 — see also: [Part 1](telnyx-ai-assistant-capabilities-and-integrations--part-1.md), [Part 2](telnyx-ai-assistant-capabilities-and-integrations--part-2.md), [Part 3](telnyx-ai-assistant-capabilities-and-integrations--part-3.md), [Part 4](telnyx-ai-assistant-capabilities-and-integrations--part-4.md), [Part 6](telnyx-ai-assistant-capabilities-and-integrations--part-6.md)*

Telnyx AI Assistants support multiple conversation channels and advanced features including vision for live camera and screen sharing, text-only web chat, browser-based WebRTC connections, structured call transfers with voicemail detection and warm acceptance, and programmable conversation workflows. This guide summarizes configuration, key options, and integration paths for each capability, with links to source documentation for exhaustive details.

## Conversation Workflows

Conversation workflows turn a single AI Assistant into a guided, multi-step experience. Design a directed graph of conversation steps, define transitions between them, and tune behavior at each step. Use workflows for structured journeys: intake, qualification, booking, verification, escalation, or support triage. A single prompt handles open-ended conversation; workflows excel at structured journeys.

### Building blocks

A workflow is a directed graph stored on the assistant as `conversation_flow`, with two main building blocks:

- **Nodes** — conversation steps:
  - **Prompt node** (default): LLM-driven with its own label, instructions, instruction mode, and optional model, voice, and transcription overrides.
  - **Speak node**: Deterministic — plays a fixed scripted message verbatim, no model turn. Supports `{{variable}}` placeholders.
  - **Tool node**: Deterministic — always runs a single shared (org-level) tool; the model does not decide whether to call it, only fills arguments.

- **Edges** — transitions with conditions:
  - **LLM**: Natural-language decision by the model.
  - **variable comparison**: Deterministic check of a dynamic variable.
  - **default**: Fallback when no condition matches.

When a conversation starts, Telnyx begins at the workflow's start node and evaluates edge conditions to route. Variable-comparison edges are decided by Telnyx; LLM-condition edges are decided by the assistant's model. Speak and tool nodes advance automatically once their step completes.

### Node configuration

Each node controls three key behaviors:

- **Instruction mode**: `append` (keeps base behavior + step guidance, usually safest) or `replace` (only node instructions for this step).
- **Tool availability**: Inherited tools (every assistant tool, each with a per-node toggle) and node-specific tools (added for this node only). Scoping tools per node is one of the most effective ways to make each step reliable.
- **Overrides**: Model, voice, and transcription can be overridden per node.

Model overrides let one step use a faster or stronger model. Voice overrides change the feel per stage (e.g., brand voice for greeting, calmer voice for sensitive flows). Transcription overrides adjust speech-to-text behavior — note that `settings` is replaced as a whole (not merged), and `keyterm` lists are replaced, not extended.

### Edge evaluation order

When a node has several outgoing edges, order matters differently by condition type:

- Variable-comparison edges are evaluated by Telnyx in declaration order; the first true match wins — remaining edges are not considered even if they'd also match.
- The default edge is always considered last, regardless of position, so it only fires when no conditioned edge matches.
- Among LLM-condition edges: on calls they are offered as transition tools (`transition__<edge_id>`) in declaration order, but the model picks which one; on chat channels, all LLM edges are evaluated in a single post-reply model call and the first true verdict in declaration order wins.
- Variable comparisons take precedence over LLM edges on calls — a matching comparison routes before the model is offered transition tools.

### LLM conditions

On calls, LLM-condition edges fire through a tool call in the same turn that produces the reply — the edge's prompt becomes a tool description and the transition fires only when the model selects it. This means instructions that forbid tool calls (e.g., "do not use the transfer tool") also block workflow routing. Keep call instructions permissive of routing tools, or direct them explicitly (e.g., "when the caller asks to be transferred, call the transition tool").

On chat channels, the reply is produced first, then every LLM edge is evaluated in a separate model call judging only the prompt against recent history. Because that call doesn't use assistant instructions, forbidding tool calls in instructions doesn't stop chat LLM edges.

### Variable comparison conditions

Use variable comparisons for deterministic routing. They can reference system variables and custom dynamic variables, for example:

- `telnyx_conversation_channel == "phone_call"`
- `customer_tier == "enterprise"`
- `telnyx_conversation_duration_secs >= 300`
- `telnyx_shaken_stir_attestation != "a"`
- `telnyx_last_tool_status_code == "200"` (voice, string) or `== 200` (chat, number)

The tool node's HTTP status code is written to `telnyx_last_tool_status_code`, so a variable-comparison edge can route on success (200) or failure.

### Default conditions

Required on speak and tool nodes:

- Speak nodes must have **exactly one** outgoing default edge (they advance after delivering their message).
- Tool nodes with outgoing edges must have **exactly one** default edge. Tool nodes with no outgoing edges are valid terminal steps (flow ends after the tool runs).
- Default conditions are only valid on edges leaving speak or tool nodes — not prompt nodes.

### Creating workflows

Use the [Portal](https://portal.telnyx.com/#/ai/assistants) → **Workflow** tab or the [Assistants API](https://developers.telnyx.com/api-reference/assistants/create-an-assistant). In the Portal: enable workflows, add nodes, connect with edges, configure conditions, and save. The canvas supports pan, zoom, and drag. For assistants using legacy handoff, remove the legacy flow before building a new workflow. API updates treat `conversation_flow` atomically: omitting it leaves the workflow unchanged; `null` clears it.

### Routing to another assistant

An edge can target another assistant instead of a node, enabling specialist handoffs: a sales assistant routing qualified technical questions to a solutions assistant, a front-desk assistant routing billing questions to a billing assistant, or a general support assistant routing high-risk cases to a compliance assistant.

### Tool nodes in detail

A tool node uses `"type": "tool"` and references a shared tool by `shared_tool_id`. When reached, the tool always runs. On calls, arguments are model-generated (the node's tool is the only tool offered and the model is required to call it). On chat channels, arguments come from matching dynamic variables. A tool node can carry an optional `message` delivered verbatim before the tool runs, supporting `{{variable}}` placeholders. See the [source](https://developers.telnyx.com/docs/inference/ai-assistants/workflows#tool-nodes-in-the-api) for the full API JSON example.

Some tool types have fixed behavior: a **hangup** tool node ends the call (no outgoing edges); a **transfer** tool node hands off (at most one outgoing default edge, used only if the transfer fails).

### Testing and debugging

Test with realistic conversations exercising each route. Review transcripts for expected paths and workflow node labels. Check dynamic variables and webhook behavior for routing failures. If an LLM edge doesn't fire on calls, check instructions for tool-call prohibitions. If a variable comparison didn't route, check the variable values and webhook behavior.

### Best practices

- **Keep nodes focused** on one clear job; split multi-task nodes.
- **Scope tools per node**: configure all tools on the assistant, then disable irrelevant ones per node.
- **Prefer append mode** to preserve global rules, brand voice, and business constraints.
- **Write clear edge conditions**: avoid vague prompts like `billing`; prefer explicit criteria.
- **Don't forbid routing tools** in call instructions.

- **Use variable comparisons** for structured data decisions.
- **Avoid too many paths** from one node — use intermediate triage nodes for complex branching.
- **Test every path** before production: happy path, fallback, escalation, and negative cases.

### Example workflow patterns

**Front desk receptionist**: Start at Greeting & Identify Intent → Answer FAQ for hours/location queries, Transfer Call for person/department requests.

**Appointment booking**: Collect request → Collect availability → Confirm details → Final confirmation, using variable comparisons for deterministic gates and LLM conditions for soft gates like verbal confirmation.

**Escalation after timeout**: Troubleshooting → Continue when issue unresolved, Route to specialist when `telnyx_conversation_duration_secs >= 300`.

**Multi-assistant specialization**: Main support assistant routes to Billing, Technical Support, or Sales assistants via assistant-targeting edges.
