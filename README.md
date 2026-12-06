# Data2AI PQ-Secure Lakehouse

A cloud-independent, hybrid and multi-cloud Lakehouse reference implementation with a cryptographically agile, post-quantum-ready security foundation.

> Status: **Scaffold / design baseline**. This repository does not yet claim production PQC compliance. Each cryptographic path must be independently implemented, tested and evidenced.

## Architecture decisions

- **Infrastructure provisioning:** Terraform owns cloud and supported on-prem infrastructure resources.
- **Configuration management:** Ansible owns OS configuration, node prerequisites and supporting host services.
- **Image engineering:** Packer builds reproducible VM images where needed; cloud-init performs first-boot bootstrap only.
- **Kubernetes applications:** Helm packages applications; Kustomize holds environment overlays.
- **GitOps:** Argo CD reconciles Kubernetes application state.
- **Policy enforcement:** Kyverno and/or OPA enforce admission and deployment policies.
- **Data platform:** Kafka, Spark, Apache Iceberg REST Catalog and Trino.
- **Service identity and transport:** SPIFFE/SPIRE plus Istio mTLS. Hybrid PQC TLS is enabled only on explicitly validated and supported paths.
- **Cryptographic governance:** Crypto policy registry, provider adapters, CBOM, signing, audit and evidence.
- **Validation:** Terraform tests, Ansible Molecule, Helm/Kubernetes validation, PQC interoperability, data integrity, performance and DR tests.

## Ownership boundaries

| Tool | Owns | Does not own |
|---|---|---|
| Terraform | Cloud resources, networks, clusters, storage, KMS resources | Host configuration and application internals |
| Ansible | OS baseline, packages, host hardening, node prerequisites | Cloud resource lifecycle |
| Packer | Immutable machine image construction | Runtime configuration management |
| cloud-init | First-boot initialization | Continuous convergence |
| Helm | Kubernetes application releases | Cloud infrastructure |
| Kustomize | Environment-specific Kubernetes overlays | Package release lifecycle |
| Argo CD | GitOps reconciliation | Terraform state |
| Kyverno / OPA | Policy decisions and enforcement | Cryptographic algorithms |

Every resource must have one lifecycle owner. Avoid Terraform/Ansible/Helm ownership collisions.

## Repository layout

```text
docs/                    Architecture, ADRs, threat model, operations
contracts/               Versioned schemas and provider capability contracts
infrastructure/
  terraform/
    modules/              Reusable provider and platform modules
    environments/         Independent environment roots and state boundaries
  ansible/
    inventories/
    playbooks/
    roles/
  packer/
  cloud-init/
platform/
  helm/
  kubernetes/base/
  kubernetes/overlays/
  gitops/
security/
  crypto-policies/
  opa/
  kyverno/
  certificates/
  signatures/
  cbom/
  secrets/
applications/
  crypto-registry/
  kms-adapters/
  signature-service/
  audit-service/
integrations/
  kafka/
  spark/
  iceberg/
  trino/
tests/
  terraform/
  ansible/
  kubernetes/
  pqc/
  integration/
  performance/
  disaster-recovery/
.github/workflows/
scripts/
```

## Cryptographic design baseline

- **Key establishment:** ML-KEM-768 (FIPS 203), with a hybrid classical/PQC group such as X25519MLKEM768 where supported by both endpoints and policy.
- **Signatures:** ML-DSA-65 (FIPS 204) for supported artifact-attestation workflows.
- **Symmetric encryption:** AES-256-GCM for authenticated data encryption, normally using envelope encryption.
- **Hashing:** approved SHA-2 digest profiles selected by data and protocol requirements.
- **Key lifecycle:** Keep tenant, dataset, data-encryption, transport and signing key roles distinct. Never export private keys as a normal cross-cloud replication mechanism.

PQC key establishment, digital signatures and data-at-rest encryption are separate controls. A successful TLS connection is not proof that a PQC group was negotiated. Mesh mTLS does not automatically protect every application, storage or external connection.

## Multi-cloud and hybrid design

Independent cluster and state boundaries are required for on-premises, Azure, AWS and GCP environments. Shared governance must not become a single point of compromise. Cloud adapters expose explicit capability contracts; unsupported PQC/KMS operations must fail closed rather than silently downgrade.

## Development workflow

1. Read the architecture and threat model.
2. Select a single environment and module scope.
3. Run format, lint, static validation and tests.
4. Produce Terraform plans for review before apply.
5. Apply infrastructure using short-lived credentials.
6. Run Ansible against explicitly targeted hosts.
7. Deploy applications through Helm/Argo CD.
8. Capture test evidence and update the requirements traceability matrix.

## Safety and security rules

- Never commit secrets, private keys, kubeconfigs, Terraform state or unredacted plans.
- Pin providers, modules, images, charts and dependencies.
- Use remote encrypted state with locking and narrow access.
- Do not introduce custom cryptographic primitives or custom KEM/signature schemes.
- Do not label a component PQC-compliant without verified algorithm negotiation or signature validation and traceable evidence.
- Keep experimental PQC support isolated from production paths until version, interoperability, FIPS/assurance and operational requirements are reviewed.
- Use fail-closed policies on designated sensitive paths; classical fallback requires an explicit, expiring and audited exception.

## Initial implementation gates

- **G0:** Architecture, ADRs, threat model and contracts reviewed.
- **G1:** Terraform and Ansible foundations validate without deploying resources.
- **G2:** One on-premises cluster and one cloud cluster are reproducibly prepared.
- **G3:** Istio identity and strict mTLS baseline is tested.
- **G4:** Kafka → Spark → Iceberg → Trino pipeline works with encrypted storage.
- **G5:** PQC handshake and ML-DSA attestation are independently verified.
- **G6:** Cross-cloud transfer, key recovery, performance and disaster recovery are evidenced.

## Status

This is the initial repository foundation. Infrastructure modules, deployable manifests, cryptographic adapters and automated validation are to be delivered incrementally under reviewed pull requests.