# Validation strategy

## CI baseline

The `.github/workflows/iac-validation.yml` workflow performs static validation only. It does not provision cloud resources or connect to target hosts.

| Layer | Check | Evidence |
|---|---|---|
| Terraform | fmt, init with backend disabled, validate | GitHub Actions job |
| Ansible | ansible-lint and playbook syntax check | GitHub Actions job |
| YAML | yamllint on Ansible configuration | GitHub Actions job |
| Infrastructure | Provider-specific plan and ephemeral apply | Environment-specific gated workflow (not yet implemented) |
| Kubernetes | Schema, policy, Helm and Kustomize validation | To be implemented with platform baseline |
| PQC | Negotiated group, KEM/signature interoperability and downgrade tests | Captured test report and packet/protocol evidence |
| Data plane | Kafka-to-Iceberg correctness and Trino query validation | Integration test report |
| Recovery | Key recovery, snapshot recovery and restore drills | Approved DR evidence |

## CI safety

- Workflows use read-only repository permissions by default.
- No cloud credentials are required for static validation.
- Do not run `terraform apply` in pull-request validation.
- Cloud integration tests must use isolated disposable accounts/projects and short-lived credentials.
- Publish redacted evidence only; never upload state files, private keys or unredacted plans.

## Current limitation

The Terraform root is a validation scaffold, not a deployable environment. Provider-specific modules and real infrastructure tests are subsequent implementation gates.
