# .github

Shared files for my repositories.

| File | What it is | How a repo gets it |
|---|---|---|
| [README-TEMPLATE.md](README-TEMPLATE.md) | Section order for project READMEs | Copy it by hand |
| [.github/workflows/gitleaks.yml](.github/workflows/gitleaks.yml) | Secret scan | Calls it (below) |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability | Automatic, if the repo has none |
| [PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md) | Pull request description | Automatic, if the repo has none |

## Use the secret scan

Replace the repo's `.github/workflows/gitleaks.yml` with this, pinning a commit of this repo:

```yaml
name: gitleaks
on:
  push:
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  secrets:
    uses: vikasdubeyyy/.github/.github/workflows/gitleaks.yml@<commit-sha>
```

A push or pull request scans only the new commits. Running the workflow by hand scans all history.

The check is then reported as `secrets / scan`, not `scan`. In a repo whose branch rules require
`scan`, change the rule at the same time, or pull requests will wait for a check that never runs.
