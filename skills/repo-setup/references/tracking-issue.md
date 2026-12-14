# Tracking issue

Optional GitHub issue recording the setup plan and progress. Offer it after the plan is agreed, before changes.

## Find an existing issue

```sh
gh issue list --state open --search "setup in:title"
```

The search is broad; show matches and ask which (if any) is the setup plan. If one is confirmed or named, use its checklist as the user's intent: propose additions, don't rewrite, don't duplicate.

## Create (remote)

Show title and body, then ask. Approval covers later progress comments and checkbox updates; ask again for anything else.

```markdown
Set up project repo following <example repos>.

Branching model: <classic git-flow | GitHub flow> — <one-line reason>

- [ ] Project setup: pyproject.toml, uv.lock, .python-version
- [ ] Pre-commit hooks
- [ ] GitHub Actions: <checks, tests, publish>
- [ ] Dependabot
- [ ] Rulesets: protect <branches>
- [ ] README local development section
```

Include only agreed topics. Use repo labels if the user wants.

## Update

After each verified topic:

1. Comment: what changed, how verified, commit or PR. Be accurate: say if changes are only staged or uncommitted.
1. Check off the item with `gh issue edit <n> --body-file`, preserving the rest of the body.

At the end, comment with human follow-ups. Never close the issue.

## Deferred items

If steps depend on unmerged code, add a "Deferred until <PR or branch> is merged" section with unchecked items. On a later run, start from that list.

## Examples

- [lifting-layers#4](https://github.com/Princeton-CDH/lifting-layers/issues/4)
- [madad#8](https://github.com/Princeton-CDH/madad/issues/8), set up in [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
