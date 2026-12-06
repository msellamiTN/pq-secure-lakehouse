# Ansible

Ansible configures hosts and supporting infrastructure only.

Initial roles:
- os_hardening
- container_runtime
- kubernetes_prerequisites
- firewall
- storage
- pki_client
- observability_agent

## Rules

- Idempotent tasks and handlers.
- Pin collections and Python dependencies.
- Use Ansible Vault or an external secret manager for secrets.
- Do not keep private keys or plaintext passwords in inventory.
- Support --check where practical.
- Test roles with Molecule.
- Run ansible-lint in CI.
- Target explicit inventories and groups; avoid all-host destructive plays.
