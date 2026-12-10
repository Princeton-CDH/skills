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

`git flow release finish` merges into `main` locally, and the user then pushes `main` and the tag. If the push is rejected because `main` requires a PR, add repo admins (or a maintainers team) to the ruleset's bypass list so the merge of an approved release PR can be pushed. Ask the user which they prefer; don't add bypass actors without confirmation.

## Required status checks

A required check matches a **job name** (or the job's `name:` if set), not the workflow name or file. Only add checks that have run at least once and always run on PRs (no path filters). If a job is renamed or removed, the ruleset must be updated or PRs will wait forever.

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

```sh
gh api repos/{owner}/{repo}/rulesets --method POST --input ruleset.json
```

Use `--method PUT` on `rulesets/{id}` to update. Confirm the result with `gh api` or in the UI (Settings → Rules → Rulesets).

## Related repository settings

- **Require actions pinned to full-length SHAs:** Settings → Actions → General. Offer once workflows are pinned (see [github-actions.md](github-actions.md)).

## Examples

_To be added as we identify good example repos._
