---
title: CI/CD for Telnyx Edge Compute Deployments
summary: Guide to deploying Telnyx Edge Functions via CI/CD using GitHub Actions,
  GitLab CI, and CircleCI. Covers installing the telnyx-edge CLI, authentication,
  ship command usage, staging/production environment handling, rollback, and troubleshooting.
sources:
- url: https://developers.telnyx.com/docs/edge-compute/deploy
updated_at: 2026-12-15T16:44:35Z
---

# CI/CD for Telnyx Edge Compute Deployments

Guide to deploying Telnyx Edge Functions via CI/CD using GitHub Actions, GitLab CI, and CircleCI. Covers installing the telnyx-edge CLI, authentication, ship command usage, staging/production environment handling, rollback, and troubleshooting.

## The three steps every pipeline runs

Every Edge Compute deployment from CI follows three steps: install a pinned `telnyx-edge` binary, authenticate with `auth api-key set`, and deploy with `ship`.

```bash
TELNYX_EDGE_VERSION=v0.2.3

# 1. Install
curl -fsSL "https://github.com/team-telnyx/edge-compute/releases/download/${TELNYX_EDGE_VERSION}/telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64.tar.gz" | tar xz
sudo mv "telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64/telnyx-edge" /usr/local/bin/

# 2. Authenticate
export TELNYX_API_KEY=YOUR_KEY_HERE
telnyx-edge auth api-key set "$TELNYX_API_KEY"

# 3. Deploy
telnyx-edge ship
```

Key facts:
- **CLI ships as GitHub release binaries only** — not on npm or package managers. No versioned "latest" asset exists. Pin a version in `TELNYX_EDGE_VERSION`. Use `linux-arm64` for arm64 runners.
- **`telnyx-edge` does not auto-read `$TELNYX_API_KEY`** — store the key as a CI secret and run `auth api-key set` explicitly.
- **`ship` has no environment flag** — it deploys the function from `func.toml`. Staging and production are separate functions.

## GitHub Actions

Workflow deploys on pushes to `main`, runs tests first.

```yaml
name: Deploy Edge Function

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  TELNYX_EDGE_VERSION: v0.2.3

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - run: npm test

deploy:
  needs: test
  if: github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  steps:
      - uses: actions/checkout@v4
      - name: Install telnyx-edge
        run: |
          curl -fsSL "https://github.com/team-telnyx/edge-compute/releases/download/${TELNYX_EDGE_VERSION}/telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64.tar.gz" | tar xz
          sudo mv "telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64/telnyx-edge" /usr/local/bin/
      - name: Authenticate
        env:
          TELNYX_API_KEY: ${{ secrets.TELNYX_API_KEY }}
        run: telnyx-edge auth api-key set "$TELNYX_API_KEY"
      - name: Deploy
        run: telnyx-edge ship
```

Add secret under **Settings → Secrets and variables → Actions → New repository secret**, named `TELNYX_API_KEY`.

## GitLab CI

```yaml
stages:
  - deploy

variables:
  TELNYX_EDGE_VERSION: v0.2.3

deploy:
  stage: deploy
  image: ubuntu:24.04
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  before_script:
    - apt-get update -qq && apt-get install -y -qq curl ca-certificates
    - curl -fsSL "https://github.com/team-telnyx/edge-compute/releases/download/${TELNYX_EDGE_VERSION}/telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64.tar.gz" | tar xz
    - mv "telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64/telnyx-edge" /usr/local/bin/
    - telnyx-edge auth api-key set "$TELNYX_API_KEY"
  script:
    - telnyx-edge ship
```

Define `TELNYX_API_KEY` as a **masked** variable under **Settings → CI/CD → Variables**.

## CircleCI

```yaml
version: 2.1

jobs:
  deploy:
    docker:
      - image: cimg/base:current
    environment:
      TELNYX_EDGE_VERSION: v0.2.3
    steps:
      - checkout
      - run:
          name: Install telnyx-edge
          command: |
            curl -fsSL "https://github.com/team-telnyx/edge-compute/releases/download/${TELNYX_EDGE_VERSION}/telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64.tar.gz" | tar xz
            sudo mv "telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64/telnyx-edge" /usr/local/bin/
      - run:
          name: Authenticate
          command: telnyx-edge auth api-key set "$TELNYX_API_KEY"
      - run:
          name: Deploy
          command: telnyx-edge ship

workflows:
  deploy:
    jobs:
      - deploy:
          filters:
            branches:
              only: main
```

Set `TELNYX_API_KEY` as a project environment variable (**Project Settings → Environment Variables**).

## Staging and production

There is no `--env` flag. Environments are separate functions (e.g. `my-api-staging` and `my-api`).

Register both locally once:

```bash
telnyx-edge new-func -l=ts -n=my-api-staging
telnyx-edge new-func -l=ts -n=my-api
```

Keep one codebase with both `func.toml` files. Swap before shipping:

```yaml
# Deploy staging on main, production on v* tags
deploy-staging:
  if: github.ref == 'refs/heads/main'
  steps:
    - uses: actions/checkout@v4
    - name: Install telnyx-edge
      run: |
        curl -fsSL "https://github.com/team-telnyx/edge-compute/releases/download/${TELNYX_EDGE_VERSION}/telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64.tar.gz" | tar xz
        sudo mv "telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64/telnyx-edge" /usr/local/bin/
    - name: Authenticate
      env:
        TELNYX_API_KEY: ${{ secrets.TELNYX_API_KEY }}
      run: telnyx-edge auth api-key set "$TELNYX_API_KEY"
    - name: Ship staging
      run: |
        cp deploy/func.staging.toml func.toml
        telnyx-edge ship

deploy-production:
  if: startsWith(github.ref, 'refs/tags/v')
  steps:
    - uses: actions/checkout@v4
    - name: Install telnyx-edge
      run: |
        curl -fsSL "https://github.com/team-telnyx/edge-compute/releases/download/${TELNYX_EDGE_VERSION}/telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64.tar.gz" | tar xz
        sudo mv "telnyx-edge-${TELNYX_EDGE_VERSION}-linux-amd64/telnyx-edge" /usr/local/bin/
    - name: Authenticate
      env:
        TELNYX_API_KEY: ${{ secrets.TELNYX_API_KEY }}
      run: telnyx-edge auth api-key set "$TELNYX_API_KEY"
    - name: Ship production
      run: telnyx-edge ship
```

Alternative: separate function directories per environment with `telnyx-edge ship --from-dir <path>`.

## Rollback

Every `ship` creates an immutable revision. Rollback retargets traffic instantly:

```bash
# List revisions (newest first)
telnyx-edge revisions list my-api

# Roll back to a specific revision
telnyx-edge rollback my-api a1b2c3d
```

Only `deploy_ok` revisions qualify. Can be wired into a manually triggered job (`workflow_dispatch`) or run from a laptop.

## Smoke test after deploy

Use a post-deploy check against a route your function serves:

```yaml
- name: Smoke test
  run: curl -fsS --retry 5 --retry-delay 2 --retry-all-errors https://my-api-<func-id-prefix>.telnyxcompute.com/health
```

If it fails, roll back immediately. See [Observability](/docs/edge-compute/observability) for what the function should emit.

## CI secrets vs. function secrets

| Type | Where it lives | Purpose |
|---|---|---|
| `TELNYX_API_KEY` | CI platform secret store | Auth for `auth api-key set` and `ship` |
| Function secrets | Telnyx platform, via `telnyx-edge secrets add` | Runtime values for your function |

Function secrets are managed via CLI and injected at deploy time. Re-ship after changing secrets.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Auth error on `ship` | Run `auth api-key set`. Check with `telnyx-edge auth status`. |
| Install step 404s | Use version-stamped asset URL. No "latest" exists. |
| `build_failed` or `deploy_failed` | Run `telnyx-edge reset-func <name>` then re-ship. |
| `ship` times out | Increase timeout: `telnyx-edge ship --timeout 10m`. Default is 5 minutes. |
| Obscure failures | Re-run with `-v` for verbose output. |

## Next Steps

- [CLI reference](/docs/edge-compute/reference/cli)
- [Versions & Rollback](/docs/edge-compute/configuration/versions)
- [Secrets](/docs/edge-compute/configuration/secrets)
- [Observability](/docs/edge-compute/observability)
