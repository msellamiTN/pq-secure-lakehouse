# Kubernetes platform

Helm is the packaging/release layer. Kustomize provides environment overlays. Argo CD reconciles Git state. Do not manage the same release simultaneously with Terraform Helm resources and Argo CD.

Pin chart versions and container image digests. All charts and manifests must pass schema validation, policy checks and environment-specific tests before promotion.
