# 013: Database backup and verified restore

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Operations. **Depends on:** 008, 012.

## Outcome

Recover application data from an independently stored backup.

## User stories

1. An operator produces a backup outside the cluster and source repository.
2. An operator restores it into a clean database and proves existing jobs are usable.

## Functional requirements

- **FR-013-01:** Provide an explicit logical backup operation with timestamp, schema/application version, completion status, and safe credential handling.
- **FR-013-02:** Store backups outside Git and outside the cluster data volume; define local retention and access controls.
- **FR-013-03:** Restore into a clean isolated target first, verify data and API behavior, and document the cutover decision.
- **FR-013-04:** State that GitOps restores configuration but not database contents.
- **FR-013-05:** Record measured backup/restore duration and data recovery point without inventing production RPO/RTO guarantees.

## Acceptance scenarios and success criteria for later verification

- **AC-013-01:** Create known completed and queued jobs, back up, restore to a fresh target, and verify records and reports match.
- **AC-013-02:** Use the API and worker against the restored target and verify further submissions complete.
- **AC-013-03:** Supply an incomplete/corrupt backup and verify a clear restore failure without damaging the original database.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Point-in-time recovery, a managed backup service, cross-region replication, and automated deletion of the source database.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 013: Database backup and verified restore.

SPECIFY_FEATURE_DIRECTORY=specs/013-backup-restore

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Recover application data from an independently stored backup.

## User stories

1. An operator produces a backup outside the cluster and source repository.
2. An operator restores it into a clean database and proves existing jobs are usable.

## Functional requirements

- **FR-013-01:** Provide an explicit logical backup operation with timestamp, schema/application version, completion status, and safe credential handling.
- **FR-013-02:** Store backups outside Git and outside the cluster data volume; define local retention and access controls.
- **FR-013-03:** Restore into a clean isolated target first, verify data and API behavior, and document the cutover decision.
- **FR-013-04:** State that GitOps restores configuration but not database contents.
- **FR-013-05:** Record measured backup/restore duration and data recovery point without inventing production RPO/RTO guarantees.

## Acceptance scenarios and success criteria for later verification

- **AC-013-01:** Create known completed and queued jobs, back up, restore to a fresh target, and verify records and reports match.
- **AC-013-02:** Use the API and worker against the restored target and verify further submissions complete.
- **AC-013-03:** Supply an incomplete/corrupt backup and verify a clear restore failure without damaging the original database.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Point-in-time recovery, a managed backup service, cross-region replication, and automated deletion of the source database.

Specification instructions:
- Produce user stories, testable functional requirements, acceptance scenarios, edge cases, key entities where applicable, assumptions, dependencies, explicit exclusions, and measurable success criteria using the installed Spec Kit template.
- Treat the operator or contributor as the user for infrastructure features. Preserve named project tools where they define the learning outcome, but do not produce implementation designs, manifests, code, or invented performance targets.
- Do not ask clarification questions or run /speckit-clarify now. Record reasonable defaults as provisional assumptions. Keep material unresolved choices in a Deferred Clarifications section, with at most three NEEDS CLARIFICATION markers as supported by the installed template. Leave affected quality-checklist items incomplete and report the specification as draft, not ready for implementation.
- Generate only this feature's spec.md and its built-in checklists/requirements.md, plus the active feature metadata required by Specify. Do not invoke hooks or workflows that advance to clarification, planning, tasks, implementation, convergence, deployment, or provisioning.
- If the target spec.md already exists, report it and stop; do not overwrite existing work or create a duplicate directory.
- The existing constitution may still be an unfilled template. Do not treat placeholders or commented examples as ratified rules and do not generate or modify the constitution in this invocation.
- Do not run acceptance tests now, change application files, mark capabilities implemented, or mark custom reviewer checklists approved.
- Stop after this feature's draft specification and quality checklist. Report the exact output path, provisional assumptions, deferred questions, and checklist limitations. Wait for my next separate feature invocation.
```
