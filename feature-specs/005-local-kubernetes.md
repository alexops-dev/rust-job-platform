# 005: Local Kubernetes application deployment

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Deployment PoC. **Depends on:** 003, 004.

## Outcome

Deploy the service to a local cluster and observe scheduling, readiness, persistence, and replacement.

## User stories

1. An operator deploys and reaches the API from the workstation.
2. An operator replaces API pods without losing stored jobs.

## Functional requirements

- **FR-005-01:** Provide a documented local cluster setup and application manifests with a namespace, Deployment, Service, configuration, local secret bootstrap, probes, and resource requests/limits.
- **FR-005-02:** Deploy one PostgreSQL instance with persistent storage and a documented StorageClass and reclaim behavior.
- **FR-005-03:** Reach the API through a local port-forward initially; do not require public ingress.
- **FR-005-04:** Define database migration execution and ordering before application readiness, without racing replicas.
- **FR-005-05:** Keep credentials out of tracked manifests and document separate handling for stateless cleanup and destructive data removal.

## Acceptance scenarios and success criteria for later verification

- **AC-005-01:** Create the lab, deploy a locally built image, port-forward, submit a job, and retrieve it.
- **AC-005-02:** Delete an API pod, wait for replacement, and retrieve the existing job.
- **AC-005-03:** Restart the PostgreSQL pod without deleting its PVC and verify persistence. Inspect probes, resources, events, and logs.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Argo CD, public ingress, database HA, automatic cloud storage, and node-level disaster recovery.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 005: Local Kubernetes application deployment.

SPECIFY_FEATURE_DIRECTORY=specs/005-local-kubernetes

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Deploy the service to a local cluster and observe scheduling, readiness, persistence, and replacement.

## User stories

1. An operator deploys and reaches the API from the workstation.
2. An operator replaces API pods without losing stored jobs.

## Functional requirements

- **FR-005-01:** Provide a documented local cluster setup and application manifests with a namespace, Deployment, Service, configuration, local secret bootstrap, probes, and resource requests/limits.
- **FR-005-02:** Deploy one PostgreSQL instance with persistent storage and a documented StorageClass and reclaim behavior.
- **FR-005-03:** Reach the API through a local port-forward initially; do not require public ingress.
- **FR-005-04:** Define database migration execution and ordering before application readiness, without racing replicas.
- **FR-005-05:** Keep credentials out of tracked manifests and document separate handling for stateless cleanup and destructive data removal.

## Acceptance scenarios and success criteria for later verification

- **AC-005-01:** Create the lab, deploy a locally built image, port-forward, submit a job, and retrieve it.
- **AC-005-02:** Delete an API pod, wait for replacement, and retrieve the existing job.
- **AC-005-03:** Restart the PostgreSQL pod without deleting its PVC and verify persistence. Inspect probes, resources, events, and logs.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Argo CD, public ingress, database HA, automatic cloud storage, and node-level disaster recovery.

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
