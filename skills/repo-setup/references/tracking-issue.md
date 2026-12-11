# Tracking issue

Optional: a GitHub issue that records the setup plan and progress. Offer it after the inventory and plan are agreed, before making changes.

## Find an existing issue first

```sh
gh issue list --state open --search "setup in:title"
```

This search is broad (it also matches issues *about* setup tooling, for example). Show any matches and ask the user to confirm which, if any, is the setup plan. If the user names an issue or confirms a match, use it as the plan's starting point and don't create a duplicate. Treat its checklist as the user's intent; propose additions rather than rewriting it.

## Create

Creating an issue is a remote change: show the title and body, then ask. Approval to create covers the progress comments and checkbox updates below; ask again before anything else.

Body template:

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

Include only topics in the agreed plan; use the repo's existing labels if the user wants (e.g., a sprint label).

## Update

After each topic is verified:

1. Comment with what changed, how it was verified, and the commit or PR. Describe the real state: if changes are only staged or uncommitted, say so.
1. Check off that item by editing the body (`gh issue edit <n> --body-file`), preserving everything else in it.

In the final summary, comment with remaining follow-ups that need a human. Never close the issue; the user decides when setup is done.

## Deferred items

If some steps depend on project code that isn't merged yet, add a "Deferred until <PR or branch> is merged" section to the body with unchecked items. When the skill is re-run later, start from that list.

## Example

- [lifting-layers#4](https://github.com/Princeton-CDH/lifting-layers/issues/4)
- [madad#8](https://github.com/Princeton-CDH/madad/issues/8), set up in [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
