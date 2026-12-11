# Princeton CDH RSE team Skills

This repository provides agentic skills related to Princeton CDH RSE team workflows, based on the [agentskills.io](http://agentskills.io) standard.

## Skills:

- [release-prep](docs/release-prep.md): prepare a software package for a new release, following the first portion of our team software release checklist
- [repo-setup](docs/repo-setup.md) (draft): set up a new repository or modernize an existing one — branching model, pre-commit hooks, GitHub Actions, Dependabot, and branch rulesets

## To use:

The skills can be downloaded and installed manually, but we recommend installing and upgrading with [GitHub CLI](https://cli.github.com/):

```console
gh skill install princeton-cdh/skills
```

## Contributor Setup:

[Install uv](https://docs.astral.sh/uv/getting-started/installation) if you don't already have it.

Install `pre-commit` with `uv`, then install configured pre-commit hooks:

```sh
uv tool install pre-commit --with pre-commit-uv
pre-commit install
```

## Publishing

Skills are published as GitHub releases with [`gh skill publish`](https://cli.github.com/manual/gh_skill_publish) (in preview). Publish from an up-to-date `main`:

```sh
gh skill publish --dry-run       # validate only
gh skill publish --tag v0.1.0    # create the release
```

- A release tag covers every skill in the repository. `gh skill install` uses the latest release by default; users can pin a version with `<skill>@<tag>` or `--pin <tag>`.
- `gh skill update` compares each installed skill's files with the repository, so a release only prompts updates for skills that changed.
- Each skill's `metadata.version` in `SKILL.md` is informational; `gh skill` doesn't read it. Bump it when a released skill changes meaningfully.

## License

Content is licensed under the [Apache 2.0 License](LICENSE).

(c)2026 Trustees of Princeton University. Permission granted for non-commercial
distribution online under a standard Open Source license.
