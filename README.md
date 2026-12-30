# org-workflows

Nine reusable GitHub Actions workflows: secret scans, dependency scans, CodeQL, pre-commit, releases. The logic lives here once. Each repo that wants it carries a file this short:

```yaml
# .github/workflows/org-gitleaks.yml
name: org-gitleaks
on:
  pull_request:
  workflow_dispatch:
permissions: read-all
jobs:
  gitleaks:
    uses: gr8monk3ys/org-workflows/.github/workflows/reusable-gitleaks.yml@1f50435c22f11838acaac1c86f0de8a46078e865
```

Two lines in it matter more than they look:

- **The SHA.** A reusable workflow runs with the caller's permissions, so with a branch or a tag, a later push here changes what your repo executes. Pin the full commit. Dependabot's `github-actions` ecosystem bumps it like any other action.
- **The permissions.** If the caller grants less than the workflow asks for, GitHub refuses the run at startup, with no logs.

## The workflows

| `reusable-*.yml` | What it does | Fails the build? | Permissions |
| --- | --- | --- | --- |
| `gitleaks` | Secret scan. A pull request scans only the commits it adds; any other event scans the full history. | on any finding | `read-all` |
| `trufflehog` | Secret scan that reports only secrets TruffleHog could verify. | on a verified secret | `read-all` |
| `zizmor` | Checks your own workflows: unpinned actions, untrusted text in `run`, broad permissions. | on high severity | `contents: read` |
| `codeql` | CodeQL, with the languages detected from your files. | no, it reports | `actions: read`, `contents: read`, `security-events: write` |
| `osv` | Known vulnerabilities in your dependencies. | no, it reports | same as `codeql` |
| `trivy` | Filesystem scan, high and critical, fixable only. | no, it reports | `read-all` |
| `precommit` | Runs your `pre-commit` config. Skips if there is none. | on a failing hook | `read-all` |
| `ci-tests-minimum` | Runs the tests it can without installing anything. See below. | on a failing test | `read-all` |
| `release-please` | Release pull requests and tags. | no | `contents`, `issues` and `pull-requests`, all `write` |

`ci-tests-minimum` never installs dependencies. In practice that means `go test` and `cargo test` run, while Node and Python tests are skipped with a green tick unless `node_modules` or pytest is already there. Do not make it the required check of a Node or Python repo.

<details>
<summary>Inputs: codeql and release-please</summary>

**codeql**

| Input | Default | Meaning |
| --- | --- | --- |
| `languages` | detected | Python and JavaScript/TypeScript are found from tracked files, and the scan skips cleanly if neither is there. Pass a comma-separated list for anything else. |
| `upload` | `always` | `always`, `failure-only` or `never`. Private repos on a personal account cannot use code scanning, so pass `never`. The SARIF is then kept for 30 days as the `codeql-sarif` artifact and the finding count goes in the job summary. |

```yaml
name: org-codeql
on:
  workflow_dispatch:
  schedule:
    - cron: "23 9 3 * *"
permissions:
  actions: read
  contents: read
  security-events: write
jobs:
  codeql:
    uses: gr8monk3ys/org-workflows/.github/workflows/reusable-codeql.yml@1f50435c22f11838acaac1c86f0de8a46078e865
    with:
      languages: python
```

**release-please**

| Input or secret | Default | Meaning |
| --- | --- | --- |
| `bump-minor-pre-major` | `true` | Below 1.0.0, a breaking change bumps the minor version. Ignored when the repo has its own `release-please-config.json`. |
| `release-token` (secret) | none | A personal access token. Without it, GitHub starts no checks on the release pull request, and a repo that requires checks can never merge it. |

It also needs the repo setting *Allow GitHub Actions to create and approve pull requests*. That was off in 20 of my 22 repos, and every run died at the same step.

</details>

<details>
<summary>gitleaks: allowing a fixture, and catching secrets before the commit</summary>

Your repo's own `.gitleaks.toml` and `.gitleaksignore` are honoured. [docs/pre-commit-gitleaks.md](docs/pre-commit-gitleaks.md) sets up the same scan as a local hook, which catches a secret while removing it is still free.

</details>

## Why this repo is public

A private repo can share its workflows only inside one *organization*, and a personal account is not one. When these files were private, every job that called them died at startup, with no logs, for a month before I found the cause. Public is the only place that works for both my account and my organization.

## Minutes

Private repos on the free plan share about 2,000 Actions minutes a month. Public repos are unlimited. My callers run most scans monthly and on demand, and only the ones worth blocking a merge for on every pull request. A run that dies in 2 to 5 seconds with no logs may be out of minutes, not broken.

## Changing a workflow

Run `./scripts/verify` (needs `actionlint`, `shellcheck` and PyYAML), merge, then bump the SHA in each caller. Dependabot opens those pull requests.

Before you make a check required, copy its name from the head of a pull request, not from the default branch. Names differ between `push` and `pull_request`, and requiring one that never fires on a pull request blocks every merge.

## License

GPL-3.0-or-later, see [LICENSE](LICENSE).
