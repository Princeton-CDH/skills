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
git flow version
```

See the [installation docs](https://git-flow.sh/docs/installation/) for other platforms.

## Initialize

```sh
git flow init --preset=classic --defaults   # versioned releases
git flow init --preset=github --defaults    # lighter-weight
git flow overview                           # show resulting config
```

Without a scope option, config is written to the local `.git/config` only, so every contributor must repeat it. git-flow-next's `--shared` option writes a committable `.gitflow` file instead, which teammates are offered on first use. Ask the user which they prefer; `--shared` avoids documenting per-clone commands but is newer and less tested by the team.

## Team configuration (classic)

Optional settings the team uses. Apply with `git config` (or include in `.gitflow` when shared):

```sh
# fetch before release operations and before starting topic branches
git config gitflow.release.fetch true
git config gitflow.feature.start.fetch true
git config gitflow.bugfix.start.fetch true
git config gitflow.hotfix.start.fetch true
# commit message when finish auto-updates develop from main
git config gitflow.release.finish.updatemessage "chore: sync %b from %p"
git config gitflow.hotfix.finish.updatemessage "chore: sync %b from %p"
```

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

Rulesets can't restrict which branch a PR comes from. If the user wants that enforced, offer a small workflow that fails PRs into `main` unless they come from `release/` or `hotfix/`, and PRs into `develop` unless they come from `feature/`, `bugfix/`, `dependabot/`, or `main`. Example: [spanerr `pr-check.yml`](https://github.com/Princeton-CDH/spanerr/blob/main/.github/workflows/pr-check.yml). It's optional; most mistakes here are caught in review.

Keep rulesets light so the release workflow doesn't require extra PRs; see [rulesets.md](rulesets.md).

## Document in the README

Add a short contributor section: branching model, install command, init command (or note that `.gitflow` is shared), and any `git config` lines contributors must run.

## Known issues

- Finishing a release whose branch already exists on the remote may print `Failed to clean up base config` and delete the remote branch, closing its PR. Restore the branch and reopen the PR before pushing `main`.

## Examples

_To be added as we identify good example repos._
