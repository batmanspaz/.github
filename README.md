# .github — batmanspaz org workflow templates
Canonical CI templates for all batmanspaz repos.

- `workflow-templates/ci-node.yml` — Node.js test runner (adapt `npm test` command per repo)
- `workflow-templates/secret-scan.yml` — gitleaks secret scan on every push/PR
- `workflow-templates/dependabot.yml.template` — weekly npm dependency updates
- `workflow-templates/branch-protection.json` — branch protection rules for main

Usage: copy relevant files into `.github/workflows/` and `.github/dependabot.yml` in each repo.
