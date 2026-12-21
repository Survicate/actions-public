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

Create a release after each merge that callers should get. That covers an image bump and a change to a workflow or rule.

- Create the release from `development` with the next tag, for example `1.0.0`.
- Use your own account, in the GitHub UI or with `gh release create`. A release that a workflow creates with `GITHUB_TOKEN` does not run the tag workflow.
- The release runs [update-major-version-tag](.github/workflows/update-major-version-tag.yml), which moves the major version tag, for example `v1`.
- Dependabot in each caller then proposes the new commit SHA after its cooldown.

After a pull request that changes `semgrep/` or the shared workflow merges into `development`, [semgrep-release-reminder](.github/workflows/semgrep-release-reminder.yaml) comments on it. The comment mentions the person who merged and suggests the next tag.
