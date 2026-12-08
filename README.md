<div align="center">

# 🛡️ AGENTS.md for Infra

**Drop-in AGENTS.md and CLAUDE.md templates that keep AI coding agents safe in infrastructure repos.**

AI agents are great at writing Terraform, Helm charts and pipelines. They're also happy to run `terraform apply`, commit a secret or delete a namespace. These templates tell them how your team works and what they must never do.

[![GitHub stars](https://img.shields.io/github/stars/codewithmmui/agents-md-for-infra?style=social)](https://github.com/codewithmmui/agents-md-for-infra)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

</div>

---

## What is AGENTS.md?

[AGENTS.md](https://agents.md) is a plain Markdown file at the root of a repo that gives AI coding agents instructions: how to build, test and lint, and the rules to follow. Many agents read it, including Codex, Cursor, Gemini CLI and GitHub Copilot's coding agent. Claude Code reads `CLAUDE.md`, which can import `AGENTS.md` (see below).

## Templates

| Template | Use it for |
|---|---|
| [terraform/AGENTS.md](templates/terraform/AGENTS.md) | Terraform / OpenTofu repos and modules |
| [kubernetes-helm/AGENTS.md](templates/kubernetes-helm/AGENTS.md) | Kubernetes manifests, Helm charts, Kustomize, GitOps |
| [github-actions/AGENTS.md](templates/github-actions/AGENTS.md) | CI/CD workflow repos |
| [docker/AGENTS.md](templates/docker/AGENTS.md) | Dockerfiles and Compose |
| [ansible/AGENTS.md](templates/ansible/AGENTS.md) | Ansible playbooks and roles |
| [base/AGENTS.md](templates/base/AGENTS.md) | Safety rules for any infra repo; combine it with the others |

## Quick start

```bash
# 1. Copy a template into the root of your repo
curl -o AGENTS.md https://raw.githubusercontent.com/codewithmmui/agents-md-for-infra/main/templates/terraform/AGENTS.md

# 2. For Claude Code, create a CLAUDE.md that imports it
echo "@AGENTS.md" > CLAUDE.md

# 3. Edit the "Project" section so it matches your repo, then commit
```

In a monorepo, put an `AGENTS.md` in each sub-folder (for example `infra/` and `k8s/`). Agents that support it use the file nearest to the code they're editing.

## What every template includes

- 🚫 **Hard stops:** commands the agent must never run itself, like `terraform apply`, `kubectl delete` or `helm uninstall` against shared environments.
- 🔐 **Secrets rules:** never commit, print or hardcode credentials.
- ✅ **Definition of done:** the exact fmt, validate, lint and scan commands to run before saying a task is finished.
- 🧭 **Conventions:** naming, tagging, versions and folder layout.
- 📝 **How to report:** what to put in the summary or pull request (plan output, risk, rollback).

> ⚠️ Instructions guide an agent; they don't enforce anything. Back them up with real guardrails: least-privilege credentials, branch protection, required reviews and policy checks in CI.

## Contributing

Templates for Pulumi, CDK, Packer, Argo CD or your favourite tool are very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## More from me

- [k8s-troubleshooting-playbook](https://github.com/codewithmmui/k8s-troubleshooting-playbook) - Step-by-step fixes for common Kubernetes errors.
- [devops-scenario-interviews](https://github.com/codewithmmui/devops-scenario-interviews) - Real-world DevOps interview scenarios with model answers.
- [awesome-ai-devops](https://github.com/codewithmmui/awesome-ai-devops) - 43 open-source AI tools for DevOps, SRE and Kubernetes.
- [devops-ai-prompts](https://github.com/codewithmmui/devops-ai-prompts) - Copy-paste prompts for Kubernetes, Terraform, CI/CD and incidents.

<div align="center">

Maintained by [@codewithmmui](https://github.com/codewithmmui) · **⭐ Star it if it saved your cluster**

</div>
