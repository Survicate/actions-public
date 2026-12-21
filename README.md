# Actions (public)

Reusable GitHub Actions workflows from Survicate that public repositories can call. A public repository cannot call a workflow from a private one, so shared checks for public repositories live here.

# Semgrep

Reusable workflow that scans the whole repository with [Semgrep CE](https://semgrep.dev/docs/) and fails on findings. It skips draft pull requests. The image version lives in [semgrep/semgrep-image](semgrep/semgrep-image), pinned by digest. A weekly workflow opens a pull request that bumps it.

Call it from a repository with one job named `semgrep`, so the check name is `semgrep / scan`. Pin the commit SHA and keep `ready_for_review` in `types`, otherwise a pull request opened as a draft keeps a skipped check and merges unscanned:

```yaml
name: Semgrep CE scan

on:
  pull_request:
    types:
      - opened
      - synchronize
      - reopened
      - ready_for_review
  workflow_dispatch:
  push:
    branches:
      - development

permissions:
  contents: read

jobs:
  semgrep:
    uses: Survicate/actions-public/.github/workflows/semgrep.yaml@<commit sha> # <release>
```

The job id `scan` is part of the required check name. Do not rename it. Two custom rules in [semgrep/rules](semgrep/rules) fail a caller that does not pin a commit SHA or lacks `ready_for_review`.

To silence a finding, prefer a fix. Otherwise put `nosemgrep: <rule-id>` and a reason on the flagged line, or list a path in a `.semgrepignore` file in the repository root.

# Releasing

A merge into `development` that changes `semgrep/` or the shared workflow creates a release by itself. That covers an image bump and a change to a workflow or rule.

- [semgrep-release](.github/workflows/semgrep-release.yaml) adds one to the minor part of the latest `X.Y.Z` tag, for example `1.0.0` to `1.1.0`. If no tag exists, it creates `1.0.0`.
- The same workflow moves the major version tag, for example `v1`. A release that a workflow creates with `GITHUB_TOKEN` does not run [update-major-version-tag](.github/workflows/update-major-version-tag.yml).
- Dependabot in each caller then proposes the new commit SHA after its cooldown.

For a change outside `semgrep/`, create the release by hand. Use the next tag, your own account, and the GitHub UI or `gh release create`. A release made by hand runs `update-major-version-tag`.
