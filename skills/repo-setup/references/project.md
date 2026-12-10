# Project setup (uv)

## Inspect first

Check for `pyproject.toml`, `uv.lock`, `.python-version`, `.gitignore`, `LICENSE`, and a README with a local development section. Older repos may use `requirements*.txt` or `setup.cfg`; offer migration to uv, but don't force it.

## New project

```sh
uv init --package   # installable package (src/ layout)
uv init --app       # application or notebooks
uv python pin 3.14  # writes .python-version
uv add <deps>
uv add --dev ruff
uv add --group test pytest pytest-cov   # packages/apps with tests
```

Ask which Python version to pin; default to the latest version the dependencies support.

- **`.python-version` is the single source of truth** for the dev/CI Python version; `uv sync` and `setup-uv` both read it. Keep `requires-python` in `pyproject.toml` consistent with it.
- **Commit `uv.lock`.** CI should install with `--locked` so a stale lockfile fails.
- Put tool configuration (Ruff, mdformat, marimo) in `pyproject.toml`.
- Fill in `description`; `uv init` leaves a placeholder.
- Add a `.gitignore` (at least `.venv/`, `__pycache__/`, `.ruff_cache/`, build/export output) and a `LICENSE` if missing; ask which license.

## marimo projects

Add `marimo` as a dependency and configure it in `pyproject.toml`:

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

Add a "Local development" section: install uv, `uv sync`, how to run the project (e.g., `uv run marimo edit notebook.py`), and the pre-commit setup from [pre-commit.md](pre-commit.md).

## Examples

- marimo notebook: [abcbooks](https://github.com/Princeton-CDH/abcbooks) (`pyproject.toml`, `.python-version`)
- Python package: [spanerr](https://github.com/Princeton-CDH/spanerr)
