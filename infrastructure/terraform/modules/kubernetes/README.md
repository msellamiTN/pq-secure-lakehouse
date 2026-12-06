# Kubernetes module contract

Provider-specific modules: AKS, EKS, GKE and on-premises profiles.

Each module must document:
- Kubernetes version support window.
- Cluster and node pool lifecycle ownership.
- OIDC/workload identity configuration.
- API endpoint exposure.
- Network integration.
- Encryption and secret-management capabilities.
- Upgrade and recovery procedures.
- Required permissions and quotas.

Managed control planes remain provider-managed. On-premises cluster lifecycle must have one selected owner.
