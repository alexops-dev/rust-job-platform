# 016: Optional remote K3s lab

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Optional extension. **Depends on:** 015.

## Outcome

Run the same learning service on a remote Linux host without depending on paid infrastructure.

## User stories

1. An operator checks provider eligibility/capacity and decides whether a free remote lab is practical.
2. An operator deploys and recovers the service on a remote host while keeping administration private.

## Functional requirements

- **FR-016-01:** Validate current free resource eligibility, limits, regional capacity, storage/network charges, and reclamation terms before provisioning. Proceed only with an explicitly chosen eligible resource.
- **FR-016-02:** Use a supported Linux host and record architecture, resource sizing, OS updates, firewall, SSH access, and persistent storage assumptions.
- **FR-016-03:** Keep Kubernetes administration, Argo CD, and PostgreSQL private; reach services through an SSH tunnel or equivalent private access.
- **FR-016-04:** Reuse the application image and GitOps configuration with a remote overlay; verify the remote CPU architecture is supported.
- **FR-016-05:** Document backup off the remote host, provider reclamation recovery, and teardown of all billable-capable resources. If free capacity is unavailable, retain the working local lab.

## Acceptance scenarios and success criteria for later verification

- **AC-016-01:** Record the selected resource and cost/eligibility checks without creating a paid substitute.
- **AC-016-02:** Reach the private service through the documented access path, submit and complete a job, and verify GitOps updates.
- **AC-016-03:** Restart the host and verify recovery; take an off-host backup and demonstrate a restore in an isolated target.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Managed Kubernetes, public anonymous API exposure, domain purchase, cloud HA, and any required paid account upgrade.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 016: Optional remote K3s lab.

SPECIFY_FEATURE_DIRECTORY=specs/016-optional-remote-k3s

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Run the same learning service on a remote Linux host without depending on paid infrastructure.

## User stories

1. An operator checks provider eligibility/capacity and decides whether a free remote lab is practical.
2. An operator deploys and recovers the service on a remote host while keeping administration private.

## Functional requirements

- **FR-016-01:** Validate current free resource eligibility, limits, regional capacity, storage/network charges, and reclamation terms before provisioning. Proceed only with an explicitly chosen eligible resource.
- **FR-016-02:** Use a supported Linux host and record architecture, resource sizing, OS updates, firewall, SSH access, and persistent storage assumptions.
- **FR-016-03:** Keep Kubernetes administration, Argo CD, and PostgreSQL private; reach services through an SSH tunnel or equivalent private access.
- **FR-016-04:** Reuse the application image and GitOps configuration with a remote overlay; verify the remote CPU architecture is supported.
- **FR-016-05:** Document backup off the remote host, provider reclamation recovery, and teardown of all billable-capable resources. If free capacity is unavailable, retain the working local lab.

## Acceptance scenarios and success criteria for later verification

- **AC-016-01:** Record the selected resource and cost/eligibility checks without creating a paid substitute.
- **AC-016-02:** Reach the private service through the documented access path, submit and complete a job, and verify GitOps updates.
- **AC-016-03:** Restart the host and verify recovery; take an off-host backup and demonstrate a restore in an isolated target.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Managed Kubernetes, public anonymous API exposure, domain purchase, cloud HA, and any required paid account upgrade.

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
