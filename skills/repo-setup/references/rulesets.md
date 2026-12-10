# GitHub rulesets

Use repository rulesets rather than legacy branch protection. All changes here are remote: show the payload and get explicit confirmation before creating or updating anything. Requires admin access to the repo.

## Inspect first

```sh
gh api repos/{owner}/{repo}/rulesets
gh api repos/{owner}/{repo}/rulesets/{id}           # details
gh api repos/{owner}/{repo}/branches/main/protection  # legacy protection, if any
```

If legacy branch protection exists, propose moving it to a ruleset rather than keeping both.

## Team default

One ruleset for the protected branches:

- **Targets:** default branch, plus `develop` for classic git-flow (see [git-flow.md](git-flow.md))
- **Enforcement:** active (the UI defaults to disabled)
- Restrict deletions
- Block force pushes
- Require a pull request: 1 approval, dismiss stale approvals on new commits, require Code Owner review
- Require status checks: branches must be up to date; don't require checks on branch creation

"Require review from Code Owners" only works if the repo has a `CODEOWNERS` file (root, `.github/`, or `docs/`). Check for one and offer to create it, or drop that rule.

## Required status checks

A required check matches a **job name** (or the job's `name:` if set), not the workflow name or file. Only add checks that have run at least once and always run on PRs (no path filters). If a job is renamed or removed, the ruleset must be updated or PRs will wait forever.

```sh
gh pr checks <pr-number>                     # names of checks that ran
```

## Create with gh

```json
{
  "name": "Protected branches",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": {"include": ["~DEFAULT_BRANCH", "refs/heads/develop"], "exclude": []}
  },
  "rules": [
    {"type": "deletion"},
    {"type": "non_fast_forward"},
    {"type": "pull_request", "parameters": {
      "required_approving_review_count": 1,
      "dismiss_stale_reviews_on_push": true,
      "require_code_owner_review": true,
      "require_last_push_approval": false,
      "required_review_thread_resolution": false
    }},
    {"type": "required_status_checks", "parameters": {
      "strict_required_status_checks_policy": true,
      "do_not_enforce_on_create": true,
      "required_status_checks": [{"context": "pre-commit"}]
    }}
  ]
}
```

```sh
gh api repos/{owner}/{repo}/rulesets --method POST --input ruleset.json
```

Use `--method PUT` on `rulesets/{id}` to update. Drop `refs/heads/develop` for GitHub flow. Confirm the result in the UI (Settings → Rules → Rulesets) or with `gh api`.

## Related repository settings

- **Require actions pinned to full-length SHAs:** Settings → Actions → General. Offer once workflows are pinned (see [github-actions.md](github-actions.md)).

## Examples

_To be added as we identify good example repos._
