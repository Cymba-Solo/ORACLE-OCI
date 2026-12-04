# OCI Migration Orchestrator

**Repeatable cloud migration. Controlled execution. Auditable outcomes.**

Independent engineering project by J. C. Glover, systems architect, infrastructure engineer, inventor and published author. The project explores standardizing enterprise migration workflows into Oracle Cloud Infrastructure (OCI).

## Engineering objectives

- Configuration-driven, repeatable migration workflows
- Migration readiness and validation
- Deployment automation and operational governance
- Evidence collection and controlled rollback

## Browse the application

- [Application source and setup instructions](oci-migration-orchestrator/README.md)
- [Python package](oci-migration-orchestrator/ocio/), [tests](oci-migration-orchestrator/tests/), and [runbook](oci-migration-orchestrator/RUNBOOK.md)
- [Interactive migration guide](repeatable-oci-migrations.html)

The original application archive has been extracted to browsable repository paths. ZIP integrity was checked during publication. Application execution and live tenancy validation have not been performed in this publication session. The original R4 evidence archive remains downloadable below.

## Available packages

| Package | Description |
|---|---|
| [OCI Migration Control R4](OCI_Migration_Control_CURRENT_DATA_ONLY_R4.zip) | Published R4 archive; contents and execution status pending review. |
| [Repeatable OCI Migrations 1.0.0](repeatable-oci-migrations-1.0.0.zip) | Published version 1.0.0 archive; contents and execution status pending review. |

## Evaluation workflow

```mermaid
flowchart LR
 A[Inventory and requirements] --> B[Migration plan]
 B --> C[Readiness checks]
 C --> D[Controlled execution]
 D --> E[Validation and evidence]
 E --> F[Acceptance or rollback]
```

This diagram represents the intended engineering workflow, not a verified implementation map.

## Status and safe evaluation

The archives are available for inspection. Automated validation, dependency requirements, installation procedures and production readiness have not yet been independently verified. Inspect archives in an isolated environment before execution; do not supply production credentials or initiate live migrations until the relevant procedures and permissions are reviewed.

## About the architect

J. C. Glover has more than 20 years of enterprise infrastructure engineering experience across cloud migration, virtualization, identity, security and automation.

[Professional profile](https://www.linkedin.com/in/j-c-glover-99ba556b)

## Disclaimer

Independent project; not an official Oracle product or an endorsement by Oracle. No open-source license is implied by public repository access.
