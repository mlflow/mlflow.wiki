# Proposal: PR docs previews using **Amazon S3 + CloudFront**, authenticated & automated with **OIDC‑based GitHub Actions**

## 1. Goals

- **Every pull‑request builds and publishes its own Docusaurus site** so reviewers can click a link like [https://pr‑123.docs.mlflow.org](https://pr‑123.docs.mlflow.org).
- **Zero long‑lived AWS secrets** – GitHub Actions assumes an IAM role via OIDC.
- **Fast, inexpensive, and self‑cleaning**, suitable for a public repo.

---

## 2. High‑level architecture

```mermaid
sequenceDiagram
    participant Dev as Contributor / Maintainer
    participant GH as GitHub Actions
    participant IAM as IAM Role (mlflow-docs-preview-ci)
    participant S3 as S3 Bucket (mlflow-docs-preview)
    participant CF as CloudFront (*.docs.mlflow.org)

    %% Deployment pathway
    Dev->>GH: Open / update PR
    GH->>IAM: assumeRole (deploy)
    GH->>S3: Upload static site (pr-123)
    GH->>CF: Invalidate cache (deploy)

    %% Post‑PR cleanup pathway
    Dev->>GH: Close / merge PR
    GH->>IAM: assumeRole (cleanup)
    GH->>S3: Delete static site (pr-123)
    GH->>CF: Invalidate cache (cleanup)
```

- **One bucket** (`mlflow-docs-preview`) holds all previews under the prefix `pr-<number>/`.
- **One CloudFront distribution** serves `*.docs.mlflow.org`, backed by that bucket. A wildcard ACM certificate secures HTTPS.
- Object invalidation happens instantly for each PR build.

---

## 3. AWS resources & configuration

| Resource                              | Key settings                                                                   | Notes                                                                                                           |
| ------------------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| **S3 bucket** `mlflow-docs-preview`   | `private` ACL, static‑site hosting _off_                                       | Only CloudFront can read via Origin Access Control (OAC)                                                        |
| **CloudFront distribution**           | Origin: above bucket; Alt‑Domain: `*.docs.mlflow.org`                          | Optional Lambda\@Edge to rewrite `/` → `/index.html` per prefix                                                 |
| **ACM certificate**                   | `*.docs.mlflow.org`                                                            | Must be issued in **us‑east‑1** for CloudFront                                                                  |
| **IAM role** `mlflow-docs-preview-ci` | `sts:AssumeRoleWithWebIdentity` trust on `token.actions.githubusercontent.com` | Policy grants `s3:PutObject`, `s3:DeleteObject`, `cloudfront:CreateInvalidation` limited to the bucket & distro |
| **Route 53 record**                   | `*.docs.mlflow.org` **CNAME** → CloudFront domain                              | No per‑PR DNS changes needed                                                                                    |

---

## 4. GitHub Actions workflows (isolated build & deploy)

### 4.1 Build only (`.github/workflows/docs-build.yml`)

```yaml
name: Docs – Build

on:
  pull_request:
    types: [opened, synchronize, reopened]
    paths:
      - "docs/**"
      - "website/**"

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "yarn"

      - name: Install & build Docusaurus
        run: |
          yarn install --frozen-lockfile
          yarn build

      - name: Upload static site artifact
        uses: actions/upload-artifact@v4
        with:
          name: docs-site
          path: build/
```

_No AWS credentials are exposed in this workflow._

---

### 4.2 Deploy only (`.github/workflows/docs-deploy.yml`)

```yaml
name: Docs – Deploy to S3/CloudFront

on:
  workflow_run:
    workflows: ["Docs – Build"]
    types: [completed]

jobs:
  deploy:
    if: |
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.event == 'pull_request'
    runs-on: ubuntu-latest
    permissions:
      id-token: write # OIDC for AWS STS
      contents: read # needed to fetch the PR SHA
      actions: read # download artifact

    steps:
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: docs-site

      - name: Configure AWS creds via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<account-id>:role/mlflow-docs-preview-ci
          aws-region: us-east-1

      - name: Sync site to S3
        run: |
          aws s3 sync docs-site/ s3://mlflow-docs-preview/pr-${{ github.event.workflow_run.pull_requests[0].number }}/ --delete

      - name: Invalidate CloudFront cache
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CF_DISTRIBUTION_ID }} \
            --paths "/pr-${{ github.event.workflow_run.pull_requests[0].number }}/*"
```

_AWS credentials are only available in the **deploy** workflow, reducing attack surface._

---

### 4.3 Cleanup (`.github/workflows/docs-preview-cleanup.yml`)

````yaml
name: Docs – Cleanup Preview

on:
  pull_request_target:
    types: [closed]

jobs:
  cleanup:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read

    steps:
      - name: Configure AWS creds via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<account-id>:role/mlflow-docs-preview-ci
          aws-region: us-east-1

      - name: Remove preview prefix from S3
        run: |
          aws s3 rm s3://mlflow-docs-preview/pr-${{ github.event.number }}/ --recursive

      - name: Invalidate CloudFront cache
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CF_DISTRIBUTION_ID }} \
            --paths "/pr-${{ github.event.number }}/*"
```yaml
name: Docs – Cleanup Preview

on:
  pull_request:
    types: [closed]

jobs:
  cleanup:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read

    steps:
      - name: Configure AWS creds via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<account-id>:role/mlflow-docs-preview-ci
          aws-region: us-east-1

      - name: Remove preview prefix from S3
        run: |
          aws s3 rm s3://mlflow-docs-preview/pr-${{ github.event.number }}/ --recursive

      - name: Invalidate CloudFront cache
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CF_DISTRIBUTION_ID }} \
            --paths "/pr-${{ github.event.number }}/*"
````

---

### 4.4 Workflow overview

```mermaid
flowchart TD
  subgraph PR[Pull Request]
  end
  PR -->|triggers| Build([Build Workflow])
  Build -->|artifact| Deploy([Deploy Workflow])
  Deploy --> S3Sync[Sync S3 & Invalidate CF]
  PR -->|"closed"| Cleanup([Cleanup Workflow])
  Cleanup --> Purge[Purge S3 + CF]
```

## 5. URL strategy. URL strategy

- **Sub‑domain per PR** keeps cache keys predictable:
  `https://pr-123.docs.mlflow.org` → S3 prefix `pr‑123/` (origin‑path rewrite).
- Mainline branches can reserve permanent URLs (e.g., `https://main.docs.mlflow.org` or simply `https://docs.mlflow.org`).

---

## 6. Security considerations

- **Principle of least privilege** in the IAM policy; limit actions to the single bucket and distribution.
- **Public read‑only**: Preview sites are intended for any OSS reviewer. If private previews are needed, add CloudFront Signed URLs or basic‑auth header rules.
- Full audit trail via CloudTrail plus GitHub run logs.

---
