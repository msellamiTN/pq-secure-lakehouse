# KMS adapter contract

Model capabilities individually: symmetric key create/describe/rotate/disable/destroy, data-key generation and wrap/unwrap, asymmetric sign/verify, explicit ML-KEM API support, HSM boundary, assurance level, key policy and audit semantics.

An AES-capable KMS is not automatically an ML-KEM service. Keep keys owned by their security domain.
