# 008: Durable background job processing

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Working service. **Depends on:** 007.

## Outcome

Complete accepted text-report jobs and recover work when a worker disappears.

## User stories

1. A developer submits text and later receives its deterministic report.
2. An operator runs multiple workers or restarts one without permanently stranding jobs.

## Functional requirements

- **FR-008-01:** Process queued text_report jobs and store the defined character/word count report. Preserve the existing submission and retrieval contract.
- **FR-008-02:** Persist lifecycle transitions and attempt information; define a maximum of three attempts and a bounded retry delay.
- **FR-008-03:** Claim work atomically with a lease; allow an expired lease to be reclaimed and fence updates so an expired owner cannot overwrite a new attempt.
- **FR-008-04:** Guarantee one authoritative final report per job despite at-least-once processing. Do not claim exactly-once execution.
- **FR-008-05:** Support graceful termination and bound lease renewal/expiry. Invalid or repeatedly failing jobs reach failed with a safe diagnostic.

## Acceptance scenarios and success criteria for later verification

- **AC-008-01:** Submit known Unicode/whitespace input and verify the exact expected counts and terminal success.
- **AC-008-02:** Run two workers against the same database and verify each job has one authoritative final result with valid transitions.
- **AC-008-03:** Kill a worker after claiming a job and verify recovery after lease expiry; an expired owner cannot commit a stale result.
- **AC-008-04:** Use a controlled test failure to verify bounded retries and final failure without poisoning other jobs.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

External side effects, arbitrary code execution, a message broker, scheduled jobs, and a web UI.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 008: Durable background job processing.

SPECIFY_FEATURE_DIRECTORY=specs/008-background-worker

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Compatibility boundary: introduce processing transitions and results in place of the earlier queued-only lifecycle. Preserve job submission/retrieval compatibility. Do not silently rewrite earlier specifications.

Complete accepted text-report jobs and recover work when a worker disappears.

## User stories

1. A developer submits text and later receives its deterministic report.
2. An operator runs multiple workers or restarts one without permanently stranding jobs.

## Functional requirements

- **FR-008-01:** Process queued text_report jobs and store the defined character/word count report. Preserve the existing submission and retrieval contract.
- **FR-008-02:** Persist lifecycle transitions and attempt information; define a maximum of three attempts and a bounded retry delay.
- **FR-008-03:** Claim work atomically with a lease; allow an expired lease to be reclaimed and fence updates so an expired owner cannot overwrite a new attempt.
- **FR-008-04:** Guarantee one authoritative final report per job despite at-least-once processing. Do not claim exactly-once execution.
- **FR-008-05:** Support graceful termination and bound lease renewal/expiry. Invalid or repeatedly failing jobs reach failed with a safe diagnostic.

## Acceptance scenarios and success criteria for later verification

- **AC-008-01:** Submit known Unicode/whitespace input and verify the exact expected counts and terminal success.
- **AC-008-02:** Run two workers against the same database and verify each job has one authoritative final result with valid transitions.
- **AC-008-03:** Kill a worker after claiming a job and verify recovery after lease expiry; an expired owner cannot commit a stale result.
- **AC-008-04:** Use a controlled test failure to verify bounded retries and final failure without poisoning other jobs.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

External side effects, arbitrary code execution, a message broker, scheduled jobs, and a web UI.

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
