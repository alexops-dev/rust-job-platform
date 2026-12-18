# 012: Encrypted GitOps secrets

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Operations. **Depends on:** 007; apply to 010–011 if implemented.

## Outcome

Version encrypted environment secrets while keeping decryption authority outside the repository.

## User stories

1. An operator rebuilds secret resources from encrypted manifests and an external key.
2. An operator rotates a database credential without committing plaintext.

## Functional requirements

- **FR-012-01:** Encrypt secret manifests before committing them and document which metadata remains visible.
- **FR-012-02:** Keep the private decryption key outside Git; define operator key backup and recovery.
- **FR-012-03:** Select and document an actual Argo CD decryption integration; encrypted files must not be assumed to work with plain Kustomize alone.
- **FR-012-04:** Ensure plaintext render output and credentials do not enter CI artifacts, logs, diffs, or committed temporary files.
- **FR-012-05:** Define and exercise rotation, including changing the real database account credential and updating workloads safely.

## Acceptance scenarios and success criteria for later verification

- **AC-012-01:** Inspect committed content and history for the test credential and verify only approved encrypted content is tracked.
- **AC-012-02:** Render/sync using an externally supplied key and verify the workload connects.
- **AC-012-03:** Remove the key in a disposable test: rendering fails visibly without publishing plaintext. Restore it and reconcile.
- **AC-012-04:** Rotate a test credential, verify the new one works, and verify the old credential no longer authenticates.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

An organization-wide secrets service, cloud KMS, automatic key escrow, and a production rotation guarantee.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 012: Encrypted GitOps secrets.

SPECIFY_FEATURE_DIRECTORY=specs/012-encrypted-secrets

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Version encrypted environment secrets while keeping decryption authority outside the repository.

## User stories

1. An operator rebuilds secret resources from encrypted manifests and an external key.
2. An operator rotates a database credential without committing plaintext.

## Functional requirements

- **FR-012-01:** Encrypt secret manifests before committing them and document which metadata remains visible.
- **FR-012-02:** Keep the private decryption key outside Git; define operator key backup and recovery.
- **FR-012-03:** Select and document an actual Argo CD decryption integration; encrypted files must not be assumed to work with plain Kustomize alone.
- **FR-012-04:** Ensure plaintext render output and credentials do not enter CI artifacts, logs, diffs, or committed temporary files.
- **FR-012-05:** Define and exercise rotation, including changing the real database account credential and updating workloads safely.

## Acceptance scenarios and success criteria for later verification

- **AC-012-01:** Inspect committed content and history for the test credential and verify only approved encrypted content is tracked.
- **AC-012-02:** Render/sync using an externally supplied key and verify the workload connects.
- **AC-012-03:** Remove the key in a disposable test: rendering fails visibly without publishing plaintext. Restore it and reconcile.
- **AC-012-04:** Rotate a test credential, verify the new one works, and verify the old credential no longer authenticates.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

An organization-wide secrets service, cloud KMS, automatic key escrow, and a production rotation guarantee.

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
