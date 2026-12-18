# 006: Immutable container image delivery

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Deployment PoC. **Depends on:** 004, 005.

## Outcome

Publish traceable images that the cluster can deploy by immutable reference.

## User stories

1. A maintainer merges passing code and obtains a published image tied to that commit.
2. An operator deploys the published image on the lab architecture.

## Functional requirements

- **FR-006-01:** Publish to GHCR only from trusted main-branch pushes or an explicitly designed trusted release path after required checks pass.
- **FR-006-02:** Attach source/revision metadata and record the immutable digest; optional commit tags supplement the digest.
- **FR-006-03:** Support linux/amd64 and linux/arm64, with build verification for both and a runtime smoke check on the local architecture.
- **FR-006-04:** Document registry package visibility and anonymous pulls for the public learning image.
- **FR-006-05:** Do not publish on untrusted PRs; restrict package write permission to the publishing job and define safe tag handling.

## Acceptance scenarios and success criteria for later verification

- **AC-006-01:** A trusted passing commit publishes an image whose metadata identifies that commit and whose manifest includes both required architectures.
- **AC-006-02:** A clean local cluster can pull the public image and run the API by digest.
- **AC-006-03:** A failed required check or an untrusted PR produces no release image.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Automatic deployment, automatic image discovery, signing infrastructure, and a paid registry.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 006: Immutable container image delivery.

SPECIFY_FEATURE_DIRECTORY=specs/006-image-publishing

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Publish traceable images that the cluster can deploy by immutable reference.

## User stories

1. A maintainer merges passing code and obtains a published image tied to that commit.
2. An operator deploys the published image on the lab architecture.

## Functional requirements

- **FR-006-01:** Publish to GHCR only from trusted main-branch pushes or an explicitly designed trusted release path after required checks pass.
- **FR-006-02:** Attach source/revision metadata and record the immutable digest; optional commit tags supplement the digest.
- **FR-006-03:** Support linux/amd64 and linux/arm64, with build verification for both and a runtime smoke check on the local architecture.
- **FR-006-04:** Document registry package visibility and anonymous pulls for the public learning image.
- **FR-006-05:** Do not publish on untrusted PRs; restrict package write permission to the publishing job and define safe tag handling.

## Acceptance scenarios and success criteria for later verification

- **AC-006-01:** A trusted passing commit publishes an image whose metadata identifies that commit and whose manifest includes both required architectures.
- **AC-006-02:** A clean local cluster can pull the public image and run the API by digest.
- **AC-006-03:** A failed required check or an untrusted PR produces no release image.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Automatic deployment, automatic image discovery, signing infrastructure, and a paid registry.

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
