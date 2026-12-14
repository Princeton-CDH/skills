# Dependabot

## Inspect first

Read `.github/dependabot.yml`. Check remote settings:

```sh
gh api repos/{owner}/{repo}/vulnerability-alerts --silent && echo alerts on
gh api repos/{owner}/{repo} --jq '.security_and_analysis'
```

## Version updates

Team default: weekly, grouped (one PR per ecosystem), 7-day cooldown. Include only ecosystems the repo uses (`uv` needs `uv.lock`).

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 7
    groups:
      actions:
        patterns: ["*"]

  - package-ecosystem: "pre-commit"
    directory: "/"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 7
    groups:
      precommit-hooks:
        patterns: ["*"]

  - package-ecosystem: "uv"
    directory: "/"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 7
    groups:
      python:
        patterns: ["*"]
```

- **Classic git-flow:** add `target-branch: "develop"` to each entry.
- Cooldown delays adopting new releases a week (catches broken/malicious ones); security updates ignore it.
- Dependabot keeps pinned SHAs and version comments for Actions and frozen pre-commit hooks.
- [Options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference).

Tell the user: **version updates start only once `dependabot.yml` is on `main`** (with git-flow, after the next release).

## Security updates and secret scanning (remote)

Alerts must be on first: `gh api -X PUT repos/{owner}/{repo}/vulnerability-alerts`.

Send only settings that are currently off:

```json
{"security_and_analysis": {
  "dependabot_security_updates": {"status": "enabled"},
  "secret_scanning": {"status": "enabled"},
  "secret_scanning_push_protection": {"status": "enabled"}
}}
```

```sh
gh api -X PATCH repos/{owner}/{repo} --input <tmpdir>/security.json
```

Re-run the inspect commands to confirm. Optional: group security updates (Settings → Advanced Security); [auto-triage rules](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-dependabot-auto-triage-rules) for noisy alerts.

## Examples

- Actions, pre-commit, uv with cooldown, targeting `develop`: [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
