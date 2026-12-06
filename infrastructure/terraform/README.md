# Terraform

## Layout

- modules/: reusable modules grouped by capability and provider.
- environments/: independent root modules and state boundaries.
- examples/: minimal, non-production composition examples.

## Rules

- Pin Terraform and provider versions.
- Use remote encrypted backend with state locking.
- Never commit .tfstate, .tfplan, credentials or secret values.
- Prefer short-lived workload federation over static cloud keys.
- Run fmt, validate, TFLint and security scanning in CI.
- Require a reviewed plan before apply.
- Use separate roots/states per cloud account and failure domain.

No provider modules are claimed deployable until their provider configuration, input/output contracts, tests and environment prerequisites are implemented.
