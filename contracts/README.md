# Contracts

Versioned contracts are the compatibility boundary between Terraform, Ansible, Helm, GitOps, cryptographic services and cloud adapters.

Initial contracts to add:
- cluster-profile schema
- storage-profile schema
- crypto-policy schema
- KMS capability schema
- dataset-attestation schema
- evidence-report schema

Each contract must include apiVersion, schema validation, examples, compatibility policy and negative tests. Do not treat unvalidated YAML as an enforceable security policy.
