---
name: repo-setup
description: Sets up or modernizes Princeton-CDH-style repositories, one topic at a time — git-flow or GitHub flow, uv project setup, pre-commit hooks, GitHub Actions (checks, tests, CodeQL), Dependabot, and GitHub branch rulesets. Use whenever the user wants to set up a new repo, bootstrap or scaffold project tooling, add or update pre-commit hooks, CI workflows, Dependabot, or branch protection, or audit/modernize an existing repo's setup, even if they only name one of these topics.
license: Apache-2.0
metadata:
  author: princeton-cdh
  version: "0.1.0"
---

# Repo Setup

Set up a new Princeton-CDH repository or modernize an existing one. Mostly Python (packages, Django apps, marimo notebooks); `cdh-ansible` is a secondary case.

## Hard rules

1. **One topic at a time.** After each topic, stop and wait for the user to review and commit.
1. **Ask before editing.** Propose a short plan per topic; edit only after approval.
1. **Remote changes need their own yes.** Anything that changes GitHub (rulesets, settings, labels, issues, comments, pushes) is marked **(remote)** in the references: show the exact command or payload, then wait for explicit confirmation, even if local changes were approved.
1. **Never** force-push `main`/`develop`, rewrite shared history, or use `--no-verify`. `--force-with-lease` only on the setup branch, after a rebase, with approval.
1. **No co-author trailers.** Name the skill only in the PR description: "Set up with the repo-setup skill (<harness>, <model>)".

Also: inspect before proposing ("no changes needed" is a good result); keep one source of truth (CI runs the same pre-commit config as contributors); follow the repo's existing layout and config locations. For JSON payloads, write a file in the session temp folder and pass `--input <file>` (no heredocs).

## Topics

Do them in this order; later topics depend on earlier ones. Read only the current topic's reference.

| # | Topic | Reference |
|---|---|---|
| 1 | Branching model (git-flow or GitHub flow) | [references/git-flow.md](references/git-flow.md) |
| 2 | Project setup (uv, Python version, README, changelog) | [references/project.md](references/project.md) |
| 3 | Pre-commit hooks | [references/pre-commit.md](references/pre-commit.md) |
| 4 | GitHub Actions (including workflow-linting hooks) | [references/github-actions.md](references/github-actions.md) |
| 5 | Dependabot | [references/dependabot.md](references/dependabot.md) |
| 6 | GitHub rulesets (last: needs CI to have run) | [references/rulesets.md](references/rulesets.md) |

Optional progress tracking: [references/tracking-issue.md](references/tracking-issue.md).

Fetch linked files only when a step says to copy or adapt them.

## Workflow

1. **Inventory.** Check tools: `git`, `gh auth status`, `uv`, `git flow version`. Then gather:

   - project type and files: `pyproject.toml`, `uv.lock`, `.python-version`, `manage.py`, `package.json`
   - branches (`main`, `develop`) and git-flow config (`git config --get-regexp '^gitflow\.'`, `.gitflow`)
   - `.pre-commit-config.yaml`, `.github/workflows/`, `.github/dependabot.yml`, `CODEOWNERS`
   - README contributor/setup section
   - rulesets: `gh api repos/{owner}/{repo}/rulesets`
   - existing setup issue (see [tracking-issue.md](references/tracking-issue.md))
   - current branch is based on up-to-date `develop` or `main` (see [git-flow.md](references/git-flow.md))
   - project code not merged yet that some steps depend on

   For a new repo, ask what it is and whether it will have versioned releases.

1. **Report** a table: topic, what exists, status (current / missing / improve). Ask which topics to include (default: those needing work). Steps blocked on unmerged code are deferred; list them in the summary or tracking issue.

1. **Tracking issue (optional).** Use an existing one as the plan, or offer to create one.

1. **For each topic:** read its reference → propose plan → apply approved changes → verify (run hooks, validate workflows, show diff) → update tracking issue → **stop**. Each topic must leave hooks passing so it can be committed alone. Update the README contributor docs within the relevant topic.

   Run `git add -N <new files>` so new files appear in `git diff`; remind the user to `git add` them before committing.

1. **Finish.** Check `gh pr checks <n>`, `gh pr view <n> --json mergeable,mergeStateStatus`, changed remote settings, and current ruleset rules. Summarize: changed, verified, skipped (why), deferred, and human follow-ups (UI-only settings, rulesets pending CI, Dependabot waiting for `main`).

   Offer a PR description with these sections: `## Summary` (one line per change), `## Repository settings changed outside this diff`, `## What reviewers should check` (checkboxes, e.g., hook version bumps, ruleset bypass).

## Related skills

Releases are out of scope; point the user to `release-prep`.
