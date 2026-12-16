---
title: _PageDraft
summary: The Telnyx CLI is a Go-based command-line interface for managing Telnyx resources,
  with a companion Agent CLI for AI agents that provides composite setup commands.
  Both tools authenticate via the TELNYX_API_KEY environment variable and support
  JSON/YAML output formats, scripting, and CI/CD integration.
sources:
- url: https://developers.telnyx.com/docs/development/cli
- url: https://developers.telnyx.com/docs/development/cli/agent-cli
- url: https://developers.telnyx.com/docs/development/cli/general-usage
- url: https://developers.telnyx.com/docs/development/cli/getting-started/authentication
- url: https://developers.telnyx.com/docs/development/cli/getting-started/install
- url: https://developers.telnyx.com/docs/development/cli/getting-started/quickstart
- url: https://developers.telnyx.com/docs/development/cli/legacy
- url: https://developers.telnyx.com/docs/development/cli/legacy/authentication
- url: https://developers.telnyx.com/docs/development/cli/legacy/install
- url: https://developers.telnyx.com/docs/development/cli/legacy/reference
- url: https://developers.telnyx.com/docs/development/cli/reference
- url: https://developers.telnyx.com/docs/development/cli/troubleshooting
- url: https://developers.telnyx.com/docs/development/cli/workflows/10dlc
updated_at: 2026-12-15T16:43:00Z
---

# _PageDraft

*Part 1 of 3 — see also: [Part 2](pagedraft--part-2.md), [Part 3](pagedraft--part-3.md)*

The Telnyx CLI is a Go-based command-line interface for managing Telnyx resources, with a companion Agent CLI for AI agents that provides composite setup commands. Both tools authenticate via the TELNYX_API_KEY environment variable and support JSON/YAML output formats, scripting, and CI/CD integration.

## Overview

Telnyx provides two official command-line tools:

- **Telnyx CLI** (`telnyx`): A Go-based CLI exposing each Telnyx API resource individually for fine-grained control. Install with `go install github.com/team-telnyx/telnyx-cli/cmd/telnyx@latest` (Go 1.25+). Prebuilt binaries are also available from [GitHub Releases](https://github.com/team-telnyx/telnyx-cli/releases).
- **Agent CLI** (`telnyx-agent`, package `@telnyx/agent-cli`): Built for AI agents and rapid setup. Ships composite commands like `setup-sms`, `setup-voice`, `setup-ai` that provision multiple resources in a single call. Install with `npm install -g @telnyx/agent-cli` (Node.js 20+). Requires no separate login — reads `TELNYX_API_KEY` from the environment.

Both CLIs install side by side and share the `TELNYX_API_KEY` environment variable.

## When to Use Which CLI

| Use Case | Telnyx CLI (`telnyx`) | Agent CLI (`telnyx-agent`) | API/SDKs |
|----------|----------------------|---------------------------|----------|
| Quick manual tasks | ✅ Best | ✅ Fast | ❌ Overkill |
| Zero-to-working setup | Multiple commands | ✅ One composite command | More steps |
| AI agent provisioning | Works, more steps | ✅ Idempotent, `--json` | Slower |
| Fine-grained resource control | ✅ Full CRUD | Limited | ✅ Full control |
| Production applications | ❌ Not recommended | ❌ Not recommended | ✅ SDKs/API |
| Exploring full API surface | ✅ Full coverage | Limited | Slower feedback |

For production applications, use the [Telnyx SDKs](https://developers.telnyx.com/docs/development/sdk) or call the [REST API](https://developers.telnyx.com/api-reference) directly.

## Installation

### Telnyx CLI (Go)

**Option 1 — Prebuilt binaries (no Go required):**

Download an archive matching your OS/architecture from [GitHub Releases](https://github.com/team-telnyx/telnyx-cli/releases). Verify the SHA-256 checksum using `telnyx_<version>_checksums.txt` (`shasum -a 256` on macOS, `sha256sum` on Linux, `Get-FileHash` in PowerShell), then extract `telnyx` (`telnyx.exe` on Windows) to a directory on `PATH`.

> Note: The v0.40.0 macOS binary is not Developer ID signed or notarized; Gatekeeper may reject it. Building with Go is an alternative.

**Option 2 — Install with Go:**

```bash
go install github.com/team-telnyx/telnyx-cli/cmd/telnyx@latest
export PATH="$PATH:$(go env GOPATH)/bin"
```

Requires [Go 1.25+](https://go.dev/dl/).

**Verify:** `telnyx --version`

### Agent CLI (npm)

```bash
npm install -g @telnyx/agent-cli
```

Requires Node.js 20+. Verify with `telnyx-agent --version`.

## Authentication

Both CLIs authenticate via the `TELNYX_API_KEY` environment variable. API keys start with `KEY_` and are created from the [Telnyx Portal](https://portal.telnyx.com/#/app/api-keys).

```bash
export TELNYX_API_KEY=KEY_xxxxxxxxxxxxx
```

Add this to your shell profile (`~/.bashrc`, `~/.zshrc`) for persistence. To verify, run `telnyx balance retrieve`.

### Multiple Accounts

- **Shell aliases:** `alias telnyx-prod='TELNYX_API_KEY=KEY_prod_xxx telnyx'`
- **Separate terminals:** Set different keys in each window
- **Inline override:** `TELNYX_API_KEY=KEY_other_xxx telnyx balance retrieve`

### Agent CLI Quick Start

```bash
telnyx-agent status                    # Account health overview
telnyx-agent capabilities --json       # Machine-readable capability catalog
telnyx-agent setup-sms --json          # Zero-to-SMS: profile + number + assignment
```

`setup-sms`, `setup-voice`, and `setup-verify` are **idempotent** (re-running reuses existing resources; use `--force` for fresh provisioning). Other setup commands (`setup-ai`, `setup-10dlc`, `setup-porting`, `setup-whatsapp`, `setup-iot`, `setup-wireguard`) create new resources on each run.

## Global Flags

| Flag | Description |
|------|-------------|
| `--format <format>` | Output format: `auto`, `json`, `jsonl`, `pretty`, `yaml`, `raw` |
| `--format-error <format>` | Error output format |
| `--transform <gjson>` | Transform output using [GJSON syntax](https://github.com/tidwall/gjson/blob/master/SYNTAX.md) |
| `--debug` | Show HTTP request/response details |
| `--base-url <url>` | Override API base URL |
| `--help`, `-h` | Show help |
| `--version`, `-v` | Show version |

## Output Formats

- **auto** (default): Interactive exploration mode
- **json**: Compact JSON for scripting and piping to `jq`
- **jsonl**: JSON Lines, one object per line (streaming)
- **pretty**: Indented, colorized JSON for debugging
- **yaml**: Human-readable structured output
- **raw**: Unformatted API response envelope

## Scripting and Automation

### GJSON Transforms

With `json`/`jsonl` output, list commands that accept `--max-items` paginate automatically and `--transform` runs on each item:

```bash
telnyx phone-numbers list --format json --transform "phone_number"
telnyx phone-numbers list --format json --max-items 10
```

With `--format raw`, transforms apply to the full response envelope:

```bash
telnyx phone-numbers list --format raw --transform "data.#.phone_number"
```

Use `--raw-output` to remove quotes from string results.

### Filtering

List commands accept `--filter` (JSON/YAML mapping), `--filter.*` flags (kebab-case), `--max-items`, `--page-size`, and `--page-number`:

```bash
telnyx phone-numbers list --filter 'status: active'
telnyx available-phone-numbers list --filter.country-code US --filter.features '[sms]'
```

### Scripting Examples

```bash
# Bulk SMS with rate limiting
for number in "${NUMBERS[@]}"; do
  telnyx messages send --from "$FROM" --to "+$number" --text "$MSG"
  sleep 0.5

done

# Export numbers to CSV
telnyx phone-numbers list --format json | jq -r '[.phone_number, .status] | @csv' >> numbers.csv

# Monitor balance
balance=$(telnyx balance retrieve --format json | jq -r '.data.balance')
```

## Common Commands

| Command | Description |
|---------|-------------|
| `telnyx phone-numbers list` | List your phone numbers |
| `telnyx phone-numbers retrieve --id <id>` | Get number details |
| `telnyx available-phone-numbers list --filter.country-code US` | Search available numbers |
| `telnyx number-orders create --phone-number '{phone_number: +15551234567}'` | Purchase a number |
| `telnyx number-reservations create --phone-number '{phone_number: +15551234567}'` | Reserve a number |
| `telnyx messages send --from <from> --to <to> --text "Hello!"` | Send SMS |
| `telnyx messages schedule --from <from> --to <to> --text "Reminder" --send-at "$SEND_AT"` | Schedule SMS |
| `telnyx calls dial --connection-id <id> --from <from> --to <to>` | Dial outbound call |
| `telnyx balance retrieve` | Check account balance |
| `telnyx messaging-profiles list` | List messaging profiles |
| `telnyx number-lookup retrieve --phone-number +15551234567` | Look up number info |

## Agent CLI Day-to-Day Operations

Beyond setup, the Agent CLI supports `send-sms`, `call-dial`, `fax-send`, `tts`/`stt`, `rcs-send`, `verify-send`, `fund-account`, and more. Every command supports `--json`. Run `telnyx-agent --help` for the full list.
