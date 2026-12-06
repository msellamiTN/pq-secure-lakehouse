# Reference architecture

## Scope

Hybrid multi-cloud Apache Iceberg Lakehouse deployed on independent Kubernetes clusters across on-premises, Azure, AWS and GCP. The first pilot is intentionally limited to one on-premises cluster and one cloud cluster.

## Logical domains

1. **Infrastructure domain:** networks, Kubernetes clusters, compute pools, object storage, DNS, private endpoints and KMS resources.
2. **Host configuration domain:** OS hardening, runtime prerequisites, storage mounts, monitoring agents and node lifecycle.
3. **Kubernetes platform domain:** Istio, SPIFFE/SPIRE, cert-manager, admission, network policy and observability.
4. **Data plane:** Kafka, Spark, Iceberg REST Catalog and Trino.
5. **Cryptographic control plane:** crypto policy registry, KMS adapters, signing/verification, CBOM and audit.
6. **Delivery plane:** Terraform, Ansible, Packer, Helm, Kustomize, Argo CD and GitHub Actions.

## Deployment pattern

Use separate clusters, cloud accounts/projects/subscriptions, network boundaries and Terraform states for each security/failure domain. Do not attempt to stretch a single Kubernetes cluster across cloud providers.

## Data flow

Producers -> authenticated Kafka listeners -> Spark ingestion/processing -> Iceberg REST Catalog + encrypted object storage -> Trino and authorized consumers.

Each edge needs explicit identity, authorization and transport controls. Verify application connections independently from mesh transport.

## Security plane

- SPIFFE identities and short-lived workload credentials.
- Istio strict mTLS for enrolled workload-to-workload paths.
- TLS 1.3 hybrid key establishment on individually validated compatible paths.
- Envelope encryption for data, with provider-controlled KEKs.
- ML-DSA signed dataset/artifact attestations where supported by interoperable tooling.
- Central policy governance with distributed enforcement and immutable audit export.

## Responsibilities

Terraform provisions resources. Ansible configures hosts. Packer builds immutable VM images. cloud-init performs first-boot tasks. Helm packages Kubernetes applications. Kustomize composes environment overlays. Argo CD reconciles Git state. Kyverno/OPA enforce policies.

## Non-goals for the initial foundation

- No production key material or real credentials.
- No claim of full post-quantum compliance.
- No cross-cloud private-key replication.
- No custom cryptographic primitives.
- No application traffic assumed PQC-protected merely because Istio mTLS is enabled.

## Pilot exit criteria

A repeatable on-prem + one-cloud deployment, secure Kafka/Spark/Iceberg/Trino path, independently verified hybrid TLS where supported, signed and independently verified data attestation, key recovery evidence, and performance/security test reports.
