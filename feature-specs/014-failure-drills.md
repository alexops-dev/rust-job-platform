# 014: Controlled failure and GitOps recovery drills

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Operations. **Depends on:** 009, 011, 013.

## Outcome

Practice diagnosing common failures and recovering with evidence.

## User stories

1. An operator distinguishes failed probes, bad images, database downtime, and configuration drift.
2. An operator restores service and writes a short incident account.

## Functional requirements

- **FR-014-01:** Provide separate reversible drills for a broken readiness probe, invalid image, database outage, manual stateless drift, and killed worker.
- **FR-014-02:** For every drill record preconditions, expected signal, diagnostic commands, recovery action, and observed result.
- **FR-014-03:** Recover desired deployment configuration through a Git change or Git revert; reconcile diagnostic direct mutations.
- **FR-014-04:** Verify persistent data remains intact after recovery and account for migration compatibility before rolling back images.
- **FR-014-05:** Run destructive or disruptive experiments only in the selected lab environment; leave the environment healthy after each drill.

## Acceptance scenarios and success criteria for later verification

- **AC-014-01:** Run each drill and demonstrate its expected health/log/metric signal.
- **AC-014-02:** Recover from the broken rollout through Git and verify Argo CD desired revision and application behavior.
- **AC-014-03:** Verify known records remain readable and new jobs complete after every recovery.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Chaos platforms, production fault injection, real alert delivery, and tests of cloud provider outages.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 014: Controlled failure and GitOps recovery drills.

SPECIFY_FEATURE_DIRECTORY=specs/014-failure-drills

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Practice diagnosing common failures and recovering with evidence.

## User stories

1. An operator distinguishes failed probes, bad images, database downtime, and configuration drift.
2. An operator restores service and writes a short incident account.

## Functional requirements

- **FR-014-01:** Provide separate reversible drills for a broken readiness probe, invalid image, database outage, manual stateless drift, and killed worker.
- **FR-014-02:** For every drill record preconditions, expected signal, diagnostic commands, recovery action, and observed result.
- **FR-014-03:** Recover desired deployment configuration through a Git change or Git revert; reconcile diagnostic direct mutations.
- **FR-014-04:** Verify persistent data remains intact after recovery and account for migration compatibility before rolling back images.
- **FR-014-05:** Run destructive or disruptive experiments only in the selected lab environment; leave the environment healthy after each drill.

## Acceptance scenarios and success criteria for later verification

- **AC-014-01:** Run each drill and demonstrate its expected health/log/metric signal.
- **AC-014-02:** Recover from the broken rollout through Git and verify Argo CD desired revision and application behavior.
- **AC-014-03:** Verify known records remain readable and new jobs complete after every recovery.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Chaos platforms, production fault injection, real alert delivery, and tests of cloud provider outages.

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
