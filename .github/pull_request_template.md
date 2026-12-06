## Change summary

<!-- What changed and why? -->

## Scope and ownership

- [ ] Terraform owns only infrastructure lifecycle.
- [ ] Ansible owns only host configuration.
- [ ] Kubernetes application ownership is not duplicated between Helm and Argo CD.
- [ ] Provider-specific behavior and limitations are documented.

## Security review

- [ ] No credentials, private keys, kubeconfigs, state files or sensitive plans are committed.
- [ ] Dependencies, providers, images and charts are pinned where applicable.
- [ ] Identity and least-privilege requirements are documented.
- [ ] PQC claims are backed by interoperability evidence; no unsupported compliance claim is made.
- [ ] Failure and downgrade behavior are explicit for protected paths.

## Validation evidence

- [ ] Terraform fmt / init / validate
- [ ] Ansible lint / syntax check
- [ ] YAML validation
- [ ] Relevant unit or integration tests
- [ ] Security and negative tests

Paste run links and summarize any skipped checks with reasons.

## Operational impact

- Rollback or recovery:
- Required permissions:
- Cost or quota impact:
- Data migration or downtime:
