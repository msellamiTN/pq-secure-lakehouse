# ADR-0002: Post-quantum cryptographic transition profile

- Status: Proposed
- Decision: Use standards-based PQC and hybrid protocol implementations; do not implement cryptographic primitives in this repository.

## Profile

- ML-KEM-768 (FIPS 203) for key establishment.
- X25519MLKEM768 hybrid TLS group where supported and verified.
- ML-DSA-65 (FIPS 204) for signing use cases with a validated interoperable implementation.
- AES-256-GCM for authenticated symmetric encryption, usually envelope encryption.
- SHA-2 family digest profiles as specified by the relevant protocol or assurance requirement.

## Rules

1. Key establishment, signatures and data encryption are separate controls.
2. A TLS handshake is PQC only when the negotiated group is observed and recorded.
3. Istio mTLS does not imply all app-to-storage or app-to-external links use the mesh.
4. Classical-only fallback on designated sensitive paths requires explicit, expiring, audited exception.
5. KMS capability is evaluated per operation: symmetric wrap/unwrap, KEM, signing, verification, import/export, HSM boundary.
6. No private key material is moved across clouds as a replication strategy.
7. Experimental implementations remain isolated until compatibility, assurance, support and security review are complete.
8. ML-DSA artifact-signing interoperability and attestation formats must be specified before production use.

## Consequences

The project measures PQC coverage by connection/operation and records evidence. Unsupported capability fails closed rather than silently downgrading.
