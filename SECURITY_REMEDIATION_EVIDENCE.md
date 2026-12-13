# Security Remediation Evidence — 2026-12-14

## Implemented in this PR
- Replaced the inherited GitHub-owned repository disclosure instructions with a policy scoped to this fork.
- Fork-specific reports are directed to GitHub private vulnerability reporting at https://github.com/eibethsgm-oss/.github/security/advisories/new, if enabled.
- The policy explicitly warns against public disclosure and clarifies that upstream GitHub issues must follow GitHub's own process.
- Added a regression test and a read-only GitHub Actions workflow.

## Regression evidence
- [Security Policy Regression Tests run 49150584221](https://github.com/eibethsgm-oss/.github/actions/runs/49150584221): 2 tests passed, 0 failed.

## Residual risks / required maintainer action
- The GitHub private vulnerability reporting feature must be enabled and tested in repository settings. If unavailable, the policy asks reporters to request a secure channel without sending vulnerability details.
- `main` branch protection remains a repository settings action and is not changed by this PR.

## Safety
No `main` changes, force-push, merge, or deployment performed.
