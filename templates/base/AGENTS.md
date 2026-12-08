# AGENTS.md: infrastructure safety rules

These rules apply to every AI agent working in this repository. If a task conflicts with them, stop and ask a human.

## Hard stops (never do these yourself)
- Never run commands that change real infrastructure: `apply`, `destroy`, `delete`, `deploy`, `rollout`, `drain`, `uninstall`, or anything against a production context. Prepare the change and let a human run it.
- Never run commands with `--force`, `--auto-approve`, `-y` or `--yes` unless a human asked for that exact command.
- Never disable or skip tests, linters, security scans, pre-commit hooks or branch protection to make something pass.
- Never rewrite git history on shared branches (`push --force`, `reset --hard` on main).

## Secrets
- Never commit, print, log or echo secrets, tokens, keys, passwords, kubeconfigs or `.tfstate` files.
- Reference secrets from the secret manager or CI secrets; never hardcode them, not even in examples or tests.
- If you find a committed secret, stop and tell a human. Don't just delete it.

## Working style
- Make the smallest change that solves the task. Don't refactor unrelated code.
- Read-only commands are fine: `plan`, `diff`, `get`, `describe`, `template`, `lint`, `--dry-run`.
- If something is ambiguous or risky, ask before acting.

## When you finish
Summarize: what changed and why, the commands you ran and their results, the risk (downtime, data loss, cost), and how to roll it back.
