# Security engineering

- crypto-policies/: versioned Data2AI policy definitions.
- opa/: admission and runtime policy tests.
- kyverno/: Kubernetes admission policies.
- certificates/: trust configuration and lifecycle documentation (no private keys).
- signatures/: attestation format and verification contracts.
- cbom/: cryptographic inventory schema and reports.
- secrets/: references and integration configuration only; never secret values.

Security policy must fail closed for designated protected paths. Exceptions need owner, justification, expiry and audit record.
