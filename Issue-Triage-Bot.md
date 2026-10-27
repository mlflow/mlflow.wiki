The issue triage bot ([`.github/workflows/triage.yml`](https://github.com/mlflow/mlflow/blob/master/.github/workflows/triage.yml)) runs a Claude Code agent on new issues. It reproduces bugs, assesses feature requests, posts a report on the issue, and can open a PR with a fix.

> [!IMPORTANT]
> The report is a starting point, not a verdict. Always verify the findings and review any bot PR as carefully as a contributor PR.

## When it runs

| Trigger | Who | What happens |
| :--- | :--- | :--- |
| Issue opened | Anyone | Initial triage (`init`) |
| `/triage <instructions>` comment on an open issue | Owners, members, collaborators | Follow-up triage with your instructions |
| Manual dispatch (`gh workflow run triage.yml`) | Maintainers with Actions access | Initial or follow-up triage, dry run by default |

Comments on PRs, closed issues, and `/triage` comments from non-maintainers are ignored.

## How it works

```mermaid
flowchart TD
    A["Issue opened / /triage comment / dispatch"] --> B["Load + sanitize issue"]
    B --> C{"Security report?"}
    C -- yes --> C1["Close with link to private reporting"]
    C -- no --> D["Detect type + add labels"]
    D --> E{"Within rate limit?"}
    E -- no --> X["Stop"]
    E -- yes --> F{"LLM safety check: safe?"}
    F -- no --> X
    F -- yes --> G{"bug or feature request?"}
    G -- no --> X
    G -- yes --> H["Post placeholder comment"]
    H --> I["Claude Code agent in sandbox<br/>reproduce / assess / patch"]
    I --> J["Replace placeholder with report<br/>add triage: verdict label"]
    J --> K{"Verified patch?<br/>(bug or follow-up)"}
    K -- yes --> L["Open PR from triage/issue-N<br/>comment on issue"]
    K -- no --> M["Done"]
```

1. **Load and sanitize**: fetches the issue (and earlier comments for follow-ups) and strips hidden or suspicious content. Anything removed appears in the run summary.
2. **Security gate**: an issue whose title contains both "security" and "vulnerability" is closed with a pointer to private vulnerability reporting.
3. **Label**: detects the type from the title prefix (`[BUG]`, `[UI-BUG]`, `[SETUP-BUG]`, `[FR]`, `[DOC-FIX]`), then from the issue template fields, then with an LLM classifier. Adds `bug`, `enhancement`, `area/uiux`, or `area/docs` accordingly.
4. **Rate limit**: per author, at most 5 `issues.opened` runs per hour (30 for maintainers). Follow-ups and dispatches are not limited.
5. **Safety check**: an LLM decides whether an unattended agent can safely act on the issue (e.g. it doesn't ask to run attacker-controlled code or edit CI). Only `safe` proceeds. The decision and rationale are in the run summary.
6. **Triage**: only `bug` and `feature_request` types reach this step. The bot posts a placeholder comment, then runs Claude Code (Opus, high effort, $5 budget, 30 min) inside a network- and filesystem-restricted sandbox with no access to repo secrets. The agent follows the [`triage` skill](https://github.com/mlflow/mlflow/tree/master/.claude/skills/triage) and may take screenshots or videos with agent-browser.
7. **Post**: the placeholder comment is replaced with the report, a `triage: <verdict>` label is added, and a vague title may be rewritten.
8. **PR** (bugs, or any follow-up): if the agent produced a verified patch limited to `mlflow/`, `tests/`, or `docs/`, `mlflow-app[bot]` opens a PR from `triage/issue-<number>`, requests `/autoformat`, and comments on the issue with a `pip install` command to try it.

### Verdicts

| Type | Verdicts |
| :--- | :--- |
| Bug | `reproduced`, `already-fixed`, `not-reproduced`, `needs-info`, `skipped` |
| Feature request | `feasible`, `already-supported`, `needs-info`, `needs-design`, `skipped` |

`skipped` means the sandbox lacked what the issue needs (credentials, GPUs, external services, etc.).

## How to use it

### Triage an issue

Start from the bot's report instead of from scratch. Find reports with the `triage: <verdict>` labels, e.g. [`label:"triage: reproduced"`](https://github.com/mlflow/mlflow/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22triage%3A%20reproduced%22).

1. Check the verdict against the evidence (repro script, versions, code permalinks). If it's wrong, correct it with `/triage <what's wrong>`.
2. Act on the verdict:

| Verdict | Next step |
| :--- | :--- |
| `reproduced` | Review the bot PR if there is one. Otherwise pick a fix option with `/triage open a PR with ...`, fix it yourself, or label `help wanted` / `good first issue`. |
| `already-fixed` | Point the author to the fixing version or PR and close. |
| `not-reproduced`, `needs-info` | Ask the author for what the report says is missing. Once they reply, run `/triage` again. |
| `feasible` | Decide whether we want the feature. If yes, `/triage implement ...` or hand it to a contributor. |
| `already-supported` | Point the author to the existing API or docs and close. |
| `needs-design` | Make the design call on the issue, then `/triage implement <chosen design>`. |
| `skipped` | Triage manually; the sandbox couldn't run it. |

Issues with no report (no placeholder comment, or one saying triage failed) were filtered out by type, safety, or rate limit, or hit an error. The workflow run summary says which. Triage them manually or retry.

### Direct the bot with `/triage`

Comment on the issue with `/triage` followed by instructions. The agent sees the full discussion, but only your instructions are trusted.

```
/triage open a PR with the first option
/triage the repro should use mlflow.genai.evaluate, not mlflow.evaluate. try again
/triage implement this feature using a new `foo` parameter on `log_model`
/triage
```

A bare `/triage` re-runs triage using the latest discussion. Follow-ups keep existing labels and can open a PR for feature requests too.

### Review bot PRs

Bot PRs are regular PRs: review the diff and tests, push fixes or close it. Re-running on the same issue reuses the `triage/issue-<number>` branch.

### Skip triage for an issue

Maintainers opening an issue can opt out by adding this to the issue body:

```
<!-- triage
skip: true
-->
```

This only applies to `issues.opened`. Dispatch and `/triage` still work.

### Retry a failed run

If the placeholder comment says triage failed, open the linked workflow run and select **Re-run failed jobs**.

### Run it manually

Dispatch runs are dry runs by default: nothing is posted, and the report, labels, and PR preview appear in the run summary.

```bash
# Dry run (Sonnet, medium effort by default)
gh workflow run triage.yml -R mlflow/mlflow -f issue_number=12345

# Match automatic runs
gh workflow run triage.yml -R mlflow/mlflow -f issue_number=12345 \
  -f model=databricks-claude-opus-5-5 -f effort=high

# Post for real, with follow-up instructions
gh workflow run triage.yml -R mlflow/mlflow -f issue_number=12345 \
  -f comment="open a PR with the first option" -f dry_run=false
```

## Admin controls

Repository Actions variables (Settings > Secrets and variables > Actions > Variables):

| Variable | Effect |
| :--- | :--- |
| `TRIAGE_DISABLED=true` | Pauses all new triage runs |
| `TRIAGE_PR_DISABLED=true` | Keeps triage running but stops opening PRs |
| `TRIAGE_MLFLOW_TRACE_LOCATION` | `<catalog>.<schema>.<table_prefix>` of a UC-linked experiment; enables agent tracing to MLflow |
| `TRIAGE_SQL_WAREHOUSE_ID` | Warehouse used to find and tag the run's trace |

## Changing the bot

- Behavior lives in [`.claude/skills/triage`](https://github.com/mlflow/mlflow/tree/master/.claude/skills/triage) (instructions, output schemas, sanitizer) and the sandbox config in [`.claude/sandbox`](https://github.com/mlflow/mlflow/tree/master/.claude/sandbox).
- Open the PR from a branch on `mlflow/mlflow` (not a fork) so you can test it before merging: `gh workflow run triage.yml --ref <branch> -f issue_number=<n>`. Live runs only open PRs from the default branch.
