---
title: PR Reviewer by Telnyx GitHub Action
summary: The PR Reviewer by Telnyx is a GitHub Action that automatically reviews pull
  requests using open-source language models hosted on Telnyx GPUs via the Telnyx
  Inference API. This guide covers prerequisites, setup steps including API key configuration,
  workflow file creation, optional model selection, and core concepts.
sources:
- url: https://developers.telnyx.com/docs/inference/pr-reviewer
updated_at: 2026-12-15T16:10:38Z
---

# PR Reviewer by Telnyx GitHub Action

The PR Reviewer by Telnyx is a GitHub Action that automatically reviews pull requests using open-source language models hosted on Telnyx GPUs via the Telnyx Inference API. This guide covers prerequisites, setup steps including API key configuration, workflow file creation, optional model selection, and core concepts.

## Introduction

The PR Reviewer by Telnyx is a GitHub Action that automatically reviews your pull requests. It leverages open-source language models running on Telnyx GPUs and uses the Telnyx Inference API to analyze and review pull request content, providing suggestions and feedback powered by your chosen language model.

## Prerequisites

- [Sign up for a free Telnyx account](https://telnyx.com/sign-up) if you haven't already.

## Setup Guide

### Step 1: Obtain Your Telnyx API Key

1. Log in to your [Telnyx account](https://portal.telnyx.com/).
2. Navigate to the **API Keys** section in the Telnyx portal.
3. Click on **Create API Key**.
4. Copy the generated API key and store it in a secure location.

### Step 2: Add Your Telnyx API Key as a Secret on GitHub

1. In your GitHub repository, go to **Settings** > **Secrets and variables** > **Actions**.
2. Click on **New repository secret**.
3. Name the secret `TELNYX_API_KEY`.
4. Paste your Telnyx API key in the **Value** field and click **Add secret**.

### Step 3: Create the GitHub Workflow File

To integrate the Telnyx PR Reviewer into your project:

1. In your repository, create a new file at `.github/workflows/review_pr.yml`.
2. Copy and paste the following configuration into the file:

```yaml
name: PR Review

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest

    steps:
      - name: PR Review
        uses: team-telnyx/reviewpr@main
        with:
          telnyx_api_key: ${{ secrets.TELNYX_API_KEY }}
          model_name: "zai-org/GLM-5.3-Flash"
```

3. Commit the file to your repository.

### Step 4: Optional Configuration

The `model_name` parameter is optional. If omitted, the action will use a default language model (`meta-llama/Llama-3.3-70B-Instruct`). If you wish to specify a different model, replace the model name with your desired option from the [Telnyx LLM Library](https://telnyx.com/products/llm-library).

## Core Concepts

### GitHub Actions

GitHub Actions automate workflows directly in your GitHub repository. In this case, the PR Reviewer is triggered by pull request events such as when a PR is opened or updated.

### Telnyx Inference API

The PR Reviewer uses the Telnyx Inference API to analyze and review pull request content. This API allows interaction with large language models (LLMs) hosted on Telnyx infrastructure.

### Model Selection

Your choice of LLM affects the quality and behavior of the reviews. You can experiment with different models from the [Telnyx LLM Library](https://telnyx.com/products/llm-library) to find the best fit for your project.

### Automatic PR Reviews

Once configured, the PR Reviewer automatically generates a review for every pull request based on its content, providing suggestions or feedback powered by the chosen language model.

## Getting Started Resources

| I want to... | Relevant Resource |
| Learn more about GitHub Actions | [GitHub Actions Documentation](https://docs.github.com/en/actions) |
| Explore more Telnyx models | [Telnyx LLM Library](https://telnyx.com/products/llm-library) |

## Additional References

- [Telnyx Inference API documentation](https://developers.telnyx.com/docs/inference)
- [API reference](https://developers.telnyx.com/api-reference/openai-chat/create-a-chat-completion-openai-compatible)
- [Inference API Quickstart](/docs/inference/getting-started)
- [Pricing page](https://telnyx.com/pricing/inference-api)
