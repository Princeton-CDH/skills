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

[Install uv](https://docs.astral.sh/uv/getting-started/installation) and [git-flow-next](https://git-flow.sh) (version 2.0 or later) if you don't already have them.

Install `pre-commit` with `uv` and install the configured hooks, then load the shared git-flow config:

```sh
uv tool install pre-commit --with pre-commit-uv
pre-commit install
git flow config sync
```

### Branching

This repo uses GitHub flow: create `feature/` branches from `main` and merge them with pull requests. Shared git-flow config is saved in `.gitflow`; if it changes, run `git flow config sync` again (`git flow config status` checks whether you're up to date). Use `git flow feature start <name>` to create a branch.

To bring your branch up to date, pull `main` first, then run `git flow feature update`. This **rebases** your branch onto `main`. If there are conflicts, resolve them and run `git flow feature update --continue` (or `--abort` to undo). If you've already pushed the branch, push again with `git push --force-with-lease`.

### Testing a skill

To try a skill from a branch, check out the branch and link the skill folder into your agent's skills folder. Edits and `git pull` take effect without reinstalling:

```sh
git switch <branch>
ln -s "$(pwd)/skills/<skill>" ~/.config/opencode/skills/<skill>   # OpenCode
ln -s "$(pwd)/skills/<skill>" ~/.claude/skills/<skill>            # Claude Code
```

For other agents, check their docs for the skills folder. You can also copy the folder instead of linking it, but then you need to copy it again after changes.

With GitHub CLI, you can install a snapshot instead: `gh skill install --from-local ./skills <skill>` from your checkout, or `gh skill install princeton-cdh/skills <skill> --pin <commit>` without one (`--pin` takes a tag or commit, not a branch name).

When you're done testing:

- Linked skill: `rm ~/.config/opencode/skills/<skill>` (or the Claude Code path); this removes only the link, not your checkout.
- Copied or `gh skill`-installed skill: delete the folder with `rm -r <skills folder>/<skill>`. `gh skill` has no uninstall command, and `gh skill list` shows where installed skills are.
- Project-scope installs (the `gh skill install` default) are inside that repo; remove them before committing.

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
