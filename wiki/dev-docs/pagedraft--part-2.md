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

*Part 2 of 3 — see also: [Part 1](pagedraft--part-1.md), [Part 3](pagedraft--part-3.md)*

The Telnyx CLI is a Go-based command-line interface for managing Telnyx resources, with a companion Agent CLI for AI agents that provides composite setup commands. Both tools authenticate via the TELNYX_API_KEY environment variable and support JSON/YAML output formats, scripting, and CI/CD integration.

## 10DLC Registration

Complete US A2P messaging registration using the CLI. See [Understanding 10DLC](https://developers.telnyx.com/docs/messaging/10dlc/quickstart) for background.

### Create a Brand

**Standard business:**

```bash
telnyx messaging-10dlc:brand create \
  --entity-type PRIVATE_PROFIT \
  --display-name "Acme Corp" \
  --company-name "Acme Corporation Inc" \
  --email support@acme.com --ein 12-3456789 --phone +15551234567 \
  --street "123 Main Street" --city "San Francisco" --state CA \
  --postal-code 94102 --country US --vertical TECHNOLOGY --website https://acme.com
```

**Sole proprietor** (requires SMS OTP verification):

```bash
telnyx messaging-10dlc:brand create \
  --entity-type SOLE_PROPRIETOR --display-name "John's Plumbing" \
  --phone +15551234567 --email john@example.com --country US --vertical TECHNOLOGY

telnyx messaging-10dlc:brand trigger-sms-otp --brand-id <brand-id> \
  --pin-sms "Your verification PIN is @OTP_PIN@" \
  --success-sms "Your brand has been verified"
telnyx messaging-10dlc:brand verify-sms-otp --brand-id <brand-id> --otp-pin 123456
```

**Entity types:** `PRIVATE_PROFIT`, `PUBLIC_PROFIT`, `NON_PROFIT`, `GOVERNMENT`, `SOLE_PROPRIETOR`

### Manage Campaigns

```bash
telnyx messaging-10dlc:brand list                         # List all brands
telnyx messaging-10dlc:brand retrieve --brand-id <id>        # Get brand details
telnyx messaging-10dlc:brand get-feedback --brand-id <id>     # Review rejection feedback
```

Campaign creation is done via the [Telnyx Portal](https://portal.telnyx.com/#/app/messaging/campaign-registry) or the [API](https://developers.telnyx.com/api-reference/campaign/submit-campaign). The CLI supports retrieval and management:

```bash
telnyx messaging-10dlc:campaign list --brand-id <id>
telnyx messaging-10dlc:campaign retrieve --campaign-id <id>
telnyx messaging-10dlc:campaign get-operation-status --campaign-id <id>
telnyx messaging-10dlc:campaign submit-appeal --campaign-id <id> --appeal-reason "..."
telnyx messaging-10dlc:campaign deactivate --campaign-id <id>
```

| Status | Meaning |
|--------|---------|
| `PENDING` | Awaiting review |
| `APPROVED` | Ready to send |
| `REJECTED` | Review feedback and resubmit |

Approval takes 1-7 business days. Do not send A2P messages until approved.

### Revet a Brand

```bash
telnyx messaging-10dlc:brand revet --brand-id <id>
```

Revetting is allowed once after successful registration, then once every 3 months.

## CI/CD Integration

### GitHub Actions

```yaml
ame: Deploy Notification

on:
  deployment:
    types: [completed]

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-go@v5
        with:
          go-version: '1.25'
      - run:
          go install github.com/team-telnyx/telnyx-cli/cmd/telnyx@latest
          echo "$(go env GOPATH)/bin" >> $GITHUB_PATH
      - name: Send SMS
        env:
          TELNYX_API_KEY: ${{ secrets.TELNYX_API_KEY }}
        run: |
          telnyx messages send --from "${{ vars.TELNYX_NUMBER }}" --to "${{ vars.ONCALL_NUMBER }}" --text "Deployment complete"
```

### GitLab CI

```yaml
notify:
  image: golang:1.25
  script:
    - go install github.com/team-telnyx/telnyx-cli/cmd/telnyx@latest
    - export PATH="$PATH:$(go env GOPATH)/bin"
    - telnyx messages send --from $FROM_NUMBER --to $TO_NUMBER --text "Build complete"
  variables:
    TELNYX_API_KEY: $TELNYX_API_KEY
```

## Security Best Practices

- Use environment variables or secrets management (never git-checkin API keys)
- Create separate API keys for production, staging, and development
- Regenerate keys periodically
- Store keys in GitHub Secrets, GitLab CI Variables, AWS Secrets Manager, HashiCorp Vault, etc.

## Troubleshooting

Most CLI errors map directly to [API Error Codes](https://developers.telnyx.com/docs/development/api-fundamentals/api-errors).

### Authentication Errors

**401 Unauthorized:**

```bash
echo $TELNYX_API_KEY                     # Verify set
telnyx balance retrieve                # Test credentials
```

Ensure the key starts with `KEY_` and has no extra whitespace or typos.

**No API key:** Use `export TELNYX_API_KEY=KEY_xxx` (not just `TELNYX_API_KEY=KEY_xxx` which doesn't export).

### Permission Errors

**403 Forbidden:** Check API key permissions in the Portal, verify you're using the correct key for the account, and ensure account verification where required.

### Resource Errors

**404 Not Found:** Verify the resource ID exists (`telnyx phone-numbers list`), check for typos, and confirm you're using the correct API key.

### Rate Limiting

**429 Too Many Requests:** Add delays between requests in scripts (`sleep 0.5`), use bulk endpoints when available. See [rate limits documentation](https://developers.telnyx.com/docs/development/api-fundamentals/reliability/rate-limiting).

### Messaging Errors

**Number not enabled for messaging:** Enable messaging via the Portal, or purchase an SMS-capable number:

```bash
telnyx available-phone-numbers list --filter.country-code US --filter.features '[sms]'
```

**10DLC campaign required:** Complete [10DLC registration](https://developers.telnyx.com/docs/messaging/10dlc/quickstart).

**Invalid 'to' number:** Use E.164 format (e.g., `+15551234567`, not `5551234567`):

```bash
telnyx number-lookup retrieve --phone-number +15551234567
```

### Installation Issues

**command not found: telnyx:**

```bash
ls $(go env GOPATH)/bin/telnyx
export PATH="$PATH:$(go env GOPATH)/bin"
source ~/.bashrc   # reload shell config
```

**command not found: go:** Install [Go 1.25+](https://go.dev/dl/) or use prebuilt binaries.

**Go version error:** Upgrade Go (`brew upgrade go`) or unset `GOTOOLCHAIN` so Go downloads the required toolchain.

### Connection Issues

**Network/connection refused:**

```bash
curl -I https://api.telnyx.com/v2    # Test API reachability
```

Check internet connectivity, firewall rules, and proxy settings.

### Debug Mode

Enable detailed HTTP request/response logging:

```bash
telnyx phone-numbers list --debug
```

Ensure you're on the latest version:

```bash
telnyx --version
# Update:
go install github.com/team-telnyx/telnyx-cli/cmd/telnyx@latest
```

## Legacy CLI (Deprecated)

The Node.js-based `@telnyx/api-cli` package is deprecated. For new projects, use the [Telnyx CLI (Go)](Telnyx CLI and Agent CLI Documentation) or the [legacy reference](https://developers.telnyx.com/docs/development/cli/legacy).

The legacy CLI supported interactive setup (`telnyx auth setup`), named profiles, shell autocomplete, and dry-run mode. Authentication checked: flag → environment variable → config file (`~/.config/telnyx/config.json`).

### Legacy to Current CLI Migration

| Legacy (`@telnyx/api-cli`) | Current (Go) |
|---|---|
| `telnyx auth setup` | `export TELNYX_API_KEY=KEY...` |
| `telnyx number search --country US` | `telnyx available-phone-numbers list --filter.country-code US` |
| `telnyx number order +15551234567` | `telnyx number-orders create --phone-number '{phone_number: +15551234567}'` |
| `telnyx number list` | `telnyx phone-numbers list` |
| `telnyx number get <id>` | `telnyx phone-numbers retrieve --id <id>` |
| `telnyx message send -f <from> -t <to>` | `telnyx messages send --from <from> --to <to>` |
| `telnyx message get <id>` | `telnyx messages retrieve --id <id>` |
| `telnyx call dial -f <from> -t <to>` | `telnyx calls dial --from <from> --to <to>` |
| `telnyx call hangup <id>` | `telnyx calls:actions hangup --call-control-id <id>` |
| `telnyx billing balance` | `telnyx balance retrieve` |
| `telnyx verify send -n <phone>` | `telnyx verifications trigger-sms --phone-number <phone>` |

Listing sent messages (`telnyx message list`) has no direct equivalent — use [MDR reports](https://developers.telnyx.com/api-reference/mdr-usage-reports/create-mdr-usage-report) instead. Legacy profiles (`TELNYX_PROFILE`, `TELNYX_CONFIG_DIR`) are not available in the current CLI.
