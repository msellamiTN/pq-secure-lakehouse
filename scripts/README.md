# Scripts

Scripts are thin orchestration wrappers. Prefer native Terraform, Ansible, Helm and validation tool commands over custom reimplementations.

Every script must:
- use strict shell mode
- validate required variables and tools
- avoid printing secrets
- support dry-run/plan modes where relevant
- return non-zero on failed validation
- document expected inputs and side effects
