# Networking module contract

Provider-specific implementations will be added under separate modules. The shared interface must define:
- VPC/VNet or equivalent network boundary.
- Private subnets and routing.
- Private endpoints for storage/KMS where supported.
- DNS and egress controls.
- Cross-cluster connectivity inputs.
- Tags/labels and audit metadata.

Do not build a false generic abstraction over materially different cloud networking primitives. Expose common intent, with provider-specific outputs and limitations documented.
