---
name: repo-setup
description: Sets up or modernizes Princeton-CDH-style repositories, one topic at a time — git-flow or GitHub flow, uv project setup, pre-commit hooks, GitHub Actions (checks, tests, CodeQL), Dependabot, and GitHub branch rulesets. Use whenever the user wants to set up a new repo, bootstrap or scaffold project tooling, add or update pre-commit hooks, CI workflows, Dependabot, or branch protection, or audit/modernize an existing repo's setup, even if they only name one of these topics.
license: Apache-2.0
metadata:
  author: princeton-cdh
  version: "0.1.0"
---

# Repo Setup

Helps set up a new Princeton-CDH repository or make an existing one more robust and current. Primarily Python (packages, Django apps, marimo notebooks); `cdh-ansible` is a secondary case. Work **one topic at a time**, in this order, because later topics depend on earlier ones:

| # | Topic | Reference |
|---|---|---|
| 1 | Branching model (git-flow or GitHub flow) | [references/git-flow.md](references/git-flow.md) |
| 2 | Project setup (uv, Python version, README) | [references/project.md](references/project.md) |
| 3 | Pre-commit hooks | [references/pre-commit.md](references/pre-commit.md) |
| 4 | GitHub Actions | [references/github-actions.md](references/github-actions.md) |
| 5 | Dependabot | [references/dependabot.md](references/dependabot.md) |
| 6 | GitHub rulesets | [references/rulesets.md](references/rulesets.md) |

Read only the reference for the topic you're working on. Rulesets come last because required status checks only exist after CI has run. Progress can optionally be tracked in a GitHub issue: [references/tracking-issue.md](references/tracking-issue.md).

## Ground rules

- **Inspect before proposing.** Existing setup may already be right; "no changes needed" is a good result. Keep what works and explain any change you recommend.
- **Ask before editing.** Propose a short plan for the topic and wait for approval before changing files.
- **Remote settings need separate confirmation.** Anything that changes GitHub state (rulesets, repository settings, pushing branches, issues and comments) needs its own explicit yes, even if local changes were approved. Show the exact command or payload first.
- **One source of truth.** Don't duplicate versions or flags between local tooling and CI; e.g., CI should run the same pre-commit config contributors use.
- **Match the repo.** Follow its existing layout, naming, and config locations (e.g., `pyproject.toml` vs separate files) unless the user wants to change them.
- **Never** force-push, rewrite shared history, or disable hooks (`--no-verify`).

## Workflow

1. **Inventory.** Check tools (`git`, `gh auth status`, `uv`, `git flow version`) and gather the repo's current state:

   - project type: package, Django app, marimo notebooks, Ansible, docs/data, other; `pyproject.toml`, `uv.lock`, `.python-version`, `manage.py`, `package.json`

   - branches (`main`, `develop`), git-flow config (`git config --get-regexp '^gitflow\.'`, `.gitflow`)

   - `.pre-commit-config.yaml`, `.github/workflows/`, `.github/dependabot.yml`, `CODEOWNERS`

   - README contributor/setup section

   - remote: `gh api repos/{owner}/{repo}/rulesets` (if `gh` is usable)

   - open setup issues (`gh issue list --search "setup in:title"`), or one the user names

   For a new repo, also ask what it is and whether it will have versioned releases.

1. **Report** a short table: each topic, what exists, and whether it looks current, missing, or worth improving. Ask which topics to include (default: those that need work, in the order above).

1. **Tracking issue (optional).** If a setup issue exists, use it as the plan. Otherwise offer to create one; see [references/tracking-issue.md](references/tracking-issue.md).

1. **For each topic:** read its reference, propose a plan, apply approved changes, verify (run the hooks, validate workflow files, show diffs), update the tracking issue if there is one, then move on or stop when the user wants.

1. **Document** contributor-facing setup in the README (install steps, branching model, how to run checks) as part of the relevant topic, not as a separate pass.

1. **Finish** with a summary: changed, verified, skipped (with reason), and follow-ups that need a human (e.g., settings only available in the GitHub UI, rulesets to add once CI has run).

## Related skills

Releases are out of scope: once git-flow is set up, point the user to the `release-prep` skill for preparing a release.
