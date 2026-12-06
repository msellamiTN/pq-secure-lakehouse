# Threat model

## Assets

Lakehouse records and files, Iceberg metadata and snapshots, encryption keys, signing keys, workload identities, Kafka credentials, Kubernetes control plane, Terraform state, container images, CI/CD identities and audit evidence.

## Actors

External network attacker, quantum-capable passive collector, compromised workload, malicious insider, compromised cloud account, supply-chain attacker, rogue producer/consumer and compromised CI runner.

## Threats and controls

| Threat | Asset | Controls |
|---|---|---|
| Harvest-now-decrypt-later | Long-lived sensitive traffic | Hybrid PQC key establishment on verified paths |
| KMS compromise | DEKs/KEKs | Narrow IAM, HSM, separation of duties, audit and recovery |
| Workload spoofing | Services and data | SPIFFE identity, mTLS, authorization |
| Dataset tampering | Iceberg snapshots | Native encryption/integrity plus signed provenance attestations |
| Metadata leakage | Iceberg metadata/catalog | Data minimization, authorization, TLS, storage access control |
| Cross-cloud exfiltration | Data products | Explicit transfer policy, destination identity and audit |
| Supply-chain compromise | Images/charts/modules | Digest pinning, SBOM, scanning, signing and admission policy |
| Terraform state disclosure | Infrastructure secrets | Encrypted remote state, access controls, no secret outputs |
| PQC handshake DoS | Availability | Rate limits, resource limits, bounded handshake behavior, monitoring |
| Downgrade | Transport confidentiality | Strict policy, negotiated-group telemetry, audited exceptions |

## STRIDE summary

- Spoofing: stolen service credentials or forged identities.
- Tampering: malicious producer, compromised catalog or forged dataset publication.
- Repudiation: missing provenance or audit evidence.
- Information disclosure: captured traffic, exposed object storage or key leakage.
- Denial of service: resource exhaustion and handshake amplification.
- Elevation of privilege: Kubernetes RBAC, CI/CD or cloud IAM compromise.

## Required threat-model evidence

For every deployment, record attack path, preconditions, likelihood, impact, control owner, residual risk, test identifier and disposition. Reassess after changes to network boundaries, identity providers, KMS, catalog, cryptographic provider or workload topology.
