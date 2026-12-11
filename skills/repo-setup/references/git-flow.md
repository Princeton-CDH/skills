# Branching model: git-flow or GitHub flow

## Choose a model

Ask the user; don't assume. Recommend based on the project:

| Project | Recommend | Branches |
|---|---|---|
| Software with versioned releases (Python package, Django app) | **classic** git-flow | `main` (releases), `develop` (integration), `feature/`, `bugfix/`, `release/`, `hotfix/` |
| Lighter-weight work (notebooks, docs, data, analysis, small tools) | **GitHub flow** | `main` plus short-lived `feature/` branches merged by PR |

The choice also determines which branches get rulesets (see [rulesets.md](rulesets.md)) and whether `release-prep` applies (classic only).

## Install git-flow-next

[git-flow-next](https://git-flow.sh) is the maintained successor to `git-flow` and `git-flow-avh` (both unmaintained). It reads existing git-flow-avh config.

```sh
brew install git-flow-next
git flow version   # 2.0.0 or later for shared .gitflow config
```

See the [installation docs](https://git-flow.sh/docs/installation/) for other platforms.

## Initialize

```sh
git flow init --preset=classic --defaults   # versioned releases
git flow init --preset=github --defaults    # lighter-weight
git flow overview                           # show resulting config
```

By default, config is written to the local `.git/config` only, so every contributor must repeat it. With `--shared` (**git-flow-next 2.0.0 or later**), `init` writes a committable `.gitflow` file at the repo root and copies it into local config. Contributors with a fresh clone are offered activation the first time they run `git flow`.

```sh
git flow version                                        # shared config needs >= 2.0.0
git flow init --preset=classic --defaults --shared
git flow config status                                  # local config matches .gitflow?
```

If the installed version is older, tell the user and ask before upgrading (`brew upgrade git-flow-next`). Ask the user whether they want shared or per-clone config. With shared config, note the minimum version in the README.

## Stale local config

During the inventory, compare local git-flow config with the branches that actually exist. For example, local config may name `develop` and `release/` (classic, or left over from git-flow-avh) when the repo has no `develop` branch and uses GitHub flow. Local config only affects this clone, so offer to clean it up before running `init`:

```sh
git config --get-regexp '^gitflow\.'        # show what's there
git config --remove-section gitflow.branch  # repeat for each stale section, e.g. gitflow.prefix
```

## GitHub flow

`git flow init --preset=github --defaults --shared` writes a `.gitflow` like this (git-flow-next 2.x):

```ini
[gitflow]
	version = 1.0
	initialized = true
[gitflow "branch.main"]
	type = base
	upstreamStrategy = none
	downstreamStrategy = none
	autoUpdate = false
	tag = false
[gitflow "branch.feature"]
	type = topic
	parent = main
	startPoint = main
	upstreamStrategy = merge
	downstreamStrategy = rebase
	prefix = feature/
	autoUpdate = false
	tag = false
	worktree = false
```

Only `main` and `feature/` exist; there's no `develop`, release, or hotfix branch, and features are merged by PR on GitHub rather than with `git flow feature finish`. The one team setting that applies:

```sh
git config -f .gitflow gitflow.feature.start.fetch true
git flow config sync
```

README snippet:

```markdown
## Contributing

This repository uses [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow): branch from `main`, open a pull request, and merge once checks pass and it's reviewed.

Optionally, use [git-flow-next](https://git-flow.sh) (2.0.0 or later) with the shared `.gitflow` config; `git flow` offers to activate it the first time you run it:

    git flow feature start <name>
    git flow feature update   # rebases onto main; push with --force-with-lease
```

## Team configuration (classic)

Settings the team uses. When shared, add them to `.gitflow` with `git config -f .gitflow ...` and then run `git flow config sync` to copy them into local config. Otherwise run them as plain `git config` in each clone:

```sh
# fetch before release operations and before starting topic branches
git config -f .gitflow gitflow.release.fetch true
git config -f .gitflow gitflow.feature.start.fetch true
git config -f .gitflow gitflow.bugfix.start.fetch true
git config -f .gitflow gitflow.hotfix.start.fetch true
# commit message when finish auto-updates develop from main
git config -f .gitflow gitflow.release.finish.updatemessage "chore: sync %b from %p"
git config -f .gitflow gitflow.hotfix.finish.updatemessage "chore: sync %b from %p"
# keep the remote release/hotfix branch after finish, so its PR shows as merged
git config -f .gitflow gitflow.release.finish.keepremote true
git config -f .gitflow gitflow.hotfix.finish.keepremote true
```

Without `keepremote`, `finish` deletes the remote branch before `main` is pushed, so GitHub closes the release PR instead of marking it merged. Delete the remote branch after pushing `main` (or let GitHub's "automatically delete head branches" setting do it).

## Updating topic branches

`git flow feature update` (and `bugfix`/`hotfix`) **rebases** onto the base branch: the classic preset sets `downstreamStrategy = rebase`. Many people expect a merge, so explain this in the README. The team default is to keep rebase:

- A branch that hasn't been pushed: rebase, nothing else to do.
- A pushed branch, including one with an open PR: rebase, then `git push --force-with-lease`. This refuses to overwrite commits on the remote that you haven't fetched, so it's safe on your own topic branch. Never force-push `main` or `develop`.
- If the rebase is painful (many conflicts, or others commit to the same branch), abort it (`git rebase --abort`) and merge instead: `git merge develop`.

## Starting the setup branch

Before making changes, check that the setup branch starts from current `develop` (or `main` for GitHub flow):

```sh
git fetch
git merge-base --is-ancestor origin/develop HEAD && echo up to date
```

If it isn't, rebase onto `develop` before doing anything else. Don't copy files from other unmerged branches to get a head start; that causes conflicts and pulls another branch's changes into this PR.

## Optional hooks and filters

git-flow-next runs [hooks](https://github.com/gittower/git-flow-next/blob/main/docs/gitflow-hooks.7.md) named `{pre,post}-flow-{type}-{action}`; a failing pre-hook aborts the operation. To version them with the repo, keep them in a committed directory and point git-flow at it:

```sh
git config gitflow.path.hooks gitflow-hooks
```

Hooks the team has used:

- `pre-flow-release-start`: abort unless local `main` and `develop` match the remote and the tree is clean.
- `post-flow-release-finish`: create a `feature/post-release-update` branch for the develop version bump and changelog section. Only needed if `develop` requires PRs; with the default [rulesets](rulesets.md), the bump can be committed to `develop` directly.

Filters can transform release versions or tag messages (e.g., reject non-semver versions, append the changelog to the tag message). Offer these only if the user asks; they add per-repo scripts to maintain.

## Branch rules (classic)

Rulesets can't restrict which branch a PR comes from. If the user wants that enforced, offer the git-flow PR branch check workflow in [github-actions.md](github-actions.md). It's optional; most mistakes here are caught in review.

Keep rulesets light so the release workflow doesn't require extra PRs; see [rulesets.md](rulesets.md).

## Document in the README

Add a short contributor section: branching model, install command, init command (or, if `.gitflow` is shared, the minimum version and that `git flow` offers to activate it on first run, or `git flow config sync` after it changes), any `git config` lines contributors must run, and that `update` rebases (push with `--force-with-lease`).

## Known issues

- If a release PR was closed because `finish` deleted its remote branch (no `keepremote`), push the branch again and reopen the PR before pushing `main`.

## Examples

- Shared `.gitflow` config with `keepremote`, and README contributor section: [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
