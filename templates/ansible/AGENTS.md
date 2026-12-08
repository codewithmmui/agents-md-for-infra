# AGENTS.md: Ansible

## Project
<!-- Edit this section for your repo -->
- Inventories: `inventories/<env>/`. Roles: `roles/`. Playbooks: `playbooks/`.

## Hard stops
- Never run `ansible-playbook` against real inventories without `--check --diff`. Real runs are for humans.
- Never run ad-hoc `ansible ... -m shell/command` against production hosts.
- Never commit unencrypted secrets. Use `ansible-vault` or a lookup to the secret manager, and never print vault contents.

## Definition of done
```bash
ansible-lint
yamllint .
ansible-playbook playbooks/<playbook>.yml --syntax-check
molecule test        # for roles that have Molecule scenarios
```

## Conventions
- Prefer modules over `shell`/`command`; when you must use them, add `changed_when` and `creates`/`removes`.
- Tasks must be idempotent: a second run reports zero changes.
- Use fully qualified collection names (`ansible.builtin.copy`).
- Name every task. Prefix role variables with the role name.
- Use `no_log: true` on tasks that handle secrets.

## When you finish
Include the `--check --diff` output summary and the hosts or groups affected.
