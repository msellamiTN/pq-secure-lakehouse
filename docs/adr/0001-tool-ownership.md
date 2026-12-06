# ADR-0001: Infrastructure and configuration tool ownership

- Status: Accepted
- Decision: Terraform owns infrastructure lifecycle; Ansible owns host configuration; Packer owns image construction; cloud-init owns first-boot bootstrap; Helm owns Kubernetes release packaging; Kustomize owns environment overlays; Argo CD owns Kubernetes GitOps reconciliation; Kyverno/OPA own policy evaluation/enforcement.

## Context

Overlapping ownership between infrastructure and configuration tools creates drift, unpredictable destruction and non-idempotent deployments.

## Rules

1. A resource has exactly one lifecycle owner.
2. Terraform must not manage files/services inside nodes that Ansible manages.
3. Ansible must not create or destroy cloud resources already owned by Terraform.
4. Helm releases are not independently managed by Terraform and Argo CD at the same time.
5. Terraform state is separate per environment and security boundary.
6. Ansible inventories are generated from trusted infrastructure outputs, not hand-maintained secrets.
7. Secrets are references to external secret managers; secret values must not be committed.

## Consequences

Each layer exposes explicit contracts and outputs. Deployment order is documented and automated by pipeline orchestration, not by circular cross-tool ownership.
