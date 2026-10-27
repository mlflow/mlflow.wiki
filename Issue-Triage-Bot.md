<!--
updated: 2026-10-27T08:55:18Z
commit: df084e9c2841a2c49129e1dc8bbeffd6fa9fed73
-->

_Last updated: 2026-10-27 08:55 UTC (based on [`df084e9c28`](https://github.com/mlflow/mlflow/tree/df084e9c2841a2c49129e1dc8bbeffd6fa9fed73))_

The triage bot ([`triage.yml`](https://github.com/mlflow/mlflow/blob/master/.github/workflows/triage.yml)) runs a Claude Code agent on new issues: it reproduces bugs, assesses feature requests, posts a report, and may open a fix PR. Always verify its findings.

## How it works

```mermaid
flowchart LR
    A["New issue or /triage"] --> B{"Safe + bug/FR?"}
    B -- yes --> C["Agent in sandbox"] --> D["Report + label"] --> E["Fix PR (optional)"]
```

- The agent runs in a sandbox with no access to repo secrets. PRs may only touch `mlflow/`, `tests/`, and `docs/`.
- Issues reporting a security vulnerability are closed with a pointer to private reporting.
- Issues opened by repo admins, maintainers, and collaborators with write access are skipped by default, since they usually plan to handle them. Bots are always triaged.
- No report on an issue means it was skipped, filtered out, or failed. The workflow run summary says why.

## Using it

Find reports by label, e.g. [`triage: reproduced`](https://github.com/mlflow/mlflow/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22triage%3A%20reproduced%22), then act on the verdict:

| Verdict | Next step |
| :--- | :--- |
| `reproduced` | Review the bot PR, or pick a fix with `/triage open a PR with ...` |
| `already-fixed`, `already-supported` | Point the author to the fix or existing API and close |
| `not-reproduced`, `needs-info` | Ask the author for what's missing, then `/triage` again |
| `feasible`, `needs-design` | Decide on the feature/design, then `/triage implement ...` |
| `skipped` | Triage manually (sandbox couldn't run it) |

Maintainers and collaborators with write access can direct the bot by commenting on an open issue:

```
/triage open a PR with the first option
/triage the repro should use mlflow.genai.evaluate. try again
/triage
```

A bare `/triage` re-runs triage with the latest discussion, including on issues skipped by default. To triage your own issue when it opens, include this in the body:

```
<!-- triage
skip: false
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
