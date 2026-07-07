# Clarx Score Action

Score any codebase against the Clarx AI-First Standard on every pull request, using [`@clarxai/cli`](https://www.npmjs.com/package/@clarxai/cli). Fails the check when the AI-readiness score drops below your threshold.

## Usage

```yaml
name: Clarx
on:
  pull_request:

permissions:
  contents: read
  security-events: write # only if upload-sarif: true

jobs:
  clarx:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: Gernika-Labs/clarx-action@v1
        with:
          min-score: '70'
          upload-sarif: 'true'
```

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `path` | `.` | Directory to scan |
| `min-score` | — | Fail if overall score is lower |
| `min-pillar-score` | — | Fail if any pillar is lower |
| `cli-version` | `0.1.11` | npm version of `@clarxai/cli` |
| `ignore` | — | Comma-separated globs (`--ignore`) |
| `upload-sarif` | `false` | Upload findings to GitHub Code Scanning |
| `upload-artifact` | `false` | Upload a markdown report artifact |
| `artifact-name` | `clarx-report` | Artifact name |
| `node-version` | `22` | Node.js version |

## Outputs

| Output | Description |
|--------|-------------|
| `sarif-file` | Path to the generated SARIF file (when `upload-sarif: true`) |

## Docs

Full recipes, exit codes, and branch protection: [docs.clarx.ai](https://docs.clarx.ai/docs/cli/ci-integration). No Clarx account is required — scoring runs entirely in your runner.
