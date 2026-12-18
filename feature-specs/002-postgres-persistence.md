# 002: Durable job storage

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Deployment PoC. **Depends on:** 001.

## Outcome

Preserve submitted jobs across API restarts and make database failure visible.

## User stories

1. A developer restarts the API without losing accepted jobs.
2. An operator initializes a clean database predictably and diagnoses unavailable storage.

## Functional requirements

- **FR-002-01:** Replace temporary storage with PostgreSQL while preserving the API contract.
- **FR-002-02:** Version the initial schema in migrations; document initialization, migration tracking, and an external local database prerequisite.
- **FR-002-03:** Return success for submission only after the record is committed. A failed write must never appear accepted.
- **FR-002-04:** Readiness must fail when the required database cannot be reached; liveness must remain independent of database availability.
- **FR-002-05:** Read connection configuration from the environment, bound connection acquisition, and avoid credentials in logs or source.

## Acceptance scenarios and success criteria for later verification

- **AC-002-01:** Submit a job, restart the API, and retrieve the unchanged record from the same database.
- **AC-002-02:** Initialize an empty database, rerun migration setup, and verify no duplicate schema change or data loss.
- **AC-002-03:** Stop the database: readiness fails, liveness stays healthy, and job operations fail within the documented timeout. Restore it and verify recovery.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Worker execution, distributed database availability, Docker Compose, and rollout-compatible schema evolution beyond the baseline.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 002: Durable job storage.

SPECIFY_FEATURE_DIRECTORY=specs/002-postgres-persistence

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Compatibility boundary: replace feature 001 temporary in-memory storage and expected restart data loss with durable storage. This intentionally supersedes its FR-015 and restart-loss scenarios only; preserve its public API and queued-only behavior. Do not modify the existing feature 001 specification.

Preserve submitted jobs across API restarts and make database failure visible.

## User stories

1. A developer restarts the API without losing accepted jobs.
2. An operator initializes a clean database predictably and diagnoses unavailable storage.

## Functional requirements

- **FR-002-01:** Replace temporary storage with PostgreSQL while preserving the API contract.
- **FR-002-02:** Version the initial schema in migrations; document initialization, migration tracking, and an external local database prerequisite.
- **FR-002-03:** Return success for submission only after the record is committed. A failed write must never appear accepted.
- **FR-002-04:** Readiness must fail when the required database cannot be reached; liveness must remain independent of database availability.
- **FR-002-05:** Read connection configuration from the environment, bound connection acquisition, and avoid credentials in logs or source.

## Acceptance scenarios and success criteria for later verification

- **AC-002-01:** Submit a job, restart the API, and retrieve the unchanged record from the same database.
- **AC-002-02:** Initialize an empty database, rerun migration setup, and verify no duplicate schema change or data loss.
- **AC-002-03:** Stop the database: readiness fails, liveness stays healthy, and job operations fail within the documented timeout. Restore it and verify recovery.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Worker execution, distributed database availability, Docker Compose, and rollout-compatible schema evolution beyond the baseline.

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
