# Validation strategy

Validation is layered:
1. Static: formatting, lint, schema validation and IaC security scanning.
2. Unit: Terraform module tests, Ansible role tests, policy unit tests.
3. Integration: infrastructure provisioning in ephemeral environments and service interoperability.
4. Security: negative authorization tests, TLS group verification, key access and signature tests.
5. Performance: controlled baseline-versus-hybrid measurements.
6. Recovery: KMS/key recovery, Iceberg snapshot recovery and cloud failure simulation.

A test is not a pass merely because a command exits zero: store test parameters, versions, raw evidence, expected/actual results and reviewer disposition.
