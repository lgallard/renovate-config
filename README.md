# lgallard Renovate config

Shared Renovate presets for `lgallard/*` repositories.

## Usage

Add this to a repository-level `renovate.json`:

```json
{
  "extends": ["github>lgallard/renovate-config"]
}
```

Repositories can keep local `packageRules`, `includePaths`, reviewers, assignees, or module-specific constraints when needed.

## Default policy

- Weekly scheduled updates using `Europe/Madrid` timezone.
- Dependency Dashboard enabled.
- GitHub Actions grouped into weekly PRs.
- Anthropic/codebot-related GitHub Actions kept in a separate PR for easier review.
- Major updates require Dependency Dashboard approval.
- Terraform provider/module updates are never automerged.
