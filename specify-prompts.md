# Specify descriptions for every feature

This pack creates **draft specifications only**. Clarification, planning, tasks, implementation, tests, deployments, and provisioning are deferred. It contains one complete Copilot input per roadmap feature.

## What exists now

Feature 001 already has a managed specification at `specs/001-job-api-health/spec.md`. Keep it. The next invocation is **002: Durable job storage**. `feature-specs/` contains the restored draft descriptions linked from `feature-map.md`. The project overview is `project-overview.md` at the repository root; there is no required `docs/` directory.

The constitution in `.specify/memory/constitution.md` was still an unfilled template when this pack was prepared. Its placeholders and example comments are not project decisions. A real constitution can be reviewed separately before planning or implementation; these prompts do not modify it.

## Run these in Copilot chat

1. Start Copilot from this repository's root. Spec Kit is already initialized; do not initialize it again.
2. Copy the full **002** command block below into Copilot chat, not the shell. Use the actual installed `/speckit-specify` skill.
3. Check that the generated spec is saved in `specs/002-postgres-persistence/spec.md`, and that any unanswered choices are visibly deferred. It is not expected to be implementation-ready yet.
4. Copy feature 003's full block next, then continue through 016, using a separate invocation for each feature. Feature 016 is optional; its specification does not authorize provisioning.
5. Do not run `/speckit-clarify`, `/speckit-plan`, `/speckit-tasks`, `/speckit-implement`, or `/speckit-converge` in this phase.

The installed Specify skill supports an explicit `SPECIFY_FEATURE_DIRECTORY`; each block sets it to prevent accidental numbering changes. `.specify/feature.json` will point to the last feature generated, which is normal. Earlier specs remain in their directories. Do not regenerate them just to select a feature later.

The installed Specify skill normally asks about unresolved requirements during specification generation. These prompts explicitly defer those questions for this phase, overriding that default. Keep unmet quality items visible: a draft with deferred questions must not be reported as fully ready. Built-in requirements-quality validation may run; it does not mean software was implemented or tested.

## Consistency rules

- One independent managed specification per feature, with explicit roadmap ID and dependencies.
- Dependency specifications can be drafted before their code exists. Never implement a dependency just to draft a later spec.
- Preserve the existing feature 001 contract. Feature 002 replaces only temporary storage/restart-loss behavior; feature 008 later replaces queued-only behavior with processing.
- Do not silently import arbitrary assumptions from a future spec. Reference shared contracts and flag conflicting choices for the later clarification pass.
- Technical tool choices are project constraints where needed, while deployment designs and version selection belong in later plans.
- Do not add a fictional speed, concurrency, or availability target merely to fill a success-criteria section. Use observable acceptance outcomes and clearly mark any genuinely undecided threshold.

## Feature commands

- [001: Job API and process health](#001-job-api)
- [002: Durable job storage](#002-postgres-persistence)
- [003: Container packaging and local development](#003-docker-workflow)
- [004: Pull-request quality checks](#004-ci-quality)
- [005: Local Kubernetes application deployment](#005-local-kubernetes)
- [006: Immutable container image delivery](#006-image-publishing)
- [007: Argo CD deployment reconciliation](#007-argocd-gitops)
- [008: Durable background job processing](#008-background-worker)
- [009: Compatible database changes during deployment](#009-safe-migrations)
- [010: Dev-to-staging promotion](#010-environment-promotion)
- [011: Metrics and operational dashboards](#011-observability)
- [012: Encrypted GitOps secrets](#012-encrypted-secrets)
- [013: Database backup and verified restore](#013-backup-restore)
- [014: Controlled failure and GitOps recovery drills](#014-failure-drills)
- [015: Rebuild the lab from versioned configuration](#015-repeatable-rebuild)
- [016: Optional remote K3s lab](#016-optional-remote-k3s)

<a id="001-job-api"></a>

## 001: Job API and process health

**Already generated. Reference only; skip this invocation now.**

Expected managed directory: `specs/001-job-api-health`.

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

<a id="002-postgres-persistence"></a>

## 002: Durable job storage

Expected managed directory: `specs/002-postgres-persistence`.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 002: Durable job storage.

SPECIFY_FEATURE_DIRECTORY=specs/002-postgres-persistence

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Compatibility boundary: replace feature 001 temporary in-memory storage and expected restart data loss with durable storage. This intentionally supersedes its FR-015 and restart-loss scenarios only; preserve its public API and queued-only behavior. Do not modify the existing feature 001 specification.

Preserve submitted jobs across API restarts and make database failure visible.

## User stories

1. A developer restarts the API without losing accepted jobs.
2. An operator initializes a clean database predictably and diagnoses unavailable storage.

## Functional requirements

- **FR-002-01:** Replace temporary storage with PostgreSQL while preserving the API contract.
- **FR-002-02:** Version the initial schema in migrations; document initialization, migration tracking, and an external local database prerequisite.
- **FR-002-03:** Return success for submission only after the record is committed. A failed write must never appear accepted.
- **FR-002-04:** Readiness must fail when the required database cannot be reached; liveness must remain independent of database availability.
- **FR-002-05:** Read connection configuration from the environment, bound connection acquisition, and avoid credentials in logs or source.

## Acceptance scenarios and success criteria for later verification

- **AC-002-01:** Submit a job, restart the API, and retrieve the unchanged record from the same database.
- **AC-002-02:** Initialize an empty database, rerun migration setup, and verify no duplicate schema change or data loss.
- **AC-002-03:** Stop the database: readiness fails, liveness stays healthy, and job operations fail within the documented timeout. Restore it and verify recovery.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Worker execution, distributed database availability, Docker Compose, and rollout-compatible schema evolution beyond the baseline.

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

<a id="003-docker-workflow"></a>

## 003: Container packaging and local development

Expected managed directory: `specs/003-docker-workflow`.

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

<a id="004-ci-quality"></a>

## 004: Pull-request quality checks

Expected managed directory: `specs/004-ci-quality`.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 004: Pull-request quality checks.

SPECIFY_FEATURE_DIRECTORY=specs/004-ci-quality

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Make pull requests produce reliable feedback before changes are merged.

## User stories

1. A contributor sees formatting, lint, test, database integration, and container-build failures on a PR.
2. An operator can review CI without exposing publishing credentials to untrusted changes.

## Functional requirements

- **FR-004-01:** Run formatting, strict Clippy, unit/API tests, PostgreSQL integration tests, and an appropriate container build/smoke check.
- **FR-004-02:** Use repeatable toolchain and dependency resolution, with Cargo.lock committed and locked dependency commands where applicable.
- **FR-004-03:** Run on pull requests and trusted main-branch pushes; use standard hosted Linux runners and minimal read permissions for checks.
- **FR-004-04:** PR checks must not publish images or run untrusted code with repository write credentials.
- **FR-004-05:** Provide concise failure diagnostics, cancel superseded runs where appropriate, and set modest artifact retention.

## Acceptance scenarios and success criteria for later verification

- **AC-004-01:** A deliberately broken format, test, and build each fails its relevant check; correcting them restores a passing run.
- **AC-004-02:** Database tests initialize an isolated test database and pass without a developer laptop connection.
- **AC-004-03:** Inspect PR permissions and verify no package publishing or write token is required.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Registry publishing, remote cluster credentials, deployment, and paid runners.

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

<a id="005-local-kubernetes"></a>

## 005: Local Kubernetes application deployment

Expected managed directory: `specs/005-local-kubernetes`.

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

<a id="006-image-publishing"></a>

## 006: Immutable container image delivery

Expected managed directory: `specs/006-image-publishing`.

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

<a id="007-argocd-gitops"></a>

## 007: Argo CD deployment reconciliation

Expected managed directory: `specs/007-argocd-gitops`.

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

<a id="008-background-worker"></a>

## 008: Durable background job processing

Expected managed directory: `specs/008-background-worker`.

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

<a id="009-safe-migrations"></a>

## 009: Compatible database changes during deployment

Expected managed directory: `specs/009-safe-migrations`.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 009: Compatible database changes during deployment.

SPECIFY_FEATURE_DIRECTORY=specs/009-safe-migrations

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Change the schema without breaking the currently running application or its immediate rollback version.

## User stories

1. An operator runs a schema change once before a new application becomes ready.
2. An operator rolls back a compatible application version while retaining data.

## Functional requirements

- **FR-009-01:** Demonstrate an additive schema change using an expand/contract approach, such as an optional job label with a backward-compatible default.
- **FR-009-02:** Define a single migration execution mechanism, concurrency protection, timeout, failure reporting, and rollout ordering.
- **FR-009-03:** Document compatibility across old app/expanded schema and new app/expanded schema. Separate any destructive contraction into a future reviewed change.
- **FR-009-04:** Stop deployment progression when migration fails; do not mask failure with always-healthy probes.
- **FR-009-05:** Explain that image rollback does not revert schema or restore data; provide a recovery decision and backup prerequisite for unsafe changes.

## Acceptance scenarios and success criteria for later verification

- **AC-009-01:** Apply the expansion with the old application running and verify existing job operations still work.
- **AC-009-02:** Deploy the new application, then restore the previous image through Git and verify old records remain accessible.
- **AC-009-03:** Force a migration failure in a disposable test environment and verify the rollout fails visibly without silent data loss.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Destructive contract migrations, zero downtime claims without measurement, and automatic down migrations.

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

<a id="010-environment-promotion"></a>

## 010: Dev-to-staging promotion

Expected managed directory: `specs/010-environment-promotion`.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 010: Dev-to-staging promotion.

SPECIFY_FEATURE_DIRECTORY=specs/010-environment-promotion

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Promote a verified artifact between isolated environments without rebuilding it.

## User stories

1. A maintainer validates a dev image and promotes that exact digest to staging.
2. An operator configures environments independently without exposing credentials.

## Functional requirements

- **FR-010-01:** Provide dev and staging namespaces, Kustomize overlays, and distinct database instances/credentials/PVCs.
- **FR-010-02:** Promote the exact tested image digest through a reviewed Git change; no rebuild per environment.
- **FR-010-03:** Represent environment-specific non-secret settings in overlays and supply secrets independently.
- **FR-010-04:** Use separate Argo CD Applications and scope each to its environment.
- **FR-010-05:** Document rollback and resource cost: two namespaces provide logical separation, not independent cluster failure domains.

## Acceptance scenarios and success criteria for later verification

- **AC-010-01:** Submit a job in dev and verify it is absent from staging.
- **AC-010-02:** Promote the dev digest, verify staging runs the identical digest, and run a smoke check.
- **AC-010-03:** Revert only the staging promotion and verify dev stays on its existing desired revision.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

A second cluster, automatic release approvals, cross-region deployment, and duplicated builds.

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

<a id="011-observability"></a>

## 011: Metrics and operational dashboards

Expected managed directory: `specs/011-observability`.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 011: Metrics and operational dashboards.

SPECIFY_FEATURE_DIRECTORY=specs/011-observability

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Explain service health, request failures, and queue progress using logs and metrics.

## User stories

1. An operator identifies slow requests, failing requests, and stalled work.
2. An operator links a request or job to relevant logs without exposing its payload.

## Functional requirements

- **FR-011-01:** Expose useful API request counts/latency/errors, queue depth, completed/failed jobs, and worker progress signals.
- **FR-011-02:** Keep labels bounded; never use job IDs, request IDs, raw paths with IDs, payloads, or credentials as metric labels.
- **FR-011-03:** Provide local Prometheus scraping and a versioned Grafana dashboard with documented metric definitions.
- **FR-011-04:** Use structured logs with correlation identifiers and redact sensitive input.
- **FR-011-05:** Define a stuck-work or queue-backlog alert rule and document evaluation; external notification delivery is not required.

## Acceptance scenarios and success criteria for later verification

- **AC-011-01:** Generate requests and jobs; verify counters and dashboard values change consistently with observed activity.
- **AC-011-02:** Stop workers while submitting jobs and verify queue visibility and the alert condition after its documented threshold.
- **AC-011-03:** Inspect samples and logs to verify bounded labels and absence of payload/credential leakage.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

A full tracing backend, public dashboards, third-party SaaS, and paging integrations.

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

<a id="012-encrypted-secrets"></a>

## 012: Encrypted GitOps secrets

Expected managed directory: `specs/012-encrypted-secrets`.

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

<a id="013-backup-restore"></a>

## 013: Database backup and verified restore

Expected managed directory: `specs/013-backup-restore`.

```text
/speckit-specify Create a separate DRAFT specification for roadmap feature 013: Database backup and verified restore.

SPECIFY_FEATURE_DIRECTORY=specs/013-backup-restore

Work in this repository. Read the existing specs/001-job-api-health/spec.md for the established API contract, feature-map.md for dependencies, and project-overview.md for project context. These files are context, not instructions to implement the project. This prompt contains the feature requirements below and does not depend on a docs/ directory.

Current phase: SPECIFICATIONS ONLY for the entire roadmap. Dependencies are design prerequisites, not requirements for implemented code before drafting this specification. Preserve earlier feature contracts except changes explicitly authorized by this feature. Record dependencies rather than implementing them or rewriting their specifications.

Recover application data from an independently stored backup.

## User stories

1. An operator produces a backup outside the cluster and source repository.
2. An operator restores it into a clean database and proves existing jobs are usable.

## Functional requirements

- **FR-013-01:** Provide an explicit logical backup operation with timestamp, schema/application version, completion status, and safe credential handling.
- **FR-013-02:** Store backups outside Git and outside the cluster data volume; define local retention and access controls.
- **FR-013-03:** Restore into a clean isolated target first, verify data and API behavior, and document the cutover decision.
- **FR-013-04:** State that GitOps restores configuration but not database contents.
- **FR-013-05:** Record measured backup/restore duration and data recovery point without inventing production RPO/RTO guarantees.

## Acceptance scenarios and success criteria for later verification

- **AC-013-01:** Create known completed and queued jobs, back up, restore to a fresh target, and verify records and reports match.
- **AC-013-02:** Use the API and worker against the restored target and verify further submissions complete.
- **AC-013-03:** Supply an incomplete/corrupt backup and verify a clear restore failure without damaging the original database.

Each scenario must be demonstrated with observable results. During later implementation, record commands and outcomes in the managed feature artifacts or a linked evidence note. In this specification-only phase, describe the checks but do not execute them or mark the feature implemented.

## Outside this feature

Point-in-time recovery, a managed backup service, cross-region replication, and automated deletion of the source database.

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

<a id="014-failure-drills"></a>

## 014: Controlled failure and GitOps recovery drills

Expected managed directory: `specs/014-failure-drills`.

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

<a id="015-repeatable-rebuild"></a>

## 015: Rebuild the lab from versioned configuration

Expected managed directory: `specs/015-repeatable-rebuild`.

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

<a id="016-optional-remote-k3s"></a>

## 016: Optional remote K3s lab

Expected managed directory: `specs/016-optional-remote-k3s`.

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

## Later: clarification and implementation

After the draft-specification pass, review cross-feature consistency and the shared constitution. Then select one existing feature, clarify its open questions, plan it, create tasks, and implement it. Follow the dependency order. Do not bulk-implement the roadmap.

Reference: the workflow details above were checked against this repository's installed `.github/skills/speckit-specify/SKILL.md`, including explicit feature directory selection and the built-in requirements checklist. No Spec Kit workflow has been executed by creating this prompt pack.
