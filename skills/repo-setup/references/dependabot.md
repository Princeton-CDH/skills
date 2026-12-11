# Dependabot

## Inspect first

Read `.github/dependabot.yml` if present. With `gh`, check whether alerts, security updates, and secret scanning are enabled:

```sh
gh api repos/{owner}/{repo}/vulnerability-alerts --silent && echo alerts on
gh api repos/{owner}/{repo} --jq '.security_and_analysis'
```

## Version updates

Version updates are configured in `.github/dependabot.yml`. The team default is grouped weekly updates with a 7-day cooldown, one PR per ecosystem, for GitHub Actions, pre-commit hooks, and uv:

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

- **Classic git-flow:** add `target-branch: "develop"` to each entry; otherwise Dependabot opens PRs against `main`, bypassing the release process.
- Include only ecosystems the repo uses (`uv` needs a `uv.lock`). Without `groups`, Dependabot opens one PR per update.
- The cooldown means new releases aren't adopted until they're a week old, which gives time for broken or malicious releases to be caught. Security updates ignore it.
- Dependabot preserves pinned SHAs and their version comments for both Actions (`@<sha> # v1.2.3`) and frozen pre-commit hooks.

See the [options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference).

**Version updates only start once `dependabot.yml` is on the default branch (`main`).** With git-flow, that's after the next release, even with `target-branch: "develop"`. Say so in the summary so the user doesn't expect PRs right away.

## Security updates, alerts, and secret scanning

Security updates (PRs that fix alerted vulnerabilities) and secret scanning are repository settings. These are remote changes: show the command and get explicit confirmation, or leave them as a follow-up for the user.

Include only the settings that the inspect command shows as off. For example, if secret scanning is already on, send only `dependabot_security_updates`. Write the payload to a file in the session temp folder so the command works in any shell (no heredocs):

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

A short payload can also be piped: `echo '<json>' | gh api -X PATCH repos/{owner}/{repo} --input -`.

Dependabot alerts must be on for security updates (`gh api -X PUT repos/{owner}/{repo}/vulnerability-alerts`). Secret scanning finds committed credentials; push protection blocks pushes that contain them. Both are free for public repos. Re-run the inspect command to confirm.

Security updates can be grouped in Settings → Advanced Security. If alerts are noisy, mention [auto-triage rules](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-dependabot-auto-triage-rules).

## Examples

- Actions, pre-commit, and uv with cooldown, targeting `develop`: [madad#9](https://github.com/Princeton-CDH/madad/pull/9)
