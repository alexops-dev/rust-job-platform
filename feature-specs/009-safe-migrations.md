# 009: Compatible database changes during deployment

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Operations. **Depends on:** 008.

## Outcome

Change the schema without breaking the currently running application or its immediate rollback version.

## User stories

1. An operator runs a schema change once before a new application becomes ready.
2. An operator rolls back a compatible application version while retaining data.

## Functional requirements

- **FR-009-01:** Demonstrate an additive schema change using an expand/contract approach, such as an optional job label with a backward-compatible default.
- **FR-009-02:** Define a single migration execution mechanism, concurrency protection, timeout, failure reporting, and rollout ordering.
- **FR-009-03:** Document compatibility across old app/expanded schema and new app/expanded schema. Separate any destructive contraction into a future reviewed change.
- **FR-009-04:** Stop deployment progression when migration fails; do not mask failure with always-healthy probes.
- **FR-009-05:** Explain that image rollback does not revert schema or restore data; provide a recovery decision and backup prerequisite for unsafe changes.

## Acceptance scenarios and success criteria for later verification

- **AC-009-01:** Apply the expansion with the old application running and verify existing job operations still work.
- **AC-009-02:** Deploy the new application, then restore the previous image through Git and verify old records remain accessible.
- **AC-009-03:** Force a migration failure in a disposable test environment and verify the rollout fails visibly without silent data loss.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Destructive contract migrations, zero downtime claims without measurement, and automatic down migrations.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 009: Compatible database changes during deployment.

SPECIFY_FEATURE_DIRECTORY=specs/009-safe-migrations

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Change the schema without breaking the currently running application or its immediate rollback version.

## User stories

1. An operator runs a schema change once before a new application becomes ready.
2. An operator rolls back a compatible application version while retaining data.

## Functional requirements

- **FR-009-01:** Demonstrate an additive schema change using an expand/contract approach, such as an optional job label with a backward-compatible default.
- **FR-009-02:** Define a single migration execution mechanism, concurrency protection, timeout, failure reporting, and rollout ordering.
- **FR-009-03:** Document compatibility across old app/expanded schema and new app/expanded schema. Separate any destructive contraction into a future reviewed change.
- **FR-009-04:** Stop deployment progression when migration fails; do not mask failure with always-healthy probes.
- **FR-009-05:** Explain that image rollback does not revert schema or restore data; provide a recovery decision and backup prerequisite for unsafe changes.

## Acceptance scenarios and success criteria for later verification

- **AC-009-01:** Apply the expansion with the old application running and verify existing job operations still work.
- **AC-009-02:** Deploy the new application, then restore the previous image through Git and verify old records remain accessible.
- **AC-009-03:** Force a migration failure in a disposable test environment and verify the rollout fails visibly without silent data loss.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Destructive contract migrations, zero downtime claims without measurement, and automatic down migrations.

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
