# qwen-code-reviewer

Reusable GitHub Actions workflow that sends repository diffs over a private Tailscale connection to a local Ollama instance (`qwen3:14b`).

## Usage in any repository

Add `.github/workflows/qwen-review.yml`:

```yaml
name: Code Review with Qwen

on:
  push:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    uses: lagoonkeh/qwen-code-reviewer/.github/workflows/review.yml@main
    with:
      model: "qwen3:14b"
    secrets:
      OLLAMA_TAILSCALE_IP: ${{ secrets.OLLAMA_TAILSCALE_IP }}
      TS_OAUTH_CLIENT_ID: ${{ secrets.TS_OAUTH_CLIENT_ID }}
      TS_OAUTH_SECRET: ${{ secrets.TS_OAUTH_SECRET }}
```
