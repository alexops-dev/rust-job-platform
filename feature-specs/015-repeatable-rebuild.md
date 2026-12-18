# 015: Rebuild the lab from versioned configuration

**Status:** Draft requirements input; not implemented. Clarification and implementation are deferred.

**Stage:** Operations. **Depends on:** 010, 012, 013, 014.

## Outcome

Recreate a deleted local lab using source control, externally held keys, and a verified backup.

## User stories

1. A developer sets up the lab from a clean checkout and documented prerequisites.
2. An operator deliberately replaces the cluster and restores known data.

## Functional requirements

- **FR-015-01:** Provide clearly named, repeatable bootstrap operations for the runtime, kind, prerequisites, Argo CD, external keys, and applications.
- **FR-015-02:** Detect existing resources and fail actionably for missing tools, insufficient capacity, bad configuration, or missing keys.
- **FR-015-03:** Separate non-destructive setup from explicitly named destructive teardown, including data implications.
- **FR-015-04:** Rebuild declarative resources from Git, then restore database data from an external backup and verify job completion.
- **FR-015-05:** Record required manual prerequisites honestly; do not claim a one-command setup while hiding required key or account steps.

## Acceptance scenarios and success criteria for later verification

- **AC-015-01:** Run setup twice and verify it does not duplicate or destroy resources.
- **AC-015-02:** Using a verified external backup, replace a disposable cluster, rebuild it, restore records, and complete a new job.
- **AC-015-03:** Start without the decryption key and verify a clear failure that does not erase existing data.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Host OS provisioning, loss of all external backups/keys, a universal cross-platform installer, and production disaster recovery guarantees.

## Ready-to-paste Specify description

Copy the entire block into Copilot chat. For feature 001, retain the already generated managed specification unless deliberately revising it.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 015: Rebuild the lab from versioned configuration.

SPECIFY_FEATURE_DIRECTORY=specs/015-repeatable-rebuild

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Recreate a deleted local lab using source control, externally held keys, and a verified backup.

## User stories

1. A developer sets up the lab from a clean checkout and documented prerequisites.
2. An operator deliberately replaces the cluster and restores known data.

## Functional requirements

- **FR-015-01:** Provide clearly named, repeatable bootstrap operations for the runtime, kind, prerequisites, Argo CD, external keys, and applications.
- **FR-015-02:** Detect existing resources and fail actionably for missing tools, insufficient capacity, bad configuration, or missing keys.
- **FR-015-03:** Separate non-destructive setup from explicitly named destructive teardown, including data implications.
- **FR-015-04:** Rebuild declarative resources from Git, then restore database data from an external backup and verify job completion.
- **FR-015-05:** Record required manual prerequisites honestly; do not claim a one-command setup while hiding required key or account steps.

## Acceptance scenarios and success criteria for later verification

- **AC-015-01:** Run setup twice and verify it does not duplicate or destroy resources.
- **AC-015-02:** Using a verified external backup, replace a disposable cluster, rebuild it, restore records, and complete a new job.
- **AC-015-03:** Start without the decryption key and verify a clear failure that does not erase existing data.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Host OS provisioning, loss of all external backups/keys, a universal cross-platform installer, and production disaster recovery guarantees.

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
