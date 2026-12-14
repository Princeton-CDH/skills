# Pre-commit hooks

## Inspect first

Read `.pre-commit-config.yaml`. Per hook: still relevant? `rev` frozen to a SHA? Config where the repo keeps tool config (usually `pyproject.toml`)? Does CI run pre-commit?

## Install

```sh
uv tool install pre-commit --with pre-commit-uv
pre-commit install
```

`pre-commit-uv` builds hook environments with uv (much faster); `uv tool` keeps pre-commit isolated from the active Python.

If pre-commit is installed another way (pipx, pyenv), keep it if `pre-commit-uv` is already present (`uv tool list --show-with`, `pipx list --include-injected`, `pip show pre-commit-uv`); otherwise suggest the command above.

Put these commands and `pre-commit run --all-files` in the README, replacing any manual linter commands.

## Hook menu

Offer only hooks that match the repo's files.

| Hook | Use when | Notes |
|---|---|---|
| [ruff-pre-commit](https://github.com/astral-sh/ruff-pre-commit) (`ruff-check`, `ruff-format`) | Python | Config in `pyproject.toml` |
| [mdformat](https://github.com/hukkin/mdformat) | Markdown | `additional_dependencies`: `mdformat-pyproject`, `mdformat-frontmatter` |
| [yamlfmt](https://github.com/google/yamlfmt) | YAML | Needs its own `yamlfmt.yml` (below) |
| [codespell](https://github.com/codespell-project/codespell) | Most repos | Add generated types to `exclude_types` if needed |
| [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) | Most repos | `check-merge-conflict`, `check-toml`, `check-yaml`, `trailing-whitespace`, `name-tests-test` (`--pytest-test-first`) |
| [uv-pre-commit](https://github.com/astral-sh/uv-pre-commit) (`uv-lock`) | Has `uv.lock` | Keeps lockfile in sync |
| [skill-validator](https://github.com/agent-ecosystem/skill-validator) | Agent skills repos | `args: [check, --strict, skills/]` |
| [action-validator](https://github.com/mpalmer/action-validator), [zizmor](https://github.com/zizmorcore/zizmor-pre-commit) | GitHub workflows | **Not here**: add in the [GitHub Actions](github-actions.md) topic |

Exclude vendored folders once, at the top level: `exclude: ^vendor/`.

### Ruff rules

Offer extended rules, keeping only those that fit:

```toml
[tool.ruff.lint]
extend-select = [
    "B",    # flake8-bugbear: likely bugs
    "C4",   # flake8-comprehensions
    "I",    # isort: import sorting
    "PERF", # perflint: performance anti-patterns
    "PTH",  # flake8-use-pathlib
    "RUF",  # ruff-specific rules
    "SIM",  # flake8-simplify
    "UP",   # pyupgrade: modern syntax for the target Python
]
```

Add `DJ` for Django apps, `NPY` if code imports numpy, `PD` if it uses pandas.

On an existing repo, run `ruff check --statistics` with the proposed rules and show counts. Put `--fix` results in a separate commit; ask before `--unsafe-fixes`.

### yamlfmt config

`yamlfmt.yml` (team config, from [piffle](https://github.com/Princeton-CDH/piffle/blob/main/yamlfmt.yml)):

```yaml
formatter:
  retain_line_breaks_single: true
  pad_line_comments: 2
  scan_folded_as_literal: true
```

### marimo

Ruff covers formatting. Add a local hook:

```yaml
- repo: local
  hooks:
    - id: marimo-check
      name: Check marimo notebook
      entry: uv run marimo check --fix
      language: system
      files: ^notebook\.py$
```

## Pin

```sh
pre-commit autoupdate --freeze
```

Writes `rev: <sha>  # frozen: v1.2.3`; Dependabot keeps these updated. `--freeze` also bumps each hook to its latest release: report version changes (e.g., v1.6.2 → v1.8.0) for the PR's "what reviewers should check".

## Verify

```sh
pre-commit run --all-files
```

Run it twice: formatters change newly added files (including the config itself) on the first run. Stage the changes; the second run should pass.

If a new formatter touches many files, offer a separate commit, optionally listed in `.git-blame-ignore-revs`.

## Examples

- Full hook menu, frozen, with marimo and zizmor: [abcbooks](https://github.com/Princeton-CDH/abcbooks/blob/main/.pre-commit-config.yaml)
- Django app with vendored exclude and `DJ` rules: [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
