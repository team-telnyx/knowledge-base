---
title: Telnyx ACP CLI Command Reference
summary: Reference for the telnyx-acp CLI verbs that inspect agent state, send messages,
  manage tools, trace conversations, configure agent.json, and run standalone utilities.
  Covers status, versions, text, tools, traces, unset, and the numbers, models, login,
  validate, and update utilities.
sources:
- url: https://developers.telnyx.com/docs/agents/cli/status
- url: https://developers.telnyx.com/docs/agents/cli/text
- url: https://developers.telnyx.com/docs/agents/cli/tools
- url: https://developers.telnyx.com/docs/agents/cli/traces
- url: https://developers.telnyx.com/docs/agents/cli/unset
- url: https://developers.telnyx.com/docs/agents/cli/utilities
- url: https://developers.telnyx.com/docs/agents/cli/versions
updated_at: 2026-12-15T16:36:55Z
---

# Telnyx ACP CLI Command Reference

*Part 2 of 2 — see also: [Part 1](telnyx-acp-cli-command-reference--part-1.md)*

Reference for the telnyx-acp CLI verbs that inspect agent state, send messages, manage tools, trace conversations, configure agent.json, and run standalone utilities. Covers status, versions, text, tools, traces, unset, and the numbers, models, login, validate, and update utilities.

## Configuration

### unset

`telnyx-acp unset <path>` removes one field of `agent.json`, back to its default, with the same validation as set. A block left empty is removed with it, and a field that was not set changes nothing. The next `deploy` ships the change, and a running `dev` reloads it, except the `web` fields, which the page reads as `dev` starts.

## Standalone Utilities

Five verbs that stand on their own:

### numbers

Lists the phone numbers in the account and what each is attached to, which is where `add phone` and `text --from` pick from.

### models

Lists the inference models the account can use — hosted ones first, then ones that need the user's own key as a secret. create --model, set model, and the wizard take any of them.

### login

Signs in once, through `telnyx-edge`, and every other verb reuses the session. A script can set `TELNYX_API_KEY` in the environment instead. The access token lives under an hour; when a verb finds it expired or within a minute of it, the CLI renews it from the refresh token and writes the new tokens back where `telnyx-edge` keeps them, so no verb — `dev` included — sends you to `login` every hour. A renewal the platform refuses (e.g., a revoked refresh token) ends the verb with exit 4, "Your session has expired.", with the refusal in the hint and `telnyx-acp login` as the fix.

### validate

Checks `agent.json` and the project against the spec, and every problem names the field and the fix. `dev` and `deploy` run the same checks before they act; `deploy` adds one, `TELNYX_PUBLIC_KEY` when the agent answers webhooks. `set` and `unset` check the schema only.

### update

Updates the CLI to its latest release. It asks the npm registry first, taking the newest of the `latest` and `beta` tags of `@telnyx/acp`, compares it with the running build, asks once, then runs `npm install -g @telnyx/acp@<version> --prefer-online`. When the registry does not list the package or cannot be reached, it falls back to the newest `agent-cli-v*` GitHub Release through `gh release list` and runs the internal installer pinned to that version. `--yes` skips the confirmation; without a terminal, the verb exits 2 when there is something to install.

```text
✓ telnyx-acp 0.1.0-beta.12 is current (npm is 0.1.0-beta.12)
✓ telnyx-acp 0.1.0-beta.12 → 0.1.0-beta.13
```

When neither npm nor GitHub yields a release, or `npm install -g` fails, or on the GitHub path `gh` is missing or signed out, the verb ends with exit 1 naming what stood in the way and the command to run by hand. On Windows the GitHub installer needs bash under WSL or Git Bash.

Under `--json`, `update` answers `{ package, current, latest, source, updated }`, `source` being `npm` or `github`.

### Newer-Version Notice

After any verb on a terminal (including `--version` and `--help`), the CLI prints one line on stderr when a newer release exists:

```text
telnyx-acp 0.1.0-beta.7 is available (you have 0.1.0-beta.6): telnyx-acp update
```

The check runs beside the verb and holds the exit by at most a second; its result is cached for a day in `~/.telnyx-acp/update-check.json` (moved via `TELNYX_ACP_HOME`), so most runs spawn nothing, and a check that failed is cached too rather than retried. The notice is suppressed under `--json`, off a terminal, in `CI`, for `update` and `export`, and with `TELNYX_ACP_NO_UPDATE_CHECK=1`.
