# Scripts

Scripts are thin orchestration wrappers. Prefer native tool commands.

Every script must use strict shell mode, validate inputs/tools, never print secrets, support dry-run/plan where relevant, fail non-zero on validation failure and document side effects.
