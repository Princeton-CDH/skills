# Dependabot

## Inspect first

Read `.github/dependabot.yml` if present. With `gh`, check whether alerts and security updates are enabled:

```sh
gh api repos/{owner}/{repo}/vulnerability-alerts --silent && echo alerts on
gh api repos/{owner}/{repo} --jq '.security_and_analysis.dependabot_security_updates.status'
```

## Version updates

Version updates are configured in `.github/dependabot.yml` on the default branch. The team default is grouped weekly updates for GitHub Actions and pre-commit hooks, one PR per ecosystem:

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    groups:
      actions:
        patterns: ["*"]

  - package-ecosystem: "pre-commit"
    directory: "/"
    schedule:
      interval: "weekly"
    groups:
      precommit-hooks:
        patterns: ["*"]
```

For classic git-flow, add `target-branch: "develop"` to each entry; otherwise Dependabot opens PRs against `main`, bypassing the release process.

Include only ecosystems the repo uses. Without `groups`, Dependabot opens one PR per update.

Dependabot preserves pinned SHAs and their version comments for both Actions (`@<sha> # v1.2.3`) and frozen pre-commit hooks. Optionally add a `cooldown` (e.g., `default-days: 7`) so brand-new releases aren't adopted immediately.

Ask before adding Python dependency updates (`uv` or `pip`); they can be noisy and the team hasn't settled on a default. See the [options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference).

## Security updates and alerts

Security updates (PRs that fix alerted vulnerabilities) are enabled in the repo's Settings → Advanced Security, where they can also be grouped. These are remote settings: confirm before changing them, or leave them as a follow-up for the user. If alerts are noisy, mention [auto-triage rules](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-dependabot-auto-triage-rules).

## Examples

_To be added as we identify good example repos._
