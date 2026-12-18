# Feature Specification: Immutable Container Image Delivery

**Feature Branch**: `main` (existing branch; no feature branch created)

**Created**: 2026-12-18

**Status**: Draft — clarification, planning, and implementation deferred

**Input**: User description: publish traceable images to GHCR from trusted passing code so the local cluster can deploy by immutable reference, supporting linux/amd64 and linux/arm64 without exposing publishing permissions to untrusted PRs.

**Roadmap ID**: 006 — Immutable container image delivery

**Feature Directory**: `specs/006-image-publishing`

## User Scenarios & Testing *(mandatory)*

These checks are for later verification, not executed tests or evidence of published images. Later implementation must record commands, observable outcomes, source revisions, required-check results, published digests, platform inspection, and runtime results in managed feature artifacts or a linked evidence note. Credentials must be redacted.

### User Story 1 - Obtain a traceable image from passing code (Priority: P1)

A maintainer merges passing code and obtains a published image with a durable identity and a verifiable connection to the exact source commit.

**Why this priority**: Delivery is useful only when the operator can identify exactly what passed checks and what was published.

**Independent Test**: Observe a trusted main-branch push, inspect checks for that exact revision, and compare the published image metadata, platform coverage, and recorded immutable reference.

**Acceptance Scenarios**:

1. **AC-006-01 — Given** a trusted main-branch push whose required checks pass, **When** publication completes, **Then** the GHCR image has source/revision metadata identifying that exact commit, a recorded immutable digest, and a published manifest containing both linux/amd64 and linux/arm64; successful build verification for both platforms is recorded.
2. **Given** a release candidate built for both required platforms, **When** its local-architecture runtime smoke check is performed with initialized test storage, **Then** it starts, reports the established health behavior, and accepts and retrieves a queued job before the candidate is considered successfully released.
3. **Given** a published reference, **When** an operator follows its delivery record, **Then** the source repository, full commit revision, required-check outcomes, publishing run, platform coverage, and immutable digest are identifiable without relying on a mutable tag.
4. **Given** an optional commit tag already associated with a published digest, **When** another attempt would point that same tag at a different digest, **Then** the existing association is not silently replaced; the conflict is reported and the earlier immutable reference remains distinguishable.

---

### User Story 2 - Run the public image by digest (Priority: P1)

An operator uses the recorded published digest to run the application on the local lab architecture without registry credentials or a previously loaded local image.

**Why this priority**: Publication must produce an artifact the lab can actually retrieve and run.

**Independent Test**: Use a clean local cluster with no cached application image or registry login, select the recorded digest manually, and verify private workstation access and the basic job flow.

**Acceptance Scenarios**:

1. **AC-006-02 — Given** a clean local cluster on the documented local architecture and a public published image, **When** the operator manually deploys its recorded digest using feature 005's configuration and migration prerequisites, **Then** the cluster pulls it anonymously and the API starts and accepts and retrieves a queued job through the existing private access path.
2. **Given** a published multi-platform reference, **When** platform coverage and the running image identity are inspected, **Then** the selected platform matches the lab node architecture and corresponds to the recorded immutable release reference.
3. **Given** a missing, private, or inaccessible package, **When** anonymous pull verification is attempted without cached credentials, **Then** delivery verification fails with actionable diagnostics rather than reporting the public-pull acceptance criterion as passed.
4. **Given** an earlier published digest, **When** a later image is published or an optional mutable convenience tag changes, **Then** the earlier digest still identifies its original content while that package content is retained; no retention or permanent registry-availability guarantee is introduced.

---

### User Story 3 - Keep untrusted changes outside publication (Priority: P2)

An operator can review why an image was eligible for publication and confirm that PR code cannot obtain publishing authority.

**Why this priority**: Publishing a trusted image requires a clear boundary between contributor checks and privileged delivery.

**Independent Test**: Review representative passing-main, failed-main, and untrusted-PR cases, including workflow/script changes, and inspect publishing permissions and resulting registry activity.

**Acceptance Scenarios**:

1. **AC-006-03 — Given** an untrusted PR or a trusted commit with a failed required check, **When** its automation completes, **Then** no release image is published for that attempt.
2. **Given** a required check is cancelled, skipped unexpectedly, pending, or associated with a different revision, **When** release eligibility is evaluated, **Then** it does not count as a successful prerequisite and the attempt does not publish a release image.
3. **Given** PR changes to workflow definitions, scripts, or application code, **When** checks execute, **Then** untrusted code receives no package-write permission or publishing credentials and cannot enter a trusted publishing path merely by using a release-like name or tag.
4. **Given** a trusted publishing run, **When** permissions are inspected, **Then** package-write authority is confined to the publishing job and quality-check jobs retain feature 004's read-only boundary.

### Edge Cases

- One platform builds and the other fails: incomplete platform coverage is not reported as a successful release.
- Build succeeds but local-architecture runtime smoke fails: report delivery failure rather than claiming successful release verification.
- A prior successful check refers to another commit, including a PR revision different from the merged main revision: it cannot authorize publication of unchecked code.
- Parallel runs or reruns for the same commit: report the actual digest of each attempt, preserve existing commit-tag associations, and avoid silently changing the meaning of a previously recorded release reference. Identical source does not imply identical rebuilt bytes.
- Publication is interrupted after some uploads: do not report a complete release or provide a partial platform result as satisfying the release contract; expose the failed attempt and its diagnostics.
- Package publication succeeds but public visibility or anonymous pulls do not: do not claim clean-cluster delivery is verified.
- Index digest and platform-specific image digest differ: distinguish the multi-platform release reference from the matching platform content and record their relationship; do not compare unlike identifiers as if they were identical.
- The local image cache or saved registry credentials could conceal a pull problem: anonymous verification requires a clean pull context.
- Registry access, quota, or permissions fail: report the failure without a paid-registry fallback or credentials in logs.
- Locally ignored workflow files cannot provide shared repository automation by themselves; the existing ignore preference remains unchanged pending clarification.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-006-01**: Publish application images to GHCR only from trusted main-branch pushes, or a separately and explicitly designed trusted release path, after all required checks pass for the exact published revision. Missing, cancelled, unexpectedly skipped, pending, or failed required checks MUST NOT authorize publication. The provisional scope is main-branch pushes only; additional release events are not implicitly trusted. Resolve the workflow versioning prerequisite in DC-006-01 before implementation. Acceptance: User Story 1 scenario 1 and User Story 3 scenarios 1–3.
- **FR-006-02**: Attach source repository and full commit revision metadata and record the immutable published digest with links or references to required checks and the publishing run. Operators MUST be able to select the multi-platform release by digest and distinguish its platform-specific content. Optional commit tags MUST supplement, never replace, immutable identity. Acceptance: User Story 1 scenarios 1 and 3, User Story 2 scenarios 2 and 4, and the digest distinction edge case.
- **FR-006-03**: Each successfully delivered release MUST support linux/amd64 and linux/arm64 with successful build verification for both. Perform and record a runtime smoke check on the local lab architecture, provisionally linux/arm64, covering startup, established health behavior, and valid queued-job submission/retrieval against initialized test storage. A failed platform build or required runtime smoke check MUST prevent a successful release outcome. Acceptance: User Story 1 scenarios 1–2 and AC-006-02.
- **FR-006-04**: Document the selected GHCR owner/package, package visibility, any required maintainer visibility setup, and anonymous pull verification for the public learning image. A clean local cluster MUST pull and run the recorded digest without registry credentials or preloaded application images. Package selection and ownership remain deferred in DC-006-02; public visibility is required, not optional. Acceptance: User Story 2 scenarios 1–3.
- **FR-006-05**: Untrusted PRs MUST NOT publish or obtain package-write authority. Confine package-write permission to the trusted publishing job; retain feature 004's minimal read permissions for checks and exclude credentials from logs, image content, and public evidence. Define safe tag handling: optional commit tags identify the full source revision and MUST NOT silently be reassigned to a different digest; mutable convenience tags, if provided, MUST be documented as mutable and MUST NOT be the deployment identity. Tag names alone MUST NOT grant trust. Acceptance: User Story 1 scenario 4, User Story 3 scenarios 3–4, and later inspection of tag policy and sanitized output.

### Key Entities

- **Release Candidate**: The image content built for a source revision, with required-check and platform verification results; it is not automatically a successfully delivered release.
- **Published Release Reference**: The GHCR package and immutable multi-platform digest, with the related platform-specific image identities.
- **Source Traceability Record**: Source repository, full commit revision, metadata, required-check evidence, publication attempt, and resulting digest.
- **Platform Verification**: Build outcomes for linux/amd64 and linux/arm64 and a runtime smoke outcome on the local architecture.
- **Publication Authority**: The trusted event/revision boundary and narrowly scoped package-write access available only to the publishing job.
- **Package Visibility**: Public registry access that permits clean anonymous pulls without disclosing application or database credentials.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are future observable outcomes, not claims that publishing or deployment has occurred. No speed, concurrency, or availability target is invented.

- **SC-006-01**: Every successful release record identifies one exact source revision, its passing required checks, its publishing run, its immutable multi-platform digest, and both required platform entries, with zero missing traceability fields.
- **SC-006-02**: Every successful release has two successful platform build verifications and a successful local-architecture runtime smoke result; zero incomplete-platform or failed-smoke attempts are represented as successful releases.
- **SC-006-03**: An operator completes AC-006-02 from a clean pull context with zero registry credentials and no preloaded application image, then submits and retrieves a queued job using the published digest. The exact package reference remains incomplete pending DC-006-02.
- **SC-006-04**: All failed-required-check and untrusted-PR cases produce zero release images, and permission review finds zero package-write grants to untrusted PR or quality-check jobs.
- **SC-006-05**: Reviewing tag handling and repeated publication attempts finds zero silent reassignment of an existing commit tag to different content and zero deployment selections dependent on mutable tags. Diagnostic evidence contains zero publishing or database secret values.

## Assumptions

- Provisional: trusted main-branch pushes are the only initial publication trigger. A trusted release/tag path is an optional later explicit design, not an accepted requirement for this draft.
- Provisional: record the multi-platform index digest as the release/deployment reference and its relationship to each platform-specific digest. Optional tags provide convenience only.
- Provisional: optional commit tags use the full source revision and preserve their first successful digest association. No convenience tag such as latest is required.
- Provisional: the local runtime target is linux/arm64, consistent with feature 003's observed ARM64 workstation; actual cluster architecture must be documented and verified during implementation. Runtime testing on the second architecture is not promised by the requirement to build-verify both.
- Provisional: a maintainer controls an eligible GHCR package and can make the learning image public. Neither account ownership nor package visibility is established by this draft.
- Build repeatability follows feature 004's declared toolchain and locked dependencies; bit-for-bit reproducible rebuilds, permanent digest retention, signatures, and production supply-chain guarantees are not added.
- Deployment verification is a later manual operator action using feature 005's private cluster access and migration prerequisites. Publication does not update the running lab automatically.
- The constitution is an unfilled template; its placeholders and commented examples are not ratified decisions and remain unchanged.

## Dependencies and Compatibility Boundaries

- **Roadmap dependencies: 004 and 005**, [Pull-request quality checks](../004-ci-quality/spec.md) and [Local Kubernetes application deployment](../005-local-kubernetes/spec.md), for required checks, permission separation, and clean-cluster execution. Dependency implementations need not exist to draft this feature.
- [Feature 003](../003-docker-workflow/spec.md) supplies the non-root application package and separated build/runtime stages. This feature adds two-platform registry delivery without removing local build support.
- Feature 004's main-branch quality checks remain read-only and do not themselves publish. Feature 006 adds a separately authorized publishing responsibility rather than exposing publication credentials to those checks. Current `.github/` ignore rules remain unchanged; their conflict with shared Actions delivery is deferred in DC-006-01.
- Feature 005's locally built image workflow remains available; this feature adds manual selection of a public published digest without automatic deployment. Existing storage, migration, timeout, and cleanup decisions remain owned by their earlier specifications.
- [Feature 001](../001-job-api-health/spec.md) defines the public API; feature 002 alone supersedes its temporary-storage/restart-loss behavior. Preserve HTTP 202 plus UUID for accepted text_report jobs, HTTP 200 retrieval with unchanged public fields, documented malformed-input 4xx responses, and unknown valid UUID 404 after a successful lookup. Jobs remain queued, with UTC timestamps and unchanged text; preserve the overview's non-whitespace requirement, 10,000 Unicode scalar-value limit, and 64 KiB body limit.
- [Feature map](../../feature-map.md) and [project overview](../../project-overview.md) supply roadmap and named project constraints. Future GitOps reconciliation is not part of this feature.

## Out of Scope

- Automatic deployment, automated deployment PRs, automatic image discovery, and GitOps reconciliation.
- Signing infrastructure, a paid registry, production supply-chain guarantees, and permanent artifact retention promises.
- New cluster setup/storage design, public ingress, exposing the unauthenticated API publicly, or sharing database credentials with image consumers.
- Worker processing, generated reports, new public operations, and new job types.
- Clarification sessions, plans, tasks, workflow files, builds, publication, visibility changes, tests, deployments, provisioning, or modifications to earlier specifications, ignore rules, and the constitution in this invocation.

## Deferred Clarifications

- **DC-006-01 — Shared workflow ownership**: [NEEDS CLARIFICATION: How should the shared GitHub Actions quality and publishing workflows be versioned and made available remotely given the explicit instruction to keep .github/ ignored and local only?] Affects FR-006-01, FR-006-05, feature 004's shared automation prerequisite, and the trusted-event acceptance path. Do not silently restore tracking or assume local-only workflow files run remotely.
- **DC-006-02 — Public package identity**: [NEEDS CLARIFICATION: Which GHCR owner/package will host the public learning image, and who is responsible for establishing and verifying its public visibility and publishing access?] Affects FR-006-04, AC-006-02, and SC-006-03. Anonymous access is mandatory; the selected package and ownership are not invented here.

These questions are recorded for a later clarification pass, not being asked now. This specification remains draft and is not ready for planning or implementation.
