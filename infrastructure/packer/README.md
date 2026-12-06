# Packer image workflow

Initially use Packer only for self-managed on-premises nodes. Managed cloud worker images remain provider-managed unless a supported custom-image mechanism is explicitly selected.

1. Pin maintained OS source image and Packer plugins.
2. Apply approved updates and baseline.
3. Remove build credentials and machine-specific identity.
4. Scan and attest the image.
5. Publish immutable image ID and provenance.
6. Validate on a disposable node before promotion.
