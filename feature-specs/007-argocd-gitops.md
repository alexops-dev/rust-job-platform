# 007: Argo CD deployment reconciliation

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Deployment PoC. **Depends on:** 005, 006.

## Outcome

Use a reviewed Git change to deploy the desired application version locally.

## User stories

1. An operator updates the desired image in Git and sees Argo CD reconcile it.
2. An operator diagnoses a failed sync or unintended manual change.

## Functional requirements

- **FR-007-01:** Bootstrap a pinned non-HA Argo CD installation and define an Application tracking the dev overlay.
- **FR-007-02:** Keep deployment intent in Git and reference the image by digest. Begin with a manual deployment PR.
- **FR-007-03:** Enable automated sync and self-healing for application resources; explicitly define pruning boundaries and protect database/PVC resources from automatic destructive pruning.
- **FR-007-04:** Keep Argo CD access private. Use outbound repository polling so no public webhook or CI-to-cluster credentials are required.
- **FR-007-05:** Record sync/health checks and explain when laptop shutdown or an unreachable repository delays reconciliation.

## Acceptance scenarios and success criteria for later verification

- **AC-007-01:** Merge a valid image-digest change and verify Argo CD reports the intended revision and the service runs that image.
- **AC-007-02:** Change a managed stateless field directly in the cluster and verify self-healing restores the Git value.
- **AC-007-03:** Introduce an invalid reference in a controlled change, diagnose the failed rollout, revert the Git change, and verify recovery.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Workers, production HA, public Argo CD endpoints, automatic image updater, and automatic deployment PR creation.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 007: Argo CD deployment reconciliation.

SPECIFY_FEATURE_DIRECTORY=specs/007-argocd-gitops

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Use a reviewed Git change to deploy the desired application version locally.

## User stories

1. An operator updates the desired image in Git and sees Argo CD reconcile it.
2. An operator diagnoses a failed sync or unintended manual change.

## Functional requirements

- **FR-007-01:** Bootstrap a pinned non-HA Argo CD installation and define an Application tracking the dev overlay.
- **FR-007-02:** Keep deployment intent in Git and reference the image by digest. Begin with a manual deployment PR.
- **FR-007-03:** Enable automated sync and self-healing for application resources; explicitly define pruning boundaries and protect database/PVC resources from automatic destructive pruning.
- **FR-007-04:** Keep Argo CD access private. Use outbound repository polling so no public webhook or CI-to-cluster credentials are required.
- **FR-007-05:** Record sync/health checks and explain when laptop shutdown or an unreachable repository delays reconciliation.

## Acceptance scenarios and success criteria for later verification

- **AC-007-01:** Merge a valid image-digest change and verify Argo CD reports the intended revision and the service runs that image.
- **AC-007-02:** Change a managed stateless field directly in the cluster and verify self-healing restores the Git value.
- **AC-007-03:** Introduce an invalid reference in a controlled change, diagnose the failed rollout, revert the Git change, and verify recovery.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Workers, production HA, public Argo CD endpoints, automatic image updater, and automatic deployment PR creation.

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
