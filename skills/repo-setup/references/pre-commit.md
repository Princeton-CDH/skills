# Pre-commit hooks

## Inspect first

Read `.pre-commit-config.yaml` if present. For each hook, note whether it's still relevant, whether `rev` is frozen to a commit, and whether its config lives where the repo keeps tool config (usually `pyproject.toml`). Check whether CI runs pre-commit (see [github-actions.md](github-actions.md)).

## Install

```sh
uv tool install pre-commit --with pre-commit-uv
pre-commit install
```

`pre-commit-uv` makes pre-commit use uv to build Python hook environments, which is much faster ([background](https://adamj.eu/tech/2025/05/07/pre-commit-install-uv/)). Put these two commands in the README's contributor setup.

## Hook menu

Offer hooks that match the repo's files; don't add everything.

| Hook | Use when | Notes |
|---|---|---|
| [ruff-pre-commit](https://github.com/astral-sh/ruff-pre-commit) (`ruff-check`, `ruff-format`) | Python | Config in `pyproject.toml` |
| [mdformat](https://github.com/hukkin/mdformat) | Markdown | Add `mdformat-pyproject` and `mdformat-frontmatter` as `additional_dependencies`; config in `pyproject.toml` |
| [yamlfmt](https://github.com/google/yamlfmt) | YAML (workflows, Ansible) | Config in `yamlfmt.yml`; example: [piffle](https://github.com/Princeton-CDH/piffle/blob/main/yamlfmt.yml) |
| [codespell](https://github.com/codespell-project/codespell) | Most repos | Spell checking |
| [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) | Most repos | `check-merge-conflict`, `check-toml`, `check-yaml`, `trailing-whitespace` (exclude files as needed), `name-tests-test` (with `--pytest-test-first` for `test_*.py`) |
| [uv-pre-commit](https://github.com/astral-sh/uv-pre-commit) (`uv-lock`) | Has `uv.lock` | Keeps the lockfile in sync with `pyproject.toml` |
| [action-validator](https://github.com/mpalmer/action-validator) | Has GitHub workflows | Validates workflow syntax |
| [zizmor](https://github.com/zizmorcore/zizmor-pre-commit) | Has GitHub workflows | Security static analysis for workflows |
| [skill-validator](https://github.com/agent-ecosystem/skill-validator) | Agent skills repos | `args: [check, --strict, skills/]` |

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

Optional, by stack (check imports and dependencies; a rule set for an unused library does nothing):

| Rules | Add when |
|---|---|
| `DJ` (flake8-django) | Django apps: e.g., missing `__str__`, `null=True` on text fields |
| `NPY` (numpy-specific) | Code imports numpy directly |
| `PD` (pandas-vet) | Code uses pandas. Ruff has no polars rules. |

On an existing repo, run `ruff check --statistics` with the proposed rules first and show the counts. Many findings are auto-fixable (`--fix`), but put those fixes in a separate commit from the config change, and ask before using `--unsafe-fixes`. For marimo notebooks, add per-file ignores for `B018` and `PLR1711` if those rules are enabled (see [project.md](project.md)).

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

## Verify

```sh
pre-commit run --all-files
```

On an existing repo, a new formatter may touch many files. Offer to put the mass reformat in its own commit, and optionally list it in `.git-blame-ignore-revs`.

## Examples

- Full hook menu, frozen, including marimo and zizmor: [abcbooks](https://github.com/Princeton-CDH/abcbooks/blob/main/.pre-commit-config.yaml)
