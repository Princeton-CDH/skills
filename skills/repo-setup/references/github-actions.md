# GitHub Actions

## Inspect first

List `.github/workflows/`. For each workflow note: triggers and path filters, job names (these become status check names for [rulesets](rulesets.md)), whether actions are pinned to SHAs, `permissions`, `concurrency`, and whether checks duplicate tool versions that pre-commit already defines.

## Workflows to offer

Offer only what fits the repo; ask before adding each.

### Checks (pre-commit)

Run the same pre-commit config contributors use, so versions and flags live in one place:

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
      - run: uvx --with pre-commit-uv pre-commit run --all-files
```

Look up current SHAs rather than copying them from examples (e.g., `git ls-remote --tags https://github.com/actions/checkout`).

### Unit tests (uv)

Install test dependencies without the `dev` group. `uv sync` includes `dev` by default, and `uv run` re-syncs, which can undo earlier installs; these env vars change both defaults:

```yaml
env:
  UV_NO_DEV: 1   # don't include the dev dependency group
  UV_NO_SYNC: 1  # don't let `uv run` re-sync the environment

steps:
  # checkout, setup-uv
  - run: uv sync --extra test   # or --group test; match the repo
  - run: uv run pytest
```

Use the test command and Python version the repo already uses (`.python-version` is the usual source). Django apps may need a database service; follow existing CDH Django workflows.

### marimo notebooks

**Check** on PRs and pushes to `main`: lint the notebook and confirm it still exports.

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

If pre-commit already runs Ruff, run pre-commit here instead of repeating Ruff.

**Publish** to GitHub Pages on push to `main` (and `workflow_dispatch`): a `build` job exports to `build/` and uploads with `actions/upload-pages-artifact`; a `deploy` job uses `actions/deploy-pages` with `environment: github-pages` and job-level `permissions: {pages: write, id-token: write}`. Use `concurrency: {group: pages, cancel-in-progress: false}` so a deployment in progress isn't cancelled. Pages must be set to deploy from GitHub Actions (Settings → Pages); that's a remote setting, so confirm first:

```sh
gh api repos/{owner}/{repo}/pages --method POST -f build_type=workflow
```

Use `--mode run` instead of `--mode edit` if readers shouldn't see or edit code.

### CodeQL

Check whether CodeQL default setup is already enabled (`gh api repos/{owner}/{repo}/code-scanning/default-setup`). Default setup needs no workflow file and is the simplest option; enabling it is a remote change, so confirm first. Use an advanced workflow only if the repo needs custom configuration.

## Hardening

- **Pin actions to full commit SHAs** with a version comment (`@<sha> # v4.2.0`); Dependabot updates both. A repo setting can require SHA pinning (see [rulesets.md](rulesets.md)).
- **Set minimal `permissions`** at the workflow or job level, usually `contents: read`; `permissions: {}` grants none. Unlisted permissions default to none once a block exists. Dependabot flags workflows without one. [Reference](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions).
- **Add `concurrency`** to cancel superseded runs on the same branch, as in the example above.
- **Avoid path filters on workflows that provide required checks**; a skipped required check stays pending and blocks merging.
- Run [zizmor](https://github.com/zizmorcore/zizmor) (via pre-commit) to catch common workflow security issues.

## Writing tips

- Job-level `if:` can omit `${{ }}` except when the expression starts with `!`.
- References: [contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts), [event payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads).

## Verify

Run pre-commit (with `action-validator`/`zizmor` if configured). After pushing, check runs with `gh run list` / `gh run view`.

## Examples

- marimo check and Pages publish: [abcbooks](https://github.com/Princeton-CDH/abcbooks/tree/main/.github/workflows)
- Python package unit tests (uv, version/resolution matrix, Codecov) and git-flow PR branch checks: [spanerr](https://github.com/Princeton-CDH/spanerr/tree/main/.github/workflows)
