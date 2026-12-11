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

## Non-Python repos (docs, skills, data)

For repos without Python code:

- Skip uv, `uv.lock`, and `.python-version`.
- Add a minimal `.gitignore` (e.g., `.DS_Store`, editor files, any build output).
- Add a `pyproject.toml` only if a tool needs config there (e.g., mdformat options via `mdformat-pyproject`); keep it to the `[tool.*]` sections.
- Skip the changelog when there are no releases.
- README: describe how to contribute and run checks (pre-commit) rather than a Python dev setup.

## Changelog (versioned releases)

For projects with versioned releases, add a `CHANGELOG.md` if there's none (also check for `CHANGELOG.rst` and `docs/changelog.rst`). Start with a heading for the upcoming version so contributors and the `release-prep` skill have a place to add entries:

```markdown
# CHANGELOG

## [0.1.0] - Unreleased

- Initial release

[0.1.0]: https://github.com/<owner>/<repo>/tree/0.1.0
```

- **Headings:** `## [<version>] - <YYYY-MM-DD>`; use `Unreleased` until the release date is known. Bracketed versions are reference-style links.
- **Links:** one per version at the bottom of the file, pointing to the release tag, oldest first. Add the new version's link when adding its heading; it resolves once the tag is pushed. Use the repo's tag format (e.g., `1.0` vs `1.0.0`).
- **Entries:** short and user-facing; link issues inline (`[#362](https://github.com/<owner>/<repo>/issues/362)`); group under `###` subheadings by area or type as the project grows.

On an existing changelog, match its style rather than converting it unless asked. Example: [remarx](https://github.com/Princeton-CDH/remarx/blob/main/CHANGELOG.md). Skip this for GitHub flow projects without releases unless the user wants one. Once a changelog exists, offer the PR check that reminds contributors to update it ([github-actions.md](github-actions.md)).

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
