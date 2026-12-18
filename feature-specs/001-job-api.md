# 001: Job API and process health

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Deployment PoC. **Depends on:** None.

## Outcome

Submit and inspect a text-report job through a small, well-defined HTTP API.

## User stories

1. A developer submits valid text and receives a job identifier and queued status.
2. A developer retrieves the same job, or gets an understandable response for unknown or malformed identifiers.
3. An operator checks process health and stops the server without an abrupt request termination.

## Functional requirements

- **FR-001-01:** Expose POST /jobs, GET /jobs/{id}, GET /health/live, and GET /health/ready. POST returns 202; retrieval returns 200; unknown IDs return 404.
- **FR-001-02:** Support only text_report; enforce the text and body limits in the overview. Document JSON examples and consistent 4xx errors.
- **FR-001-03:** Use temporary in-process storage for this feature only. State explicitly that restarting loses jobs and that execution is deferred.
- **FR-001-04:** Assign UUIDs and UTC timestamps. Expose status without internal implementation details.
- **FR-001-05:** Emit structured request logs with a request identifier and support bounded graceful shutdown. Readiness reports initialized process state; feature 002 adds the database check.

## Acceptance scenarios and success criteria for later verification

- **AC-001-01:** Given valid text, POST then GET returns the same ID, payload, timestamps, and queued state.
- **AC-001-02:** Empty/whitespace text, unsupported type, invalid JSON, malformed UUIDs, and over-limit input produce documented 4xx responses. A subsequent valid request still succeeds.
- **AC-001-03:** Health endpoints return success while ready; shutdown stops accepting requests and completes or times out in-flight work within a documented bound.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Persistence, worker execution, Docker, CI, Kubernetes, authentication, and a frontend.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 001: Job API and process health.

SPECIFY_FEATURE_DIRECTORY=specs/001-job-api-health

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Feature 001 already exists at specs/001-job-api-health/spec.md. Do not overwrite or regenerate it unless I explicitly ask. This prompt is supplied for reference only.

Submit and inspect a text-report job through a small, well-defined HTTP API.

## User stories

1. A developer submits valid text and receives a job identifier and queued status.
2. A developer retrieves the same job, or gets an understandable response for unknown or malformed identifiers.
3. An operator checks process health and stops the server without an abrupt request termination.

## Functional requirements

- **FR-001-01:** Expose POST /jobs, GET /jobs/{id}, GET /health/live, and GET /health/ready. POST returns 202; retrieval returns 200; unknown IDs return 404.
- **FR-001-02:** Support only text_report; enforce the text and body limits in the overview. Document JSON examples and consistent 4xx errors.
- **FR-001-03:** Use temporary in-process storage for this feature only. State explicitly that restarting loses jobs and that execution is deferred.
- **FR-001-04:** Assign UUIDs and UTC timestamps. Expose status without internal implementation details.
- **FR-001-05:** Emit structured request logs with a request identifier and support bounded graceful shutdown. Readiness reports initialized process state; feature 002 adds the database check.

## Acceptance scenarios and success criteria for later verification

- **AC-001-01:** Given valid text, POST then GET returns the same ID, payload, timestamps, and queued state.
- **AC-001-02:** Empty/whitespace text, unsupported type, invalid JSON, malformed UUIDs, and over-limit input produce documented 4xx responses. A subsequent valid request still succeeds.
- **AC-001-03:** Health endpoints return success while ready; shutdown stops accepting requests and completes or times out in-flight work within a documented bound.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Persistence, worker execution, Docker, CI, Kubernetes, authentication, and a frontend.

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
