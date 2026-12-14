# Project setup (uv)

## Inspect first

Check for `pyproject.toml`, `uv.lock`, `.python-version`, `.gitignore`, `LICENSE`, and a README development section. Older repos may use `requirements*.txt` or `setup.cfg`; offer migration to uv, don't force it.

## New Python project

```sh
uv init --package   # installable package (src/ layout)
uv init --app       # application or notebooks
uv python pin 3.14  # writes .python-version
uv add <deps>
uv add --dev ruff
uv add --group test pytest pytest-cov
```

- Ask which Python to pin; default to the latest the dependencies support.
- `.python-version` is the single source of truth (read by `uv sync` and `setup-uv`); keep `requires-python` consistent.
- Commit `uv.lock`; CI installs with `--locked`.
- Tool config (Ruff, mdformat, marimo) goes in `pyproject.toml`.
- Replace `uv init`'s placeholder `description`.
- Add `.gitignore` (`.venv/`, `__pycache__/`, `.ruff_cache/`, build output) and `LICENSE` if missing; ask which license.

## Non-Python repos (docs, skills, data)

- Skip uv, `uv.lock`, `.python-version`, and the changelog (if no releases).
- Minimal `.gitignore` (`.DS_Store`, editor files, build output).
- `pyproject.toml` only if a tool needs config there; `[tool.*]` sections only.
- README: how to contribute and run pre-commit.

## Changelog (versioned releases)

If none exists (check `CHANGELOG.md`, `CHANGELOG.rst`, `docs/changelog.rst`), add:

```markdown
# CHANGELOG

## [0.1.0] - Unreleased

- Initial release

[0.1.0]: https://github.com/<owner>/<repo>/tree/0.1.0
```

- Headings: `## [<version>] - <YYYY-MM-DD>` (`Unreleased` until known).
- One link per version at the bottom, oldest first, using the repo's tag format.
- Entries: short, user-facing, issues linked inline; group under `###` as the project grows.

Match an existing changelog's style. Example: [remarx](https://github.com/Princeton-CDH/remarx/blob/main/CHANGELOG.md). Once a changelog exists, offer the changelog check in [github-actions.md](github-actions.md).

## marimo projects

Add `marimo` as a dependency, and in `pyproject.toml`:

```toml
[tool.marimo.display]
cell_output = "below"  # output below code, like Jupyter
theme = "system"       # honor user preference, including static exports

[tool.marimo.save]
format_on_save = true

[tool.marimo.formatting]
line_length = 88       # match Ruff's default

[tool.ruff.lint.per-file-ignores]
"notebook.py" = [
    "B018",    # notebook display expressions
    "PLR1711", # marimo-generated cell returns
]
```

## README

"Local development" section: install uv, `uv sync`, how to run (e.g., `uv run marimo edit notebook.py`), and pre-commit setup from [pre-commit.md](pre-commit.md).

## Examples

- marimo notebook: [abcbooks](https://github.com/Princeton-CDH/abcbooks)
- Python package: [spanerr](https://github.com/Princeton-CDH/spanerr)
