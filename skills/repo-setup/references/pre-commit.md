# Pre-commit hooks

## Inspect first

Read `.pre-commit-config.yaml` if present. For each hook, note whether it's still relevant, whether `rev` is frozen to a commit, and whether its config lives where the repo keeps tool config (usually `pyproject.toml`). Check whether CI runs pre-commit (see [github-actions.md](github-actions.md)).

## Install

```sh
uv tool install pre-commit --with pre-commit-uv
pre-commit install
```

`pre-commit-uv` makes pre-commit use uv to build Python hook environments, which is much faster ([background](https://adamj.eu/tech/2025/05/07/pre-commit-install-uv/)). Installing with `uv tool` also keeps pre-commit isolated, so changing the active Python version (e.g., with pyenv) doesn't break it.

If pre-commit is already installed another way (pyenv, pipx), check for `pre-commit-uv` in the same environment (`uv tool list --show-with`, `pipx list --include-injected`, or `pip show pre-commit-uv` in the pyenv Python that provides `pre-commit`). If it's there, keep the existing install. Only suggest reinstalling with `uv tool install` if it's missing, and explain what that adds.

Put the two commands above in the README's contributor setup. Replace any manual Ruff (or other linter) commands in the README with these instructions and `pre-commit run --all-files`.

## Hook menu

Offer hooks that match the repo's files; don't add everything.

| Hook | Use when | Notes |
|---|---|---|
| [ruff-pre-commit](https://github.com/astral-sh/ruff-pre-commit) (`ruff-check`, `ruff-format`) | Python | Config in `pyproject.toml` |
| [mdformat](https://github.com/hukkin/mdformat) | Markdown | Add `mdformat-pyproject` and `mdformat-frontmatter` as `additional_dependencies`; config in `pyproject.toml` |
| [yamlfmt](https://github.com/google/yamlfmt) | YAML (workflows, Ansible) | Can't read `pyproject.toml`; needs its own `yamlfmt.yml` (see below) |
| [codespell](https://github.com/codespell-project/codespell) | Most repos | Spell checking; add generated file types to `exclude_types` if needed |
| [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) | Most repos | `check-merge-conflict`, `check-toml`, `check-yaml`, `trailing-whitespace` (exclude files as needed), `name-tests-test` (with `--pytest-test-first` for `test_*.py`) |
| [uv-pre-commit](https://github.com/astral-sh/uv-pre-commit) (`uv-lock`) | Has `uv.lock` | Keeps the lockfile in sync with `pyproject.toml` |
| [action-validator](https://github.com/mpalmer/action-validator) | Has GitHub workflows | Validates workflow syntax; add in the GitHub Actions topic (see below) |
| [zizmor](https://github.com/zizmorcore/zizmor-pre-commit) | Has GitHub workflows | Security static analysis for workflows; add in the GitHub Actions topic (see below) |
| [skill-validator](https://github.com/agent-ecosystem/skill-validator) | Agent skills repos | `args: [check, --strict, skills/]` |

**Workflow-linting hooks** (`action-validator`, `zizmor`): add these as part of the [GitHub Actions](github-actions.md) topic, together with workflow hardening. Added here, zizmor fails on existing unhardened workflows (unpinned actions, missing `permissions`), and the pre-commit topic can't be committed on its own.

### Ruff rules

Ruff's defaults (`E4`, `E7`, `E9`, `F`) are minimal. Offer extended rules in `pyproject.toml`, keeping only those that fit the repo:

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

By stack (check imports and dependencies; leave out rules for libraries the project doesn't use):

| Rules | Add when |
|---|---|
| `DJ` (flake8-django) | Django apps (add by default): e.g., missing `__str__`, `null=True` on text fields |
| `NPY` (numpy-specific) | Code imports numpy directly |
| `PD` (pandas-vet) | Code uses pandas. Ruff has no polars rules. |

On an existing repo, run `ruff check --statistics` with the proposed rules first and show the counts. Many findings are auto-fixable (`--fix`), but put those fixes in a separate commit from the config change, and ask before using `--unsafe-fixes`. For marimo notebooks, add per-file ignores for `B018` and `PLR1711` if those rules are enabled (see [project.md](project.md)).

### yamlfmt config

yamlfmt only reads its own config file (`.yamlfmt`, `yamlfmt.yml`, or one passed with `-conf`), not `pyproject.toml`. Team config (from [piffle](https://github.com/Princeton-CDH/piffle/blob/main/yamlfmt.yml)), in `yamlfmt.yml`:

```yaml
formatter:
  retain_line_breaks_single: true
  pad_line_comments: 2
  scan_folded_as_literal: true
```

### Vendored and generated files

Exclude vendored or third-party folders for all hooks with a top-level `exclude:` in `.pre-commit-config.yaml`, rather than per hook:

```yaml
exclude: ^vendor/
```

### Other notes

For Django or marimo projects, Ruff covers Python formatting; don't add separate tools unless the repo already uses them. For marimo notebooks, add a local hook that runs marimo's own checks:

```yaml
- repo: local
  hooks:
    - id: marimo-check
      name: Check marimo notebook
      entry: uv run marimo check --fix
      language: system
      files: ^notebook\.py$
```

## Pin and update

Freeze hooks to commit SHAs so a moved tag can't change what runs:

```sh
pre-commit autoupdate --freeze
```

This writes `rev: <sha>  # frozen: v1.2.3`. Dependabot can then keep frozen hooks updated and supports a cooldown (see [dependabot.md](dependabot.md)); `pre-commit autoupdate` itself has none.

`--freeze` also updates each hook to its latest release. When moving an existing hook from a tag to a frozen SHA, say whether its version changed (e.g., skill-validator v1.6.2 → v1.8.0), since a newer version may be stricter and flag new issues. Note it in the PR's "what reviewers should check" list.

## Verify

```sh
pre-commit run --all-files
```

When setting up, run it twice. mdformat and yamlfmt reformat files added in the same setup, including `.pre-commit-config.yaml` itself, so the first run fails after changing files. Stage those changes and run again; the second run should pass.

On an existing repo, a new formatter may touch many files. Offer to put the mass reformat in its own commit, and optionally list it in `.git-blame-ignore-revs`.

## Examples

- Full hook menu, frozen, including marimo and zizmor: [abcbooks](https://github.com/Princeton-CDH/abcbooks/blob/main/.pre-commit-config.yaml)
- Django app with vendored config excluded and Ruff `DJ` rules: [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
