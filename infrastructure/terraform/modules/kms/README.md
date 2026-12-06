# KMS adapter contract

Model capabilities rather than assuming provider parity:
- symmetric key create/describe/rotate/disable/destroy
- data-key generation and wrap/unwrap
- asymmetric sign/verify
- ML-KEM operations only when the provider explicitly exposes a supported API
- HSM boundary and assurance level
- key policy and audit semantics

An AES-capable KMS is not automatically an ML-KEM service. Keep keys owned by the originating security domain.
