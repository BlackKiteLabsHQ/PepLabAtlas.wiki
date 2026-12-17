# Maintenance and Governance

## Project status

The project is in maintenance/finalised state following the December 2026 audit. Do not add features or perform routine refactoring. Dependency changes are limited to the scheduled monthly Dependabot process. Additional changes should be made only to address a major security vulnerability or a material defect that prevents the documented application from operating safely.

## Automated checks

GitHub Actions CI runs on pushes and pull requests. It type-checks and lints the project, runs unit and Firestore rules tests, and builds the production bundle. GitHub repository-level CodeQL default setup performs JavaScript/TypeScript security analysis. Keep default setup enabled; do not add a competing advanced CodeQL workflow unless the repository is deliberately migrated to advanced setup.

Dependabot checks Bun dependencies and GitHub Actions monthly, with minor and patch updates grouped to reduce routine update noise.

## Change discipline

1. Confirm that a proposed change addresses a material defect or major security vulnerability.
2. Review the current repository documentation and tests before editing.
3. Preserve evidence provenance and applicability caveats; never invent missing source metadata.
4. Do not change scientific claims or interaction severities without source-specific support.
5. Run the documented lint, unit, Firestore rules, and production build checks as appropriate.
6. Update documentation to match verified behaviour.
7. Do not deploy without the project owner's explicit deployment decision.

## Licensing

The repository's `LICENSE` is authoritative. The project README describes restrictions on production/commercial deployment, offering for sale, or sale without a separate written commercial agreement. Do not treat public source availability as permission for commercial use. Obtain South African legal review for questions of enforceability; this Wiki is not legal advice.

## Canonical records

Use the repository README, `LICENSE`, `docs/audit-remediation-2026-12.md`, and other current `docs/` records as the source of truth.
