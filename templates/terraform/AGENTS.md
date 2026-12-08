# AGENTS.md: Terraform / OpenTofu

## Project
<!-- Edit this section for your repo -->
- Cloud: AWS (provider `hashicorp/aws ~> 5.0`)
- Terraform version: see `versions.tf` / `.terraform-version`
- Layout: `modules/` for reusable modules, `envs/<env>/` for root modules (dev, staging, prod)
- State: remote backend with locking. Never use local state.

## Hard stops
- Never run `terraform apply`, `terraform destroy`, `terraform import`, `terraform state rm/mv` or `terraform force-unlock`. Write the change, run `plan`, and hand over to a human.
- Never touch `envs/prod/` unless the task explicitly says so.
- Never commit `*.tfstate`, `*.tfstate.backup`, `.terraform/` or `*.tfvars` that contain secrets.

## Definition of done
Run these and fix every issue before you finish:
```bash
terraform fmt -recursive
terraform init -backend=false
terraform validate
tflint --recursive        # if installed
trivy config .            # or checkov -d . / tfsec
terraform plan            # only where credentials are available and read-only
```

## Conventions
- Use `for_each` over `count` for anything that has an identity.
- Every variable has a `description` and a `type`; add `validation` blocks for constrained values.
- No hardcoded account IDs, regions, AMI IDs or ARNs. Use variables or data sources.
- Tag every resource that supports tags with at least: `Environment`, `Owner`, `ManagedBy = "terraform"`.
- Pin module sources to a version or tag, never a branch.
- Secure defaults: encryption on, public access off, no `0.0.0.0/0` ingress except to load balancers on 80/443, and no `*` in IAM actions or resources without a comment explaining why.
- Prefer `moved` blocks over destroy-and-recreate when renaming resources.

## When you finish
Include in your summary or pull request:
- The `terraform plan` summary (to add / to change / to destroy).
- Every resource that will be replaced or destroyed, called out in bold.
- Any cost or downtime impact.
