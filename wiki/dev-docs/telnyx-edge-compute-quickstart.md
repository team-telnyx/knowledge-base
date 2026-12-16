---
title: Telnyx Edge Compute Quickstart
summary: Deploy a containerized HTTP function on Telnyx Edge Compute end-to-end. Install
  the telnyx-edge CLI, authenticate, scaffold a project in your preferred language,
  ship it, and verify with curl. Each function runs a container with your own HTTP
  server at a public telnyxcompute.com URL.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/quickstart
updated_at: 2026-12-15T15:58:46Z
---

# Telnyx Edge Compute Quickstart

Deploy a containerized HTTP function on Telnyx Edge Compute end-to-end. Install the telnyx-edge CLI, authenticate, scaffold a project in your preferred language, ship it, and verify with curl. Each function runs a container with your own HTTP server at a public telnyxcompute.com URL.

## Prerequisites

- A Telnyx account ([sign up](https://telnyx.com/sign-up) if you don't have one).
- The toolchain for your language: Node.js ≥ 18 (TypeScript/JavaScript), Go, Python 3, or Java with Maven.

## Install the CLI

The `telnyx-edge` CLI is provided as binaries on the [GitHub releases page](https://github.com/team-telnyx/edge-compute/releases). Because assets are version-stamped with no un-versioned "latest" download, the following snippets resolve the current release tag via the `releases/latest` redirect and install it. Note that installing into `/usr/local/bin` requires `sudo`.

```bash
VERSION=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/team-telnyx/edge-compute/releases/latest | grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+$') &&
: "${VERSION:?could not resolve the latest release}" &&\
curl -fsSL "https://github.com/team-telnyx/edge-compute/releases/download/${VERSION}/telnyx-edge-${VERSION}-linux-amd64.tar.gz" | tar xz &&\
sudo mv "telnyx-edge-${VERSION}-linux-amd64/telnyx-edge" /usr/local/bin/
```

For macOS (Apple silicon), substitute the `macos-arm64` asset. Intel Macs should use the `macos-amd64` asset, and Windows zips are available on the same releases page. Verify the install:

```bash
telnyx-edge --version
```

To upgrade an existing install, run `telnyx-edge update` (CLI v0.5.13 or newer) — it verifies checksums and replaces the binary in place. Since upgrades install into `/usr/local/bin`, use `sudo telnyx-edge update`.

## Authenticate

Authenticate before creating a function, as `new-func` registers the function with the platform and requires credentials.

```bash
# Interactive: opens your browser for OAuth
mkdir -p ~/.telnyx-edge
telnyx-edge auth login

# Or headless (CI, containers): set an API key directly
telnyx-edge auth api-key set <YOUR_API_KEY>

# Confirm status
telnyx-edge auth status
```

Credentials persist to `~/.telnyx-edge/config.toml`. The CLI does not read a `TELNYX_API_KEY` environment variable — in CI, run `auth api-key set` as a setup step.

## Create a Function

`new-func` creates the function server-side, writes the assigned UUID into `func.toml`, and scaffolds a working project. Use `-l` to pick the language and `-n` to name it.

```bash
# TypeScript
telnyx-edge new-func -l ts -n hello
cd hello
npm install
```

```bash
# JavaScript
telnyx-edge new-func -l js -n hello
cd hello
npm install
```

```bash
# Go
telnyx-edge new-func -l go -n hello
cd hello
```

```bash
# Python
telnyx-edge new-func -l python -n hello
cd hello
```

```bash
# Java (Quarkus)
telnyx-edge new-func -l quarkus -n hello
cd hello
```

Every scaffold contains a `func.toml` linking the directory to the registered function:

```toml
[edge_compute]
func_id = "7819cf01-39a8-400e-9bce-3d792ffa4017"  # assigned by new-func
func_name = "hello"
```

### Entrypoint Contract

The entrypoint file and its contract differ by language. TypeScript and JavaScript run their own server using the `PORT` environment variable; Go, Python, and Java hand you a handler and Telnyx runs the server for you.

**TypeScript (index.ts):**

```ts
import * as http from "node:http";

const server = http.createServer((req, res) => {
  // Liveness/readiness probes — answer first
  if (req.url === "/health" || req.url?.startsWith("/health/")) {
    res.writeHead(200); res.end(); return;
  }
  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ message: "Hello from Telnyx Edge Compute!" }));
});

server.listen(process.env.PORT || 8080);
```

**JavaScript (index.js):**

```js
import * as http from "node:http";

const server = http.createServer((req, res) => {
  // Liveness/readiness probes — answer first
  if (req.url === "/health" || req.url?.startsWith("/health/")) {
    res.writeHead(200); res.end(); return;
  }
  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ message: "Hello from Telnyx Edge Compute!" }));
});

server.listen(process.env.PORT || 8080);
```

**Go (handler.go):**

```go
package function

import (
  "encoding/json"
  "net/http"
)

// The platform runs the server and calls Handle per request.
func Handle(w http.ResponseWriter, r *http.Request) {
  w.Header().Set("Content-Type", "application/json")
  json.NewEncoder(w).Encode(map[string]string{
    "message": "Hello from Telnyx Edge Compute!",
  })
}
```

**Python (function/func.py):**

```python
import json

def new():
    return Function()

class Function:
    async def handle(self, scope, receive, send):
        body = json.dumps({"message": "Hello from Telnyx Edge Compute!"}).encode()
        await send({"type": "http.response.start", "status": 200,
                    "headers": b"content-type", b"application/json"})
        await send({"type": "http.response.body", "body": body})
```

**Java (src/main/java/functions/Function.java):**

```java
package functions;

import io.quarkus.funqy.Funq;

public class Function {
    @Funq
    public Output function(Input input) {
        return new Output("Hello from Telnyx Edge Compute!");
    }
}
```

These snippets are trimmed for the quickstart. The HTTP Handler page has the full scaffold for each language, the exact entrypoint contract, and details on request bodies and health probes.

## Ship

```bash
telnyx-edge ship
```

`ship` uploads the project, builds it, deploys it, and monitors the rollout (default timeout 5 minutes; use `--timeout` to change). The output ends with the live URL:

```
✅ Func 'hello' is now deployed!

📡 Your function is live at:
   https://hello-<org>.telnyxcompute.com

💡 Test your function:
   curl https://hello-<org>.telnyxcompute.com
```

Every function gets a URL of the form `{func-name}-{func-id-prefix}.telnyxcompute.com` — see Routes and Domains for routing details.

## Call It

Use the URL `ship` printed. Every scaffold answers a `GET` with the same default response:

```bash
curl -sS https://hello-<org>.telnyxcompute.com
# → {"message":"Hello from Telnyx Edge Compute!"}
```

Sending request bodies differs by contract — the TypeScript, JavaScript, Go, and Python scaffolds read the raw body, while the Java (Funqy) scaffold is JSON-in, JSON-out. See HTTP Handler for each.

The function is live. Iterate by editing the entrypoint and running `telnyx-edge ship` again — each successful ship creates an immutable revision you can roll back to.

## Next Steps

- Bindings — pre-authenticated Telnyx client, secrets, and KV on `env`.
- KV Quickstart — persist data across requests from your function.
- Routes and Domains — custom domains and routing configuration.
- HTTP Handler — full entrypoint details per language, request body handling, and health probes.
- Versions — revision history and rollbacks.
