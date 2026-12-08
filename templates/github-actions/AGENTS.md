# AGENTS.md: GitHub Actions / CI/CD

## Project
<!-- Edit this section for your repo -->
- Workflows live in `.github/workflows/`. Reusable workflows live in `.github/workflows/reusable-*.yml`.
- Deploys use OIDC to the cloud provider; there are no long-lived cloud keys.

## Hard stops
- Never add long-lived cloud credentials as secrets when OIDC is available.
- Never use `pull_request_target` together with checking out PR code, and never put untrusted input (`github.event.*.title`, `body`, branch names) directly into `run:` scripts. Pass it through `env:` instead.
- Never remove required checks, approvals or environment protection rules.
- Never trigger, re-run or cancel workflows on the default branch yourself.

## Definition of done
```bash
actionlint                 # lint every workflow
zizmor .github/workflows   # security audit, if installed
```

## Conventions
- Set top-level `permissions:` to the minimum (start with `contents: read`) and raise them per job.
- Pin third-party actions to a full commit SHA, with the version in a comment.
- Set `timeout-minutes` on every job, and `concurrency` on deploy workflows.
- Cache dependencies with the setup action's built-in cache or `actions/cache`.
- Production deploys use a GitHub `environment` with required reviewers.
- Keep scripts longer than ~10 lines in `scripts/` rather than inline YAML.

## When you finish
List the workflows changed, the triggers, any new permissions or secrets needed, and how to test the change on a branch.
