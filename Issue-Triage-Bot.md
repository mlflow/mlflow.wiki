<!--
updated: 2026-10-27T01:42:00Z
commit: 38e911ea97ddc05ed8a4ae7e22085adc59f4d91a
-->

_Last updated: 2026-10-27 01:42 UTC (based on [`38e911ea97`](https://github.com/mlflow/mlflow/tree/38e911ea97ddc05ed8a4ae7e22085adc59f4d91a))_

The triage bot ([`triage.yml`](https://github.com/mlflow/mlflow/blob/master/.github/workflows/triage.yml)) runs a Claude Code agent on new issues: it reproduces bugs, assesses feature requests, posts a report, and may open a fix PR. Always verify its findings.

## How it works

```mermaid
flowchart LR
    A["New issue or /triage"] --> B{"Safe + bug/FR?"}
    B -- yes --> C["Agent in sandbox"] --> D["Report + label"] --> E["Fix PR (optional)"]
```

- The agent runs in a sandbox with no access to repo secrets. PRs may only touch `mlflow/`, `tests/`, and `docs/`.
- Issues reporting a security vulnerability are closed with a pointer to private reporting.
- No report on an issue means it was filtered out or failed. The workflow run summary says why.

## Using it

Find reports by label, e.g. [`triage: reproduced`](https://github.com/mlflow/mlflow/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22triage%3A%20reproduced%22), then act on the verdict:

| Verdict | Next step |
| :--- | :--- |
| `reproduced` | Review the bot PR, or pick a fix with `/triage open a PR with ...` |
| `already-fixed`, `already-supported` | Point the author to the fix or existing API and close |
| `not-reproduced`, `needs-info` | Ask the author for what's missing, then `/triage` again |
| `feasible`, `needs-design` | Decide on the feature/design, then `/triage implement ...` |
| `skipped` | Triage manually (sandbox couldn't run it) |

Maintainers can direct the bot by commenting on an open issue:

```
/triage open a PR with the first option
/triage the repro should use mlflow.genai.evaluate. try again
/triage
```

A bare `/triage` re-runs triage with the latest discussion. To skip triage, open the issue with this in the body:

```
<!-- triage
skip: true
-->
```

To retry a failed run, use **Re-run failed jobs**.

Manual runs are dry runs by default (results go to the run summary):

```bash
gh workflow run triage.yml -R mlflow/mlflow -f issue_number=12345 [-f dry_run=false]
```

## Admin

Repository Actions variables (Settings > Secrets and variables > Actions > Variables):

| Variable | Effect |
| :--- | :--- |
| `TRIAGE_DISABLED=true` | Pauses all new triage runs |
| `TRIAGE_PR_DISABLED=true` | Keeps triage running but stops opening PRs |
| `TRIAGE_MLFLOW_TRACE_LOCATION` | `<catalog>.<schema>.<table_prefix>` of a UC-linked experiment; enables agent tracing to MLflow |
| `TRIAGE_SQL_WAREHOUSE_ID` | Warehouse used to find and tag the run's trace |

Bot logic lives in [`.claude/skills/triage`](https://github.com/mlflow/mlflow/tree/master/.claude/skills/triage). Test changes from an `mlflow/mlflow` branch with `gh workflow run triage.yml --ref <branch>`.
