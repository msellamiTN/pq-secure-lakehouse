# Deployment order

1. Validate account/subscription/project access and quota.
2. Provision networks and private connectivity with Terraform.
3. Provision cluster and external services with Terraform.
4. Build or select approved VM images with Packer.
5. Bootstrap first boot with cloud-init.
6. Configure hosts with Ansible.
7. Bootstrap Kubernetes using the selected distribution's supported lifecycle tooling.
8. Install identity and certificate prerequisites.
9. Install Istio and establish strict mTLS for enrolled workloads.
10. Install secrets/KMS integration and policy enforcement.
11. Deploy Kafka, Spark, Iceberg REST Catalog and Trino with Helm/Argo CD.
12. Run security, interoperability, performance and recovery tests.
13. Publish evidence and mark requirements as passed only when independently verified.

## Managed Kubernetes

Terraform owns AKS/EKS/GKE resources. Ansible configures only separately managed hosts and supporting services. The managed provider owns the managed control plane; do not attempt to reconfigure it with Ansible.

## On-premises Kubernetes

Terraform owns supported network, storage and infrastructure resources. Packer/cloud-init prepare machines. Ansible prepares nodes. Use one documented cluster lifecycle owner (for example, RKE2 or kubeadm automation) and avoid competing Terraform/Ansible ownership of cluster state.

## Safety

- Plan before apply.
- Require approval for destructive changes.
- Never store unredacted Terraform plans or state in public artifacts.
- Use short-lived credentials.
- Keep provider credentials out of inventories and vars files.
- Back up control-plane and data-plane state using tested procedures.
