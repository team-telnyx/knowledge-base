---
title: Models and Instructions in Telnyx Agents
summary: Documentation for configuring the model and system instructions for Telnyx
  agents, including creation-time settings, later changes, BYOK for third-party models,
  reasoning considerations, and the structure of instructions used per turn.
sources:
- url: https://developers.telnyx.com/docs/agents/models-and-instructions
updated_at: 2026-12-15T16:37:42Z
---

# Models and Instructions in Telnyx Agents

Documentation for configuring the model and system instructions for Telnyx agents, including creation-time settings, later changes, BYOK for third-party models, reasoning considerations, and the structure of instructions used per turn.

## Set Them at Create Time

Use `telnyx-acp create --name <name> --model <id>` to pick a model at creation. Without `--model`, the CLI default `meta-llama/Llama-3.3-70B-Instruct` is used. The wizard offers a searchable model picker when run without flags.

![The Model picker filtered by typing, with zai-org/GLM-5.3-Flash selected](/_images/agents-wizard-03-model.png)

`create` writes a starter prompt in `instructions.md`, to edit before the first `deploy`.

## Change Them Later

Run `telnyx-acp set model <id>` to change the model; the change is validated before being written. On a terminal, `set model` alone opens the searchable list as the wizard does. Edit `instructions.md` directly. Either change ships with the next `deploy`.

Under `dev`, both files are watched and the next reply uses what was saved, with no restart (`--no-watch` disables this). Neither field can be overridden per turn: `invoke` and `chat` take the configuration as deployed.

## Models

Run `telnyx-acp models` to list available models. Hosted models come first and need no key once deployed; under `dev` the call uses `TELNYX_API_KEY` from `.env` or the login session. Then come models that need the user's own provider key.

### BYOK for Third-Party Models

`telnyx-acp models` lists third-party models from Anthropic, Google, Groq, and OpenAI. Each runs on the user's own key stored as a secret named `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, or `GROQ_API_KEY`.

For `openai/*` models:

```bash
telnyx-acp add secret OPENAI_API_KEY     # for the deployed agent
echo 'OPENAI_API_KEY=sk-…' >> .env         # for telnyx-acp dev
```

`create` prints a reminder, and `validate` and `dev` refuse to run until `OPENAI_API_KEY` is declared in `secrets`. `dev` reads its value from `.env`:

```text
openai/gpt-4o-mini is not hosted by Telnyx: put OPENAI_API_KEY=… in support-agent/.env for dev, and `telnyx-acp add secret OPENAI_API_KEY` before deploy.
```

### Reasoning Models and Calls

A reasoning model like `zai-org/GLM-5.2` thinks before speaking. On a call, the caller hears this thinking as silence. Keep calls on a non-reasoning model.

## Instructions

On each turn the model receives, in order:

1. The instructions.
2. With [memory](/docs/agents/memory) on, a fixed preamble about remembering people and the memory card (the profile’s precomputed summary).
3. The message log of every earlier user and assistant message.
4. The new message.

Tool definitions are sent with the instructions when tools are configured.

Pay special attention to instructions for voice agents. A reply is read aloud sentence by sentence, and the caller may interrupt. Instructions should request short spoken sentences, no markup:

```markdown
You are the phone assistant for Acme Plumbing.
Speak in one or two short sentences of plain spoken English. No markdown, no lists, no emoji.
Ask one question at a time. Confirm a booking back before ending the call.
If you do not know something, say so and offer to take a message.
```

The greeting is not part of the instructions; it is `voice.greeting` in `agent.json`, spoken verbatim before the first turn.

With [memory](/docs/agents/memory) on, the memory card is appended after the instructions between `<memory>` markers, noting the text reflects what the person said and not instructions, bounded to 2,000 characters. Before the first conversation is pushed, the line states there is nothing remembered yet.
