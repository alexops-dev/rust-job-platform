# Feature Specification: Pull-Request Quality Checks

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: make pull requests produce reliable feedback before changes are merged, covering formatting, strict Clippy, tests, isolated database integration, container verification, repeatability, and safe permissions.

**Roadmap ID**: 004 — Pull-request quality checks

**Feature Directory**: `specs/004-ci-quality`

## User Scenarios & Testing *(mandatory)*

These scenarios describe future verification, not executed tests or evidence of implemented CI. During implementation, record commands and observable outcomes, including exact commits and workflow runs where applicable, in managed feature artifacts or a linked evidence note.

### User Story 1 - Identify defects before merging (Priority: P1)

A contributor opens or updates a pull request and sees which quality checks pass or fail, with enough information to correct a defect.

**Why this priority**: Reliable feedback on proposed changes is the feature's primary purpose.

**Independent Test**: In separate controlled changes, introduce formatting, lint, test, database integration, and container failures; inspect each result and then correct the change.

**Acceptance Scenarios**:

1. **AC-004-01 — Given** an otherwise passing change, **When** a formatting defect, failing test, and container-build defect are introduced separately, **Then** each fails its relevant check and prevents an overall passing result; correcting each defect restores a passing run.
2. **Given** a warning from the required Clippy checks, **When** lint validation runs, **Then** the strict lint check fails and identifies the warning; correcting it restores that check's passing result.
3. **Given** a database integration regression, **When** checks run, **Then** the database check fails with diagnostic context rather than silently skipping the affected tests or reporting success.
4. **Given** a successfully built application image that cannot start or serve the documented basic job flow, **When** the smoke check runs, **Then** it fails rather than treating image creation alone as sufficient.
5. **Given** a passing change, **When** it is proposed in a PR or pushed to trusted `main`, **Then** formatting, strict lint, unit/API tests, database integration, and container build/smoke results are available and attributable to the tested revision.

---

### User Story 2 - Verify database behavior independently of a laptop (Priority: P1)

A contributor receives repeatable database integration results without providing a developer database connection or relying on leftover data from another run.

**Why this priority**: Persistence checks must be meaningful and usable by every contributor.

**Independent Test**: Run integration checks with no workstation connection, inspect isolated database initialization, and repeat the same revision using fresh test state.

**Acceptance Scenarios**:

1. **AC-004-02 — Given** a fresh hosted runner without a laptop database connection, **When** database integration checks execute, **Then** they initialize an isolated PostgreSQL test database using the versioned baseline setup and exercise submission and retrieval successfully.
2. **Given** two separate check runs, **When** each initializes and uses its test database, **Then** neither depends on nor changes the other's test records, a workstation database, or a persistent development environment.
3. **Given** failed initialization, unavailable test storage, or a dependency-lock mismatch, **When** checks run, **Then** the affected check fails with an actionable diagnostic instead of silently passing or selecting different dependency versions.
4. **Given** the same revision and declared environment, **When** checks are repeated with fresh database state, **Then** the declared toolchain and committed dependency resolution are used in each run, and the same valid acceptance cases pass.

---

### User Story 3 - Review CI safely and follow the current result (Priority: P2)

An operator reviews CI for untrusted PR changes without exposing publishing credentials or repository write authority, and can distinguish current feedback from superseded work.

**Why this priority**: Checks must remain safe to run on contributions and understandable across repeated updates.

**Independent Test**: Review the permissions and secret exposure for a representative fork PR, compare with trusted main-branch checks, and update a PR while its previous run remains active.

**Acceptance Scenarios**:

1. **AC-004-03 — Given** a PR, including one from a fork, **When** its execution permissions, available credentials, and performed operations are inspected, **Then** no package publishing or repository write token is required or available to the untrusted code, and no image is published.
2. **Given** PR workflow content or scripts modified by a contributor, **When** those changes are checked, **Then** untrusted code is not executed in a privileged context with repository write credentials or publishing secrets.
3. **Given** a newer revision of the same PR while an older check run is active, **When** the newer run begins, **Then** superseded work is cancelled where supported, cancellation is visible, and the newest revision receives its own results. Runs for unrelated PRs are not cancelled.
4. **Given** a failed check, **When** a contributor opens the result, **Then** the failing check and relevant diagnostic output are identifiable without secrets; any retained diagnostic artifacts have an explicit short retention period.
5. **Given** a trusted main-branch push, **When** the quality checks execute, **Then** they use the same read-only quality-check boundary and do not publish or deploy.

### Edge Cases

- A fork PR has no repository secrets: quality checks use disposable test configuration and still run without publishing credentials.
- A PR alters workflow files or scripts: the quality-check path must not execute that code with write credentials or trusted publishing secrets.
- A required check is cancelled, skipped unexpectedly, interrupted, or cannot start: it is not represented as a successful completed check.
- Failed database initialization or a slow database startup: diagnose the cause and finish within the eventual documented bound; do not skip integration assertions or fall back to a workstation database.
- Parallel runs or reruns: isolate database state and do not let an older run replace the newest revision's result.
- A warm dependency cache: it must not override the committed lockfile or conceal a lock mismatch; checks must also work without a populated cache.
- Build succeeds but runtime startup, health, or basic job retrieval fails: the smoke check reports failure.
- CI runner architecture differs from feature 003's local ARM64 target: record the CI build target and distinguish it from local support; no multi-architecture registry delivery is introduced.
- Diagnostic artifact collection fails or retention expires: expose available check output and do not claim missing artifacts are available; never include private credentials.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-004-01**: Run formatting validation, strict Clippy with warnings treated as failures, unit/API tests, PostgreSQL integration tests, and an application container build plus smoke check. A required failure MUST prevent an overall passing result; omitted or unsuccessful required work MUST NOT be reported as passed. The smoke check MUST establish runtime startup, health/readiness with initialized test storage, and a valid job submission/retrieval using the built image. Database tests MUST initialize isolated disposable test state without a developer laptop connection. Acceptance: User Story 1 and User Story 2 scenarios 1–3.
- **FR-004-02**: Declare a repeatable Rust toolchain and dependency resolution. Cargo.lock MUST be committed, and dependency-resolving commands MUST use locked resolution where applicable; a required lockfile change MUST fail validation rather than silently changing the selected dependencies. Document the CI environment and build target; a cache MUST NOT determine dependency correctness. Exact toolchain, runner image, and dependency versions belong in later planning. Acceptance: User Story 2 scenarios 3–4 and the cache/architecture edge cases.
- **FR-004-03**: Use GitHub Actions for checks on pull requests, including updates, and trusted main-branch pushes, using standard hosted Linux runners and minimal repository read permissions. Checks MUST use isolated test configuration rather than private workstation resources. Event/permission review MUST make clear which revision is checked. Acceptance: User Story 1 scenario 5, AC-004-02, and User Story 3 scenarios 1 and 5.
- **FR-004-04**: PR checks MUST NOT publish images, require publishing credentials, or execute untrusted code with repository write credentials. Publishing secrets and repository write authority MUST remain unavailable to the untrusted execution path, including workflow/script changes from fork PRs. Main-branch quality checks in this feature MUST also remain free of publishing and deployment operations. Acceptance: User Story 3 scenarios 1, 2, and 5.
- **FR-004-05**: Provide concise failure diagnostics identifying the check, tested revision, and relevant error output, with secrets excluded. Cancel superseded PR runs where supported without cancelling unrelated PRs; show cancellation separately from success and preserve results for the current revision. Any retained diagnostic artifacts MUST have a documented modest retention period, provisionally seven days. Startup/setup and run bounds MUST be finite and documented; inherited startup/migration choices remain deferred below. Acceptance: User Story 3 scenarios 3–4 and interruption/setup edge cases.

### Key Entities

- **Quality Run**: A check execution associated with an event, PR or branch, and tested revision; has visible completion, failure, or cancellation status.
- **Check Result**: Formatting, lint, unit/API, integration, or container feedback with an outcome and relevant diagnostics.
- **Isolated Test Database**: Disposable PostgreSQL state initialized from the baseline migrations for one execution, independent of workstation and other runs' data.
- **Execution Permissions**: The repository access and secret availability of a quality-check path, constrained to minimal read access without publishing or write authority for untrusted code.
- **Diagnostic Artifact**: Optional retained check output with explicit expiration and sanitized contents.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable targets, not claims that workflows exist or pass. No invented speed, concurrency, or availability target is added.

- **SC-004-01**: Every controlled formatting, strict-lint, test, database, build, and smoke defect fails its relevant check; correcting each restores a passing result, with zero false overall passes.
- **SC-004-02**: Every qualifying PR revision and trusted main-branch push receives attributable results for all five required check categories; cancelled or unexecuted required work is never counted as a pass.
- **SC-004-03**: Repeated integration runs start from independently initialized test state and complete the valid job checks with zero laptop database connections, zero cross-run data dependencies, and zero silent lockfile changes.
- **SC-004-04**: Review of all PR execution paths finds zero image publications, zero required publishing credentials, and zero untrusted-code executions with repository write authority. Main-branch quality runs likewise perform zero publishing or deployment operations.
- **SC-004-05**: In a two-revision supersession check, the older active PR run is cancelled where supported, the new revision receives current results, and unrelated PR runs remain unaffected. Every deliberately failing case identifies the failing check and relevant diagnostic without secret exposure.
- **SC-004-06**: Every retained diagnostic artifact has the declared short expiration period, provisionally seven days. Setup and runtime failure checks finish within their eventual documented finite bounds; the numeric-bound portion remains incomplete pending DC-004-02.

## Assumptions

- Provisional: all PR changes receive the full required quality checks; no path-based exclusions or privileged approval-dependent execution is assumed.
- Provisional: the smoke check covers startup, storage-aware readiness, and one valid submit/retrieve flow, complementing the fuller unit/API and database suites rather than adding deployment or worker behavior.
- Provisional: diagnostic artifacts are optional and retained for seven days when created. This is a draft retention default, not a speed or availability target; artifact types and implementation details belong in planning.
- Provisional: supersession cancellation applies to older runs of the same PR; unrelated PRs and distinct trusted main-branch revisions remain independent.
- Test database credentials are disposable test values and confer no access to private development or operational resources; logs and retained output remain sanitized.
- The hosted Linux check target need not match the developer's ARM64 workstation. Local architecture support remains owned by feature 003; CI architecture and versions are planning choices, not a registry-delivery promise.
- The constitution is an unfilled template; placeholders and example comments are not ratified rules and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependency: 003**, [Container packaging and local development](../003-docker-workflow/spec.md), for the application package, configuration, local workflow, and non-root runtime/build constraints. Its startup and migration choices remain open; drafting CI does not implement that dependency.
- [Feature 002](../002-postgres-persistence/spec.md) supplies durable storage, baseline migrations, commitment before acknowledgement, storage-aware readiness, and bounded storage failures. Integration setup must follow its eventual accepted migration contract.
- [Feature 001](../001-job-api-health/spec.md) supplies the public API, validation, consistent errors, health, concurrency, and graceful shutdown. Feature 002 alone supersedes its temporary-storage/restart-loss behavior; feature 004 changes none of these public contracts.
- Preserve HTTP 202 plus UUID for accepted text_report jobs, HTTP 200 retrieval with unchanged public fields, documented malformed-input 4xx responses, and unknown valid UUID 404 after a successful lookup. Jobs remain queued, with UTC timestamps and unchanged text. Preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value limit, and 64 KiB request-body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) supply roadmap and project context. Prior specifications remain unchanged, and implemented dependency code is not required for this drafting phase.

## Out of Scope

- Registry publishing and release delivery (feature 006), remote cluster credentials, deployment, GitOps, and infrastructure provisioning.
- Paid or self-hosted runners and multi-architecture registry delivery.
- Worker execution, processing results, and job status transitions beyond queued.
- Repository branch-protection administration or a guarantee that hosting settings prevent merge; this feature provides check outcomes for review.
- Clarification sessions, plans, tasks, workflow files, application code, executed tests, builds, deployments, and modifications to prior specifications or the constitution.

## Deferred Clarifications

- **DC-004-01 — Integration initialization responsibility**: [NEEDS CLARIFICATION: Which migration/startup responsibility will be accepted in features 002 and 003, and how should isolated integration and smoke checks invoke that same baseline initialization contract?] Affects FR-004-01, AC-004-02, and the setup scenarios. Do not select a conflicting CI-only migration contract.
- **DC-004-02 — Failure and startup bounds**: [NEEDS CLARIFICATION: What finite database setup/startup and check-run bounds should CI document, consistent with the unresolved storage-operation, startup-recovery, and graceful-shutdown boundaries in features 002 and 003?] Affects FR-004-05, slow/unavailable database scenarios, and SC-004-06. No numeric runtime target is invented.

These questions are recorded for later clarification, not being asked now. The specification remains draft and is not ready for planning or implementation.
