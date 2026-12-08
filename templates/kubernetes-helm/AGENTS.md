# AGENTS.md: Kubernetes, Helm and GitOps

## Project
<!-- Edit this section for your repo -->
- Clusters: dev, staging, prod. Changes reach clusters through GitOps (Argo CD / Flux) from this repo.
- Layout: `charts/` for Helm charts, `apps/<env>/` for per-environment values or Kustomize overlays.
- Target Kubernetes version: 1.xx

## Hard stops
- Never run `kubectl apply/delete/edit/patch/scale/rollout`, `helm install/upgrade/uninstall/rollback` or `kubectl drain/cordon` against any cluster. GitOps deploys; you edit files.
- Never change the kube context, and never read or print kubeconfig contents or Secret data.
- Never commit plain Kubernetes `Secret` manifests with real values. Use External Secrets, Sealed Secrets or SOPS.

## Definition of done
```bash
helm lint charts/*
helm template charts/<chart> -f apps/<env>/values.yaml > /dev/null
kubeconform -strict -summary <rendered manifests>   # or kubeval
kube-linter lint . 2>/dev/null || true             # if installed
trivy config .
```

## Conventions
- Every container sets resource `requests` and `limits` for memory, and `requests` for CPU.
- Every Deployment has `readinessProbe` and `livenessProbe` (and a `startupProbe` for slow starters).
- `securityContext`: `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true` where possible, drop `ALL` capabilities.
- No `:latest` image tags. Pin by tag, ideally by digest.
- Production workloads: replicas >= 2, a PodDisruptionBudget and topology spread or anti-affinity.
- Use the standard labels: `app.kubernetes.io/name`, `instance`, `version`, `component`, `part-of`.
- Bump the chart `version` in `Chart.yaml` whenever templates change.

## When you finish
Summarize which environments are affected, show the rendered diff of the changed resources, and note anything that restarts pods.
