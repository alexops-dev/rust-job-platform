# Feature Specification: Container Packaging and Local Development

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: create roadmap feature 003 so a developer can run the API and database from a clean checkout with a repeatable container workflow, rebuild the API without losing data, and keep local access and credentials private.

**Roadmap ID**: 003 — Container packaging and local development

**Feature Directory**: `specs/003-docker-workflow`

## User Scenarios & Testing *(mandatory)*

All checks below describe later verification, not executed tests or implemented capabilities. During implementation, record commands and observable outcomes in managed feature artifacts or a linked evidence note.

### User Story 1 - Start the local stack from a clean checkout (Priority: P1)

A developer follows the documented container workflow to build and start the API and PostgreSQL without installing a database server directly on the workstation.

**Why this priority**: A repeatable starting point is the primary value of local packaging.

**Independent Test**: Using a clean checkout and documented prerequisites, supply local configuration, build and start the stack, initialize storage through the documented migration procedure, and submit and retrieve a job.

**Acceptance Scenarios**:

1. **AC-003-01 — Given** a clean checkout on the documented supported architecture, the required container tools, and local configuration, **When** the developer follows the build, migration, and start instructions, submits a job, restarts the stack normally, and retrieves it, **Then** the same job remains available without a host-installed database server.
2. **Given** a working stack, **When** the developer follows the documented log operation, **Then** application and database diagnostics are accessible without exposing credentials.
3. **Given** the documented local access configuration, **When** published host listeners are inspected, **Then** all published API and database listeners are bound only to loopback; a database with no published host port also satisfies this requirement.
4. **Given** missing or invalid required configuration, **When** startup is attempted, **Then** it fails with an actionable sanitized explanation, does not claim readiness, and does not erase existing data.

---

### User Story 2 - Rebuild without losing accepted jobs (Priority: P1)

A developer rebuilds or replaces the API container while retaining database state and distinguishes routine stopping from deliberate data removal.

**Why this priority**: Iteration must not silently destroy the durable jobs introduced by feature 002.

**Independent Test**: Accept a job, rebuild and replace the API, perform normal stop/start, and compare the retrieved record after each operation.

**Acceptance Scenarios**:

1. **Given** an acknowledged job, **When** the API is rebuilt and replaced using the documented workflow, **Then** the same UUID retrieves the unchanged type, text, UTC creation timestamp, and `queued` state.
2. **Given** stored jobs, **When** the normal stop and start operations are used, **Then** the database volume is retained and all accepted records remain retrievable.
3. **Given** existing local resources and stored jobs, **When** the developer reads and uses documented cleanup operations, **Then** the instructions distinguish resource cleanup that retains data from a separately named deliberate volume-removal operation and explain the latter's data-loss consequences before use.
4. **Given** a restarted or rebuilt stack, **When** baseline migration setup is repeated as documented, **Then** applied changes are not duplicated and accepted jobs remain unchanged.

---

### User Story 3 - Run a suitable image and diagnose startup delays (Priority: P2)

A contributor verifies that the application runs without root privileges or build tooling, and understands how to recover when database startup is delayed.

**Why this priority**: The local workflow should exercise the required packaging constraints and make dependency failures understandable.

**Independent Test**: Inspect the built image and running application identity, start it with documented configuration, delay database availability, and follow the documented recovery path.

**Acceptance Scenarios**:

1. **AC-003-02 — Given** a built application image for the supported architecture, **When** its packaging and effective runtime identity are inspected and it is started with documented configuration, **Then** build and runtime stages are separate, the application runs with a nonzero user ID, build tooling is absent from the runtime image, and submission/retrieval work after storage initialization.
2. **AC-003-03 — Given** delayed database availability, **When** the stack starts, **Then** it either becomes usable through bounded retries after storage becomes ready, or ends the startup attempt within a documented finite bound with an actionable recoverable failure. Following the documented recovery path restores service; ordinary stop/start preserves records.
3. **Given** local credentials and source-control metadata in the checkout, **When** the application build inputs and resulting image are inspected, **Then** neither secrets nor source-control metadata are included, and irrelevant local artifacts are excluded.
4. **Given** a live API process with unavailable storage, **When** health and job behavior are checked, **Then** liveness remains independent of storage, readiness does not claim success, and job operations follow feature 002's bounded sanitized-failure contract.

### Edge Cases

- Database startup is slower than API startup or never succeeds: no unbounded wait, false readiness, or temporary-storage fallback; startup/recovery policy remains deferred below.
- Missing baseline schema: use the eventual feature 002 migration responsibility decision; do not silently select a conflicting startup design.
- Existing volume on subsequent starts: reuse accepted records rather than reinitializing or deleting them.
- Invalid credentials, occupied host ports, unavailable container tooling, or an unsupported architecture: provide an actionable explanation without exposing secrets or destroying data.
- Repeated stop/start and API rebuild: preserve durable job fields and queued-only behavior, including distinct IDs for identical submissions.
- Local secret input and build context overlap: an untracked file is still excluded from build inputs and image contents; untracked status alone is insufficient protection.
- Loopback access must remain private for every published address family; internal container communication must still allow API-to-database access.
- Runtime startup or rebuild fails: diagnostics and recovery remain available without requiring destructive volume cleanup.
- Normal stop retains feature 001's bounded graceful-shutdown behavior; committed accepted jobs remain durable under feature 002.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-003-01**: Provide documented build, start, stop, log, rebuild, and cleanup operations for the local API/database stack. Normal stop, API replacement, and rebuild MUST preserve the database volume and accepted jobs. Documentation MUST clearly distinguish data-preserving cleanup from deliberately destructive volume removal and state the data implications. Acceptance: User Story 1 scenarios 1–2 and User Story 2 scenarios 1–3.
- **FR-003-02**: Package the application using a build stage and a separate runtime stage. The application MUST run as non-root with an effective nonzero user ID, and the runtime image MUST exclude build tooling. It MUST start using documented configuration and preserve the existing public contract. Acceptance: AC-003-02 and the compatibility boundaries below.
- **FR-003-03**: Startup MUST handle delayed database readiness through bounded retries or an actionable recoverable failure, never an indefinite startup attempt. Invalid configuration MUST fail clearly without leaking credentials. Document prerequisites, startup/recovery behavior, the finite startup bound, and how baseline migrations are invoked and repeated without data loss. Readiness MUST remain unsuccessful until required initialized storage is usable. Startup policy and migration ownership remain deferred in DC-003-01 and DC-003-02. Acceptance: AC-003-03, User Story 1 scenario 4, User Story 2 scenario 4, and User Story 3 scenario 4.
- **FR-003-04**: Published local-development access MUST bind only to workstation loopback. Database host publication is optional; if published, it MUST also use loopback. Database credentials MUST come from untracked local input, with a tracked placeholder-only example and setup instructions. Credentials MUST be excluded from source, build inputs, image contents, logs, and public errors. Acceptance: User Story 1 scenarios 2–4, User Story 3 scenario 3, and later inspection of tracking status and the example configuration.
- **FR-003-05**: Application build inputs MUST exclude source-control metadata, secrets, and unnecessary local artifacts. The workflow MUST support and document the developer machine architecture, provisionally ARM64 as observed during drafting, and document required container tools and host prerequisites. The clean-checkout workflow MUST NOT require installing a host database server. Versions and exact packaging choices belong in later planning. Acceptance: AC-003-01, AC-003-02, User Story 3 scenario 3, and documented prerequisite/context inspection.

### Key Entities

- **Local Stack**: The API and database operated together for workstation development.
- **Application Image**: The runnable application package, with supported architecture, separate build/runtime stages, and a non-root runtime identity.
- **Database Volume**: Persistent local state retained across normal stop/start and API rebuild/replacement; intentionally removable only through an explicitly destructive operation.
- **Local Configuration**: Environment-provided application/database inputs, including untracked credentials and a tracked placeholder-only example.
- **Durable Job**: The unchanged feature 002 record; UUID, type, text, creation timestamp, and queued state survive normal local workflow operations.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are later acceptance targets, not claims of successful execution. No new speed, concurrency, or availability target is invented.

- **SC-003-01**: A developer completes build, initialization, startup, submission, restart, and retrieval from a clean checkout using only documented prerequisites and instructions, with zero host database-server installation steps.
- **SC-003-02**: In all rebuild, API-replacement, and normal stop/start acceptance cases, 100% of acknowledged jobs remain retrievable with identical public fields and queued state; zero records are lost or processed.
- **SC-003-03**: Every delayed-storage startup case either reaches usable service or produces an actionable recoverable failure within the documented finite bound; the documented recovery path then permits submission/retrieval. The exact bound and expected branch remain deferred in DC-003-01.
- **SC-003-04**: Every inspected application runtime uses a non-root identity, and every inspected runtime package contains zero build tools from its build stage.
- **SC-003-05**: Inspection finds zero non-loopback published service listeners and zero real credentials in tracked configuration, application build inputs, image contents, logs, or public responses; source-control metadata and documented irrelevant local artifacts are absent from build inputs.
- **SC-003-06**: Following only the eventual instructions, a contributor can access diagnostics, distinguish normal stop from destructive cleanup, and repeat baseline setup without duplicate schema changes or data loss. Evidence covers each documented operation and the supported local architecture.

## Assumptions

- Provisional: Docker and Docker Compose provide the local container workflow; exact files, commands, versions, image choices, and orchestration details are deferred to planning.
- Provisional architecture target: the current machine reports `arm64`. Local ARM64 support is required for this draft; support for additional architectures and multi-architecture registry delivery is not assumed.
- Provisional: the contributor installs the documented container prerequisites and supplies private local credentials; obtaining prerequisite software/images may require network access during later setup.
- Provisional: normal restart reuses the same intact local database volume. Deliberate volume deletion, host failure, corruption, and backup restoration are separate concerns.
- Provisional: only API access needs a host-published port; database access may remain internal to the local stack. Every published port must stay on loopback.
- Credentials remain environment-provided per feature 002, with their local source untracked. No exact secret file path or delivery mechanism is chosen here.
- The constitution remains an unfilled template; its placeholders and commented examples are not ratified rules and it is not modified.

## Dependencies and Compatibility Boundaries

- **Roadmap dependency: 002**, [Durable job storage](../002-postgres-persistence/spec.md), for commitment-before-acceptance, persistent records, migrations, storage-aware readiness, and bounded connection/job operations. Its deferred timeout and migration choices remain open; this draft does not resolve them.
- [Feature 001](../001-job-api-health/spec.md) supplies the public API, validation, error conventions, liveness, concurrency, and graceful shutdown. Feature 002 alone supersedes its temporary-storage/restart-loss behavior; feature 003 does not otherwise alter either contract.
- Preserve `POST /jobs` acceptance with HTTP 202 and UUID, `GET /jobs/{id}` retrieval with HTTP 200, unknown valid UUID 404 after a successful lookup, documented malformed-input 4xx responses, UTC timestamps, unmodified text, and queued-only jobs. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value text limit, and 64 KiB request-body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) provide roadmap and project context. Dependency implementation need not exist to draft this feature.
- Feature 002's external-database prerequisite remains applicable to its standalone workflow. Feature 003 supplies a containerized local alternative; it does not rewrite feature 002.

## Out of Scope

- Kubernetes, GitOps, release publishing, registries, and multi-architecture registry delivery.
- Worker execution, job status transitions beyond `queued`, and reports.
- Production database operations, distributed availability, backups/restores, and rollout-compatible schema evolution beyond the baseline.
- Authentication, public network exposure, a frontend, additional public operations, and new job types.
- Clarification sessions, plans, tasks, code, manifests, application tests, deployments, provisioning, and changes to prior specifications or the constitution.

## Deferred Clarifications

- **DC-003-01 — Startup policy and bound**: [NEEDS CLARIFICATION: Should delayed database availability use bounded automatic retries or an actionable failure requiring documented recovery, and what finite startup bound applies?] Affects FR-003-03, AC-003-03, and SC-003-03. Reconcile this with feature 002 DC-002-01's unresolved connection/operation bounds and existing graceful shutdown; do not invent a numeric target now.
- **DC-003-02 — Migration responsibility**: [NEEDS CLARIFICATION: Which migration responsibility will be accepted for feature 002, and how must the container workflow expose that procedure before the API can become ready?] Affects FR-003-03, initial setup, and repeat migration acceptance. This carries forward feature 002 DC-002-02 rather than independently choosing operator-run or startup-run migrations.

No questions are being asked in this phase. This specification remains draft and is not ready for planning or implementation.
