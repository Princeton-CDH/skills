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
| 4 | GitHub Actions (including workflow-linting hooks) | [references/github-actions.md](references/github-actions.md) |
| 5 | Dependabot | [references/dependabot.md](references/dependabot.md) |
| 6 | GitHub rulesets | [references/rulesets.md](references/rulesets.md) |

Read only the reference for the topic you're working on. Rulesets come last because required status checks only exist after CI has run. Progress can optionally be tracked in a GitHub issue: [references/tracking-issue.md](references/tracking-issue.md).

## Ground rules

- **Inspect before proposing.** Existing setup may already be right; "no changes needed" is a good result. Keep what works and explain any change you recommend.
- **Ask before editing.** Propose a short plan for the topic and wait for approval before changing files.
- **Remote settings need separate confirmation.** Anything that changes GitHub state (rulesets, repository settings, pushing branches, issues and comments) needs its own explicit yes, even if local changes were approved. Show the exact command or payload first.
- **One source of truth.** Don't duplicate versions or flags between local tooling and CI; e.g., CI should run the same pre-commit config contributors use.
- **Match the repo.** Follow its existing layout, naming, and config locations (e.g., `pyproject.toml` vs separate files) unless the user wants to change them.
- **Never** force-push shared branches (`main`, `develop`), rewrite shared history, or disable hooks (`--no-verify`). Use `--force-with-lease` only on the setup branch, after a rebase, with the user's approval.
- **Attribution:** name the skill in the PR description only, e.g., "Set up with the repo-setup skill (<harness>, <model>)". Don't add co-author trailers to commits; the user can add an `Assisted-by:` line if they want one.

## Workflow

1. **Inventory.** Check tools (`git`, `gh auth status`, `uv`, `git flow version`) and gather the repo's current state:

   - project type: package, Django app, marimo notebooks, Ansible, docs/data, other; `pyproject.toml`, `uv.lock`, `.python-version`, `manage.py`, `package.json`

   - branches (`main`, `develop`), git-flow config (`git config --get-regexp '^gitflow\.'`, `.gitflow`); flag local config that doesn't match the branches that exist (see "Stale local config" in [references/git-flow.md](references/git-flow.md))

   - `.pre-commit-config.yaml`, `.github/workflows/`, `.github/dependabot.yml`, `CODEOWNERS`

   - README contributor/setup section

   - remote: `gh api repos/{owner}/{repo}/rulesets` (if `gh` is usable)

   - open setup issues (`gh issue list --search "setup in:title"`), or one the user names; the search is broad, so confirm with the user before treating a match as the plan

   - current branch and whether it starts from up-to-date `develop` (or `main`); see "Starting the setup branch" in [references/git-flow.md](references/git-flow.md)

   - project code that hasn't been merged yet, which some steps depend on

   For a new repo, also ask what it is and whether it will have versioned releases.

1. **Report** a short table: each topic, what exists, and whether it looks current, missing, or worth improving. Ask which topics to include (default: those that need work, in the order above).

   **Deferred items:** if project code isn't merged yet, do everything that doesn't depend on it now, and list what's deferred (e.g., tests, Ruff fixes) on the tracking issue or in the summary. Re-running the skill later picks them up from that list.

1. **Tracking issue (optional).** If a setup issue exists, use it as the plan. Otherwise offer to create one; see [references/tracking-issue.md](references/tracking-issue.md).

1. **For each topic:** read its reference, propose a plan, apply approved changes, verify (run the hooks, validate workflow files, show diffs), and update the tracking issue if there is one. Then **stop and wait** for the user to review and commit before starting the next topic; don't batch several topics into one approval unless the user asks. Each topic should leave the repo in a state where hooks pass, so it can be committed on its own.

   For review, run `git add -N <new files>` so new files show up in `git diff`, and remind the user to stage them fully (`git add`) before committing.

1. **Document** contributor-facing setup in the README (install steps, branching model, how to run checks) as part of the relevant topic, not as a separate pass.

1. **Finish.** First check the final state: `gh pr checks <n>`, `gh pr view <n> --json mergeable,mergeStateStatus`, the remote settings changed (e.g., `security_and_analysis`), and the rulesets' current rules. Then summarize: changed, verified, skipped (with reason), deferred, and follow-ups that need a human (e.g., settings only available in the GitHub UI, rulesets to add once CI has run, Dependabot version updates starting only once its config reaches `main`).

   Offer PR description text with these sections:

   ```markdown
   ## Summary
   - <one line per change, e.g., "Add pre-commit check workflow (`pre-commit` job)">

   ## Repository settings changed outside this diff
   - <e.g., "Enabled Dependabot security updates", "Created ruleset 'Protect main' (admin bypass, requires `pre-commit`)">

   ## What reviewers should check
   - [ ] <e.g., "Hook version bumps (skill-validator v1.6.2 → v1.8.0) may be stricter">
   - [ ] <e.g., "Ruleset bypass and required checks match the team's expectations">
   ```

## Related skills

Releases are out of scope: once git-flow is set up, point the user to the `release-prep` skill for preparing a release.
