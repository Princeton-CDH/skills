# GitHub Actions

## Inspect first

For each workflow in `.github/workflows/`, note: triggers and path filters, job names (these become required-check names; keep them short), SHA pinning, `permissions`, `concurrency`, and duplicated tool versions that pre-commit already defines.

## Workflows to offer

Offer only what fits; ask before adding each.

### Checks (pre-commit)

```yaml
name: Check
on:
  pull_request:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  pre-commit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha> # vX.Y.Z
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@<sha> # vX.Y.Z
      - run: uvx --with pre-commit-uv pre-commit run --all-files --show-diff-on-failure
```

Look up current SHAs (e.g., `git ls-remote --tags https://github.com/actions/checkout`); don't copy them from examples.

### Unit tests (uv)

```yaml
env:
  UV_NO_DEV: 1   # don't include the dev dependency group
  UV_NO_SYNC: 1  # don't let `uv run` re-sync the environment

steps:
  # checkout, setup-uv
  - run: uv sync --extra test   # or --group test; match the repo
  - run: uv run pytest
```

Use the repo's test command and `.python-version`. Django apps may need a database service; follow existing CDH Django workflows.

### marimo notebooks

**Check** on PRs and pushes to `main`:

```yaml
steps:
  # checkout (persist-credentials: false), setup-uv
  - run: uv sync --locked
  - name: Check notebook and Python
    run: |
      uv run --locked marimo check notebook.py
      uv run --locked ruff check .
      uv run --locked ruff format --check .
  - name: Check HTML+WASM export
    run: uv run --locked marimo export html-wasm --mode edit notebook.py -o build/index.html
```

If pre-commit already runs Ruff, run pre-commit instead.

**Publish** to Pages on push to `main` and `workflow_dispatch`:

- `build` job: export to `build/`, upload with `actions/upload-pages-artifact`.
- `deploy` job: `actions/deploy-pages`, `environment: github-pages`, `permissions: {pages: write, id-token: write}`.
- `concurrency: {group: pages, cancel-in-progress: false}`.
- `--mode run` instead of `--mode edit` to hide code.
- **(remote)** Set Pages to deploy from Actions: `gh api repos/{owner}/{repo}/pages --method POST -f build_type=workflow`

### git-flow PR branch check (classic only, optional)

Rulesets can't restrict a PR's source branch. This fails PRs into `main` unless from `release/`/`hotfix/`, and into `develop` unless from `feature/`, `bugfix/`, `dependabot/`, or `main`. Copy and adapt [spanerr's `pr-check.yml`](https://github.com/Princeton-CDH/spanerr/blob/main/.github/workflows/pr-check.yml) (no checkout, `permissions: {}`, `github.head_ref` via `env`). Job name: `gitflow-branches`.

Tradeoff: catches wrong-base PRs, but rejects other branch names (add prefixes the team uses). Blocks merging only if required in a ruleset. Keep it separate from the changelog check.

### Changelog check

Only once a changelog exists. Fails PRs into `develop`/`main` unless the changelog changed or the PR has a `no changelog` label. Copy and adapt [spanerr's `changelog.yml`](https://github.com/Princeton-CDH/spanerr/blob/main/.github/workflows/changelog.yml):

- Trigger on `pull_request` types `opened, synchronize, reopened, labeled, unlabeled`.
- Checkout with `fetch-depth: 0`; `git diff --exit-code "origin/${BASE_REF}" -- CHANGELOG.md`.
- Pass `github.base_ref` and the label check via `env`, not inline (zizmor flags injection).

**Don't make it required**: it would block Dependabot and post-release PRs.

**(remote)** Create the label if missing:

```sh
gh label list --search "no changelog" --json name --jq '.[].name' | grep -qx "no changelog" \
  || gh label create "no changelog" --color ededed --description "Changes not user-visible; skip the changelog check"
```

### CodeQL

Check: `gh api repos/{owner}/{repo}/code-scanning/default-setup`. Offer one (never both; they conflict):

- **Default setup (remote):** enabled in repo settings, no file. Simplest.
- **Workflow file:** GitHub's "CodeQL Advanced" template as `.github/workflows/codeql.yml`, `name: CodeQL`. Strip comments, pin SHAs, minimal `permissions`. Matrix `actions` and `python` with `build-mode: none`; job name `codeql (${{ matrix.language }})`. Add `python` only once there's Python code.

## Hardening

- Pin actions to full SHAs with a version comment (`@<sha> # v4.2.0`).
- Minimal `permissions` (usually `contents: read`; `{}` for none).
- `concurrency` to cancel superseded runs.
- No path filters on workflows that provide required checks (skipped required checks block merging).
- `persist-credentials: false` on checkout.

### Workflow-linting hooks

Add `action-validator` and `zizmor` to `.pre-commit-config.yaml` in this topic, in this order: harden existing workflows → add hooks → `pre-commit autoupdate --freeze` → `pre-commit run --all-files`. Adding them before hardening makes zizmor fail.

## Verify

Run pre-commit. After pushing: `gh run list`, `gh run view`. If no checks appear on a PR, check for merge conflicts (`gh pr view <n> --json mergeable,mergeStateStatus`); `pull_request` workflows don't run on unmergeable PRs.

Tips: job-level `if:` can omit `${{ }}` unless it starts with `!`. References: [contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts), [event payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads).

## Examples

- marimo check and Pages publish: [abcbooks](https://github.com/Princeton-CDH/abcbooks/tree/main/.github/workflows)
- Pre-commit check, CodeQL, git-flow branch check (Django): [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
- Unit tests (uv, matrix, Codecov), changelog check, branch check: [spanerr](https://github.com/Princeton-CDH/spanerr/tree/main/.github/workflows)
