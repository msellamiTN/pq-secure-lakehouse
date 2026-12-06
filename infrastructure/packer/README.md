# Packer

Use Packer only where immutable VM images are needed (typically on-premises and self-managed Kubernetes nodes). Build images from approved base images, apply minimum OS configuration and security updates, scan the resulting artifacts, record provenance, and publish immutable image identifiers.

Managed Kubernetes node images remain provider-managed unless a provider-supported custom-image workflow is explicitly selected.
