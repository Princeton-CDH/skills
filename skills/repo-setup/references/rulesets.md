# GitHub rulesets

Use repository rulesets rather than legacy branch protection. All changes here are remote: show the payload and get explicit confirmation before creating or updating anything. Requires admin access to the repo.

**Keep rules light.** Rules should stop accidents (deleted branches, force pushes, merging failing code), not add ceremony. A project that adopted the full set (required reviews and Code Owner approval on both `main` and `develop`) needed two approved PRs just to sync `develop` and bump the version after each release. Avoid that.

## Inspect first

```sh
gh api repos/{owner}/{repo}/rulesets
gh api repos/{owner}/{repo}/rulesets/{id}             # details
gh api repos/{owner}/{repo}/branches/main/protection  # legacy protection, if any
```

If legacy branch protection exists, propose moving it to a ruleset rather than keeping both. If existing rules are heavier than the defaults below, say so and ask whether they're causing friction.

## Team default

| Rule | `main` | `develop` (classic git-flow only) |
|---|---|---|
| Restrict deletions | yes | yes |
| Block force pushes | yes | yes |
| Require a pull request (1 approval) | yes | no |
| Require status checks | yes | no |

- **`main`** only changes through reviewed release or hotfix PRs, so requiring a PR and passing checks there costs little.
- **`develop`** stays pushable so `git flow release finish` can sync it and the post-release version bump can be pushed directly. Checks still run on feature PRs; they just aren't enforced.
- **Don't require review from Code Owners, dismissal of stale approvals, or up-to-date branches** by default. Offer them only if the user asks.

### Finishing releases

`git flow release finish` merges into `main` locally, and the user then pushes `main` and the tag. Because `main` requires a PR, that push is rejected unless the user can bypass the ruleset. For classic git-flow, include a bypass for repository admins (or a maintainers team, if the user prefers) in the `main` ruleset, so an approved release or hotfix PR with passing checks can be finished locally and pushed:

```json
"bypass_actors": [
  {"actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "always"}
]
```

### Bypass on GitHub flow

GitHub doesn't let you approve your own PR. On GitHub flow with 1 required approval and no bypass, a **solo maintainer can't merge anything**. If the repo has one active maintainer (check recent PR authors and reviewers, or ask), raise this explicitly and offer the same admin bypass, used only to merge your own PRs once checks pass. Alternatively set `required_approving_review_count` to 0, which keeps the PR and status-check requirements.

`actor_id` 5 is the built-in admin role. GitHub's REST docs don't list role IDs, so confirm after creating the ruleset: `gh api repos/{owner}/{repo}/rulesets/{id} --jq .current_user_can_bypass` should be `always` for an admin, or check that the bypass list shows "Repository admin" in the UI. Explain the bypass when proposing the ruleset and get confirmation; it also lets admins push to `main` without a PR at any other time. With `keepremote` set (see [git-flow.md](git-flow.md)), GitHub then marks the release PR as merged.

## Required status checks

A required check matches a **job name** (or the job's `name:` if set), not the workflow name or file. Give jobs short, stable `name:` values (e.g., `pre-commit`, `gitflow-branches`, `codeql (python)`) before requiring them; long descriptive names are hard to pick out in the ruleset UI, and renaming a job later means updating the ruleset. Only add checks that have run at least once and always run on PRs (no path filters). If a job is renamed or removed, the ruleset must be updated or PRs will wait forever.

Because a check has to have run before it can be required, do this in order:

1. Push the setup branch and open the PR.
1. Let the checks run (`gh pr checks <pr-number>` lists their names).
1. Create the rulesets, requiring those checks.
1. Merge the PR.

If no checks run, look for merge conflicts first: `pull_request` workflows don't run on a PR that can't be merged (`gh pr view <n> --json mergeable,mergeStateStatus`).

## Create with gh

For `main`:

```json
{
  "name": "Protect main",
  "target": "branch",
  "enforcement": "active",
  "conditions": {"ref_name": {"include": ["~DEFAULT_BRANCH"], "exclude": []}},
  "rules": [
    {"type": "deletion"},
    {"type": "non_fast_forward"},
    {"type": "pull_request", "parameters": {
      "required_approving_review_count": 1,
      "dismiss_stale_reviews_on_push": false,
      "require_code_owner_review": false,
      "require_last_push_approval": false,
      "required_review_thread_resolution": false
    }},
    {"type": "required_status_checks", "parameters": {
      "strict_required_status_checks_policy": false,
      "do_not_enforce_on_create": true,
      "required_status_checks": [{"context": "<job name>"}]
    }}
  ]
}
```

For `develop` (classic git-flow), a second ruleset with only `deletion` and `non_fast_forward`, targeting `refs/heads/develop`.

Write the payload to a file in the session temp folder so the command works in any shell (no heredocs), then:

```sh
gh api repos/{owner}/{repo}/rulesets --method POST --input <tmpdir>/ruleset.json
```

### Updating an existing ruleset

`PUT rulesets/{id}` **replaces the whole ruleset**: any rule or condition missing from the payload is dropped (e.g., a `code_quality` rule added in the UI). Don't start from the template above. Fetch the current ruleset, edit that, and show the diff before sending:

```sh
gh api repos/{owner}/{repo}/rulesets/{id} --jq '{name, target, enforcement, conditions, rules, bypass_actors}' > <tmpdir>/ruleset.json
# edit <tmpdir>/ruleset.json
gh api repos/{owner}/{repo}/rulesets/{id} --method PUT --input <tmpdir>/ruleset.json
```

Confirm the result with `gh api` or in the UI (Settings → Rules → Rulesets).

## Related repository settings

- **Require actions pinned to full-length SHAs:** Settings → Actions → General. Offer once workflows are pinned (see [github-actions.md](github-actions.md)).

## Examples

- `main` with admin bypass and four required checks, `develop` with deletion and force-push protection only: [madad#8](https://github.com/Princeton-CDH/madad/issues/8)
