# GitHub rulesets

Everything here is **(remote)** and needs admin access. Use rulesets, not legacy branch protection.

**Keep rules light:** stop accidents (deletions, force pushes, merging failing code), not add ceremony. Heavy rules on both branches have meant two approved PRs after every release.

## Inspect first

```sh
gh api repos/{owner}/{repo}/rulesets
gh api repos/{owner}/{repo}/rulesets/{id}
gh api repos/{owner}/{repo}/branches/main/protection  # legacy, if any
```

Propose migrating legacy protection to a ruleset. If existing rules are heavier than the defaults, ask whether they cause friction.

## Team default

| Rule | `main` | `develop` (classic only) |
|---|---|---|
| Restrict deletions | yes | yes |
| Block force pushes | yes | yes |
| Require PR (1 approval) | yes | no |
| Require status checks | yes | no |

- `develop` stays pushable so `git flow release finish` and the post-release bump work.
- Don't require Code Owner review, stale-approval dismissal, or up-to-date branches unless asked.

### Admin bypass

Add to the `main` ruleset when:

- **Classic git-flow:** always; `release finish` pushes `main` locally, which needs a bypass.
- **GitHub flow with one maintainer:** GitHub won't let you approve your own PR, so without a bypass they can't merge. Offer the bypass, or `required_approving_review_count: 0`.

```json
"bypass_actors": [
  {"actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "always"}
]
```

Explain that admins can then push to `main` without a PR. `actor_id` 5 is the admin role; after creating, confirm `gh api repos/{owner}/{repo}/rulesets/{id} --jq .current_user_can_bypass` is `always`.

## Required status checks

A check matches the **job name** (or its `name:`), not the workflow. Require only short-named jobs that always run on PRs (no path filters) and have run at least once. Order:

1. Push the setup branch and open the PR.
1. Let checks run; `gh pr checks <n>` lists names.
1. Create rulesets requiring those checks.
1. Merge the PR.

If no checks run, see Verify in [github-actions.md](github-actions.md).

## Create

`main`:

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

`develop` (classic): a second ruleset with only `deletion` and `non_fast_forward`, including `refs/heads/develop`.

```sh
gh api repos/{owner}/{repo}/rulesets --method POST --input <tmpdir>/ruleset.json
```

### Update

`PUT` **replaces the whole ruleset**. Fetch the current one, edit it, show the diff, then send:

```sh
gh api repos/{owner}/{repo}/rulesets/{id} --jq '{name, target, enforcement, conditions, rules, bypass_actors}' > <tmpdir>/ruleset.json
gh api repos/{owner}/{repo}/rulesets/{id} --method PUT --input <tmpdir>/ruleset.json
```

## Related setting

Once workflows are SHA-pinned, offer "Require actions pinned to full-length SHAs" (Settings → Actions → General; UI only).

## Examples

- `main` with admin bypass and four required checks, `develop` with deletion/force-push only: [madad#8](https://github.com/Princeton-CDH/madad/issues/8)
