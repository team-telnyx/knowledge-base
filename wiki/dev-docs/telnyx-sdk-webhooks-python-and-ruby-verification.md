---
title: 'Telnyx SDK Webhooks: Python and Ruby Verification'
summary: Telnyx signs every webhook delivery with an ED25519 signature in the telnyx-signature-ed25519
  and telnyx-timestamp headers. Both the Python and Ruby SDKs provide a webhook helper
  that verifies the signature against your account's public key and parses the payload
  into a typed event.
sources:
- url: https://developers.telnyx.com/docs/development/sdk/python/webhooks
- url: https://developers.telnyx.com/docs/development/sdk/ruby
- url: https://developers.telnyx.com/docs/development/sdk/ruby/advanced
- url: https://developers.telnyx.com/docs/development/sdk/ruby/errors-and-retries
- url: https://developers.telnyx.com/docs/development/sdk/ruby/requests-and-types
- url: https://developers.telnyx.com/docs/development/sdk/ruby/resource-map
- url: https://developers.telnyx.com/docs/development/sdk/ruby/webhooks
updated_at: 2026-12-15T16:43:36Z
---

# Telnyx SDK Webhooks: Python and Ruby Verification

Telnyx signs every webhook delivery with an ED25519 signature in the telnyx-signature-ed25519 and telnyx-timestamp headers. Both the Python and Ruby SDKs provide a webhook helper that verifies the signature against your account's public key and parses the payload into a typed event.

## Overview

Telnyx signs every webhook delivery with an ED25519 signature carried in the `telnyx-signature-ed25519` and `telnyx-timestamp` request headers. The SDK webhook helper verifies the signature against your account's public key and parses the payload into a typed event with an `event.data.event_type` field.

## Setting up the public key

Copy your public key from the Mission Control Portal and expose it as the `TELNYX_PUBLIC_KEY` environment variable. The client reads this automatically, the same way it reads `TELNYX_API_KEY`:

```bash
export TELNYX_PUBLIC_KEY="..."
```

## Python webhook verification

Verification needs the exact bytes Telnyx sent, so read the raw request body directly rather than re-serializing parsed JSON. Install the optional webhooks extra first:

```bash
pip install "telnyx[webhooks]"
```

Then pass the raw body and headers to `client.webhooks.unwrap()`:

```python
from fastapi import FastAPI, Request, Response
from telnyx import Telnyx

client = Telnyx()  # reads TELNYX_API_KEY and TELNYX_PUBLIC_KEY

app = FastAPI()

@app.post("/webhooks/telnyx")
async def telnyx_webhook(request: Request) -> Response:
    payload = (await request.body()).decode("utf-8")
    try:
        event = client.webhooks.unwrap(payload, headers=request.headers)
    except Exception:
        return Response(status_code=400)  # signature invalid or payload malformed
    print(event.data.event_type)
    return Response(status_code=200)
```

`unwrap()` raises when the signature does not match, and returns the parsed event as a typed union of every webhook event the API sends. Check `event.data.event_type` to handle specific events.

## Ruby webhook verification

The `telnyx` gem provides the same verification. Rack prefixes and upcases incoming header names, so convert them back before passing them in:

```bash
bundle add telnyx
```

```ruby
require "sinatra"
require "telnyx"

client = Telnyx::Client.new # reads TELNYX_API_KEY and TELNYX_PUBLIC_KEY

post "/webhooks/telnyx" do
  payload = request.body.read
  headers = request.env
    .select { |name, _| name.start_with?("HTTP_") }
    .transform_keys { |name| name.delete_prefix("HTTP_").downcase.tr("_", "-") }

  begin
    event = client.webhooks.unwrap(payload, headers: headers)
  rescue StandardError
    halt 400 # signature invalid or payload malformed
  end

  puts event.data.event_type
  200
end
```

`unwrap` raises when the signature does not match and returns the parsed event. Check `event.data.event_type` to handle specific events.

## Skipping verification

Both SDKs provide an unsafe parsing method that does not check the signature:

- Python: `client.webhooks.unsafe_unwrap(payload)`
- Ruby: `client.webhooks.unsafe_unwrap(payload)`

Only use these for payloads you have already verified by other means, or in tests.

## Related resources

- Receiving webhooks covers delivery, retries, and failover URLs.
- Python SDK errors and retries covers the SDK exception hierarchy.
- Ruby SDK errors and retries covers Ruby error classes.
- Ruby SDK resource map lists all 1,235 SDK methods across 131 resource groups, searchable by resource, SDK method, HTTP verb, or REST endpoint.
- The [Ruby gem](https://rubygems.org/gems/telnyx) and [release history](https://github.com/team-telnyx/telnyx-ruby) are available on RubyGems and GitHub.
- Ruby SDK advanced and Ruby SDK requests and types cover additional configuration and pagination details.
