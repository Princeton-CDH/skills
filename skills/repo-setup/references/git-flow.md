# Branching model: git-flow or GitHub flow

## Choose a model

Ask the user; don't assume.

| Project | Recommend | Branches |
|---|---|---|
| Versioned releases (Python package, Django app) | **classic** git-flow | `main` (releases), `develop`, `feature/`, `bugfix/`, `release/`, `hotfix/` |
| Lighter work (notebooks, docs, data, small tools) | **GitHub flow** | `main` plus `feature/` branches merged by PR |

The choice decides which branches get [rulesets](rulesets.md) and whether `release-prep` applies (classic only).

## Starting the setup branch

```sh
git fetch
git merge-base --is-ancestor origin/develop HEAD && echo up to date   # origin/main for GitHub flow
```

If not up to date, rebase first. Don't copy files from other unmerged branches.

## Stale local config

If local git-flow config names branches that don't exist (e.g., `develop` on a GitHub flow repo, left over from git-flow-avh), offer to clean it before `init`:

```sh
git config --get-regexp '^gitflow\.'
git config --remove-section gitflow.branch  # repeat per stale section, e.g. gitflow.prefix
```

## Leftover remote `develop`

On GitHub flow, a leftover `origin/develop` may hold work not on `main`. Check before deleting:

```sh
git log --oneline origin/main..origin/develop
```

- Empty: ask, then `git push origin --delete develop`.
- Ahead of `main`: offer to fast-forward `main` (`git merge --ff-only origin/develop`, or a PR if rulesets block pushes), then delete.
- Diverged: ask how to reconcile. Never delete unmerged work.

## Install and initialize

Use [git-flow-next](https://git-flow.sh) (successor to unmaintained `git-flow`/`git-flow-avh`; reads their config). Ask before installing or upgrading.

```sh
brew install git-flow-next
git flow version   # shared config needs >= 2.0.0
```

Ask: shared config (committed `.gitflow`, needs 2.0.0+) or per-clone (local `.git/config` only)?

```sh
git flow init --preset=classic --defaults --shared   # or --preset=github; drop --shared for per-clone
git flow config status                               # local matches .gitflow?
```

With `--shared`, contributors are offered activation the first time they run `git flow`.

## Team configuration

Add with `git config -f .gitflow ...` then `git flow config sync` (shared), or plain `git config` (per-clone).

GitHub flow:

```sh
git config -f .gitflow gitflow.feature.start.fetch true
```

Classic:

```sh
git config -f .gitflow gitflow.release.fetch true
git config -f .gitflow gitflow.feature.start.fetch true
git config -f .gitflow gitflow.bugfix.start.fetch true
git config -f .gitflow gitflow.hotfix.start.fetch true
git config -f .gitflow gitflow.release.finish.updatemessage "chore: sync %b from %p"
git config -f .gitflow gitflow.hotfix.finish.updatemessage "chore: sync %b from %p"
git config -f .gitflow gitflow.release.finish.keepremote true
git config -f .gitflow gitflow.hotfix.finish.keepremote true
```

`keepremote` matters: without it, `finish` deletes the remote branch before `main` is pushed, so GitHub closes the release PR instead of marking it merged. (If that already happened: push the branch again and reopen the PR before pushing `main`.)

On GitHub flow there's no `develop`, release, or hotfix; features merge by PR on GitHub, not `git flow feature finish`.

## Updating topic branches

`git flow feature update` (and `bugfix`/`hotfix`) **rebases** onto the base branch. Keep this default, and document it:

- Unpushed branch: just rebase.
- Pushed branch: rebase, then `git push --force-with-lease`.
- Painful rebase: `git rebase --abort`, then `git merge develop`.

## Optional extras (offer only if asked)

- [Hooks](https://github.com/gittower/git-flow-next/blob/d29ac3788a059909ed10b95e4c97e3db477c7f17/docs/gitflow-hooks.7.md) (`{pre,post}-flow-{type}-{action}`, versioned via `git config gitflow.path.hooks gitflow-hooks`). Team examples: `pre-flow-release-start` aborts unless `main`/`develop` match the remote and the tree is clean; `post-flow-release-finish` creates a `feature/post-release-update` branch (only needed if `develop` requires PRs).
- Filters on release versions or tag messages.
- Enforcing PR source branches: see the git-flow PR branch check in [github-actions.md](github-actions.md).

## README

GitHub flow snippet:

```markdown
## Contributing

This repository uses [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow): branch from `main`, open a pull request, and merge once checks pass and it's reviewed.

Optionally, use [git-flow-next](https://git-flow.sh) (2.0.0 or later) with the shared `.gitflow` config; `git flow` offers to activate it the first time you run it:

    git flow feature start <name>
    git flow feature update   # rebases onto main; push with --force-with-lease
```

Classic: same idea, plus install/init (or minimum version and `git flow config sync` if shared), any `git config` lines contributors must run, and that `update` rebases.
