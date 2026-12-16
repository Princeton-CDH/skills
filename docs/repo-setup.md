# repo-setup

An agent skill that sets up a new Princeton-CDH repository or modernizes an existing one. The instructions the agent follows are in [`SKILL.md`](../skills/repo-setup/SKILL.md); this file is for humans.

**Status:** draft (v0.1.0), tested on [madad#9](https://github.com/Princeton-CDH/madad/pull/9).

## What it does

The agent inspects the repo, reports what's in place, and then works through one topic at a time, proposing changes and waiting for your approval:

1. **Branching model** — classic git-flow for software with versioned releases, GitHub flow for lighter-weight projects; installs and configures [git-flow-next](https://git-flow.sh)
1. **Project setup** — `pyproject.toml`, `uv.lock`, `.python-version`, marimo config, `CHANGELOG.md` for versioned releases, README local development section
1. **Pre-commit hooks** — chooses from a menu of team hooks, pins them, and documents setup
1. **GitHub Actions** — checks via pre-commit, unit tests with uv, git-flow PR branch check, changelog check, marimo check and Pages publish, CodeQL; pinned, least-privilege workflows
1. **Dependabot** — grouped weekly updates with a 7-day cooldown for Actions, pre-commit hooks, and uv; security updates and secret scanning
1. **GitHub rulesets** — light protection: no deleting or force-pushing `main` (and `develop` for git-flow); PRs and passing checks required only on `main`

It can defer steps that depend on unmerged project code to a later run.

It can optionally track progress in a GitHub issue: it reuses an existing setup issue if there is one, or offers to create one, then comments and checks off items as each topic is done. It never closes the issue.

Each topic has a reference page you can read directly as team documentation:

- [git-flow.md](../skills/repo-setup/references/git-flow.md)
- [project.md](../skills/repo-setup/references/project.md)
- [pre-commit.md](../skills/repo-setup/references/pre-commit.md)
- [github-actions.md](../skills/repo-setup/references/github-actions.md)
- [dependabot.md](../skills/repo-setup/references/dependabot.md)
- [rulesets.md](../skills/repo-setup/references/rulesets.md)
- [tracking-issue.md](../skills/repo-setup/references/tracking-issue.md)

## Examples

Repos set up this way, by topic:

- **Branching model:** shared `.gitflow` with `keepremote`, README contributor section: [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
- **Project setup:** marimo notebook: [abcbooks](https://github.com/Princeton-CDH/abcbooks); Python package: [spanerr](https://github.com/Princeton-CDH/spanerr); changelog style: [remarx](https://github.com/Princeton-CDH/remarx/blob/main/CHANGELOG.md)
- **Pre-commit:** full hook menu, frozen, with marimo and zizmor: [abcbooks](https://github.com/Princeton-CDH/abcbooks/blob/main/.pre-commit-config.yaml); Django app with vendored exclude and Ruff `DJ` rules: [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
- **GitHub Actions:** marimo check and Pages publish: [abcbooks](https://github.com/Princeton-CDH/abcbooks/tree/main/.github/workflows); pre-commit check, CodeQL, git-flow branch check (Django): [madad#9](https://github.com/Princeton-CDH/madad/pull/9); unit tests (uv, matrix, Codecov), changelog check, branch check: [spanerr](https://github.com/Princeton-CDH/spanerr/tree/main/.github/workflows)
- **Dependabot:** Actions, pre-commit, uv with cooldown, targeting `develop`: [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
- **Rulesets:** `main` with admin bypass and four required checks, `develop` with deletion/force-push only: [madad#8](https://github.com/Princeton-CDH/madad/issues/8)
- **Tracking issue:** [lifting-layers#4](https://github.com/Princeton-CDH/lifting-layers/issues/4); [madad#8](https://github.com/Princeton-CDH/madad/issues/8), set up in [madad#9](https://github.com/Princeton-CDH/madad/pull/9)

## What it doesn't do

- Change GitHub settings or create issues and comments without separate, explicit confirmation
- Prepare releases; use [release-prep](release-prep.md) for that

## Requirements

- `git`, the GitHub CLI (`gh`, authenticated), and `uv`
- `git-flow-next` for git-flow projects (the skill can help install it)
- Admin access to the repository for rulesets

## How it was made

Drafted with [OpenCode](https://opencode.ai) (Claude Opus 5.5), using the [opencode-skill-creator](https://github.com/antongulin/opencode-skill-creator) skill, an OpenCode port of Anthropic's skill-creator. Source material: the team's internal "GitHub, git, and git flow automation" notes, the [abcbooks](https://github.com/Princeton-CDH/abcbooks) and [spanerr](https://github.com/Princeton-CDH/spanerr) repos, and [lifting-layers#4](https://github.com/Princeton-CDH/lifting-layers/issues/4).

The skill-creator workflow continues with test prompts, eval runs against a no-skill baseline, and description tuning; those haven't been done yet.

## Planned

- More example repos (started: abcbooks, spanerr)
- Org-wide audit tooling to inform the skill's defaults; see [org-audit.md](org-audit.md)

## Possible refinements

- **Tag protection ruleset** for repos that publish releases (`gh skill publish` warns when there is none): block deleting or moving `v*` tags so pinned installs stay stable. Not adopted yet, because fixing mistaken tags does happen; an admin bypass would keep that possible. Undecided whether to offer it as an opt-in.
