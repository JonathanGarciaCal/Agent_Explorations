# Branch Strategy

This repository follows a **Gitflow-inspired** branching model to keep the codebase stable and organized.

## Branches

| Branch | Purpose | Protected |
|---|---|---|
| `main` | Production-ready code. Tagged releases only. | ✅ Yes |
| `develop` | Integration branch. All features merge here first. | ✅ Yes |
| `feature/*` | New features branched from `develop`. | ❌ No |
| `bugfix/*` | Bug fixes branched from `develop`. | ❌ No |
| `hotfix/*` | Critical fixes branched directly from `main`. | ❌ No |
| `chore/*` | Maintenance tasks (docs, tooling, deps). | ❌ No |

## Flow

```
feature/my-feature  →  develop  →  main
bugfix/some-fix     →  develop  →  main
hotfix/critical-fix →  main  (also back-merged into develop)
```

## Branch Protection Rules

The following rules are enforced on `main` and `develop`:

- **Require pull request reviews** before merging (at least 1 approval).
- **Require status checks to pass** before merging (`CI / Lint & Test`).
- **Require branches to be up to date** before merging.
- **Restrict direct pushes** — no force-pushes or direct commits.

## Naming Convention

Use lowercase, hyphen-separated names:

```
feature/user-authentication
bugfix/fix-login-redirect
hotfix/patch-token-expiry
chore/update-dependencies
```
