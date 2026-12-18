# 003: Container packaging and local development

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Deployment PoC. **Depends on:** 002.

## Outcome

Run the API and database from a clean checkout with a repeatable container workflow.

## User stories

1. A developer starts the stack without installing a database server directly.
2. A developer rebuilds the API while retaining database state.

## Functional requirements

- **FR-003-01:** Provide documented build, start, stop, log, and cleanup operations. Normal stop must preserve the database volume.
- **FR-003-02:** Package the application with a build stage and a separate runtime stage, run the application as non-root, and keep build tooling out of the runtime image.
- **FR-003-03:** Make startup tolerate delayed database readiness and fail clearly for invalid configuration. Document how migrations are run.
- **FR-003-04:** Bind local development access to loopback; keep database credentials in untracked local input with a placeholder-only example.
- **FR-003-05:** Exclude source-control metadata, secrets, and unnecessary build context; support the developer machine architecture and document it.

## Acceptance scenarios and success criteria for later verification

- **AC-003-01:** From a clean checkout with prerequisites, start the stack, submit a job, restart it, and retrieve the same job.
- **AC-003-02:** Inspect the runtime user and verify it is non-root; verify the image can start using its documented configuration.
- **AC-003-03:** Delay database availability and verify bounded retries or an actionable recoverable startup failure. Normal stop/start preserves records.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Kubernetes, release publishing, multi-architecture registry delivery, worker execution, and production database operations.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 003: Container packaging and local development.

SPECIFY_FEATURE_DIRECTORY=specs/003-docker-workflow

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Run the API and database from a clean checkout with a repeatable container workflow.

## User stories

1. A developer starts the stack without installing a database server directly.
2. A developer rebuilds the API while retaining database state.

## Functional requirements

- **FR-003-01:** Provide documented build, start, stop, log, and cleanup operations. Normal stop must preserve the database volume.
- **FR-003-02:** Package the application with a build stage and a separate runtime stage, run the application as non-root, and keep build tooling out of the runtime image.
- **FR-003-03:** Make startup tolerate delayed database readiness and fail clearly for invalid configuration. Document how migrations are run.
- **FR-003-04:** Bind local development access to loopback; keep database credentials in untracked local input with a placeholder-only example.
- **FR-003-05:** Exclude source-control metadata, secrets, and unnecessary build context; support the developer machine architecture and document it.

## Acceptance scenarios and success criteria for later verification

- **AC-003-01:** From a clean checkout with prerequisites, start the stack, submit a job, restart it, and retrieve the same job.
- **AC-003-02:** Inspect the runtime user and verify it is non-root; verify the image can start using its documented configuration.
- **AC-003-03:** Delay database availability and verify bounded retries or an actionable recoverable startup failure. Normal stop/start preserves records.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Kubernetes, release publishing, multi-architecture registry delivery, worker execution, and production database operations.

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
