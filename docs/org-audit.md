# Org audit tooling (planned)

Plan for maintainer scripts that report on repository setup across the Princeton-CDH GitHub org. Not yet built; this document is the brief for a future session.

## Why

- See what the org actually uses (pre-commit hooks, workflows, Dependabot, branching model, rulesets) before setting defaults in the [repo-setup](repo-setup.md) skill
- Find good example repos to link from the skill's reference pages
- Track drift and find repos that could use the skill

## Design

A single Python command with subcommands. Dependencies go in a minimal `pyproject.toml` at the repo root. It has no `[build-system]`, so it isn't an installable package; uv treats it as a virtual project and installs only the dependencies:

```toml
[project]
name = "cdh-skills"
version = "0"
requires-python = ">=3.11"
dependencies = ["pyyaml"]
```

uv is recommended, since our other projects use it, but optional. Commit `uv.lock` so uv installs are reproducible:

```sh
# uv (recommended)
uv sync

# pip (older pip can't install dependencies only from pyproject.toml, so name them)
python -m venv .venv && source .venv/bin/activate
pip install pyyaml
```

Scripts start with `#!/usr/bin/env python3`, are committed executable, and use no inline script metadata, so any of these work:

```sh
uv run scripts/org_audit.py precommit Princeton-CDH -o precommit.csv
python scripts/org_audit.py workflows Princeton-CDH    # venv active
./scripts/org_audit.py summary Princeton-CDH           # venv active; one row per repo
```

Keep dependencies to the standard library plus PyYAML where possible, so the pip instructions stay a one-liner. If the tool grows or should be installable from git (`pipx`/`uv tool install`), switch to a real package with a `[build-system]` and an `org-audit` entry point.

Why Python rather than Bash: the checks parse YAML (`.pre-commit-config.yaml`, workflows, `dependabot.yml`) as well as API JSON, and share logic that would otherwise be duplicated across scripts.

- **Shared core:** list repos (non-archived; optional language filter), read a file at a ref without cloning, treat HTTP 404 as "absent" but fail on other errors, write CSV (default) or Markdown.
- **GitHub access:** call `gh api` via subprocess, so existing `gh auth login` sessions work with no token handling.
- **Read-only:** never change repositories or settings.
- **One small function per check**, so per-repo checks can later be reused by the skill to inventory the current repo. Org-wide tooling stays in the top-level `scripts/` (maintainers only); anything the skill needs at runtime goes in `skills/repo-setup/scripts/`.

## Checks

| Subcommand | Reports |
|---|---|
| `precommit` | One row per hook: repo, hook repo, `rev`, frozen or not, hook ids |
| `workflows` | Workflow and job names, triggers, path filters, pinned actions, `permissions`, `concurrency`, whether CI runs pre-commit |
| `dependabot` | Ecosystems, schedule, grouping, cooldown |
| `branching` | `develop` exists, `.gitflow` present → classic / GitHub flow guess |
| `rulesets` | Rulesets, targets, required checks; legacy branch protection (needs admin) |
| `summary` | One row per repo combining the above |

## Conventions

Follow the existing scripts in `cdh-ansible` ([PR #578](https://github.com/Princeton-CDH/cdh-ansible/pull/578)): `-o` for an output file, CSV to stdout by default, progress to stderr, fetch the repo list before writing output so failures aren't mistaken for empty results.

## When built

- Add the minimal `pyproject.toml`; add `.venv/` to `.gitignore` and commit `uv.lock`
- Add Ruff to this repo's pre-commit config
- Document usage in the README
- Decide separately whether to move the `cdh-ansible` scan scripts here
