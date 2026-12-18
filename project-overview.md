# Project overview

## Product goal

A developer submits a small text-report job, receives an identifier, and later retrieves its processing status and report. An operator can deploy, observe, recover, and recreate the service using versioned configuration.

## Release boundaries

- Deployment PoC: features 001–007; jobs can be submitted and retrieved durably but are not yet executed.
- Working asynchronous service: feature 008.
- Operational learning: features 009–015.
- Optional hosting exercise: feature 016.

## Behavior to preserve

The supported job type is `text_report`. Payload text must contain at least one non-whitespace character and be at most 10,000 Unicode scalar values. The maximum HTTP request body is 64 KiB. Count characters as Unicode scalar values and words using whitespace splitting. Specify examples in the API contract so clients and tests agree.

A successful submission returns HTTP 202 and an opaque UUID. The public lifecycle is `queued → running → succeeded` or `failed`, with bounded retries introduced by feature 008. Fetching an unknown UUID returns 404; malformed input returns a documented 4xx response without a process crash. Before feature 008, accepted jobs remain queued. Responses expose timestamps and include the report only when complete; internal stack traces and credentials never appear in errors.

The service is initially an unauthenticated localhost lab. Keep the API, database, and Argo CD private to the workstation. Authentication, arbitrary user code execution, billing, a frontend, Kafka, a service mesh, and multi-region infrastructure are outside the PoC.

## Technical direction for planning

Use Rust with Axum/Tokio, SQLx/PostgreSQL, structured tracing, a multi-stage Docker image, and non-root runtime execution. Provide separate API and worker process modes in one codebase when feature 008 arrives. Use PostgreSQL as the initial durable queue; do not introduce a broker without an evidenced requirement.

Use kind locally, plain manifests understood by the learner, and Kustomize overlays for dev and staging. Initially keep desired-state configuration in `deploy/` in the same repository; Argo CD watches only the chosen environment path. Use a single-node non-HA Argo CD installation for the lab. Keep versions pinned in implementation artifacts and record upgrades.

GitHub Actions checks code on pull requests and publishes images only from trusted main-branch/release events. Start with a manual reviewed manifest update, then optionally automate deployment PRs. Record the desired image digest in Git. Argo CD owns ongoing application deployment; CI does not run remote kubectl commands.

PostgreSQL is a single-instance learning deployment with a PVC, not a production database availability design. Establish an explicit local StorageClass and reclaim behavior. Keep the database outside automatic destructive pruning until recovery is practiced. Begin secret delivery with a documented untracked local input; feature 012 adds encrypted Git storage.

## Suggested repository layout as implementation grows

```text
src/                         # API and later worker
migrations/                  # Versioned database changes
tests/                       # Behavior and integration checks
deploy/base/                 # Shared application resources
deploy/overlays/dev/
deploy/overlays/staging/
deploy/bootstrap/            # Cluster prerequisites and Argo CD app declarations
scripts/                     # Verified setup, smoke, and recovery helpers
feature-specs/          # Reviewed specification inputs supplied in this pack
specs/<managed-feature>/     # Spec Kit output, created as each feature begins
.github/workflows/
```

## Learning method

Before a change, explain what should happen. Run it, inspect real output, then record what happened. Prefer a small working change and one failure exercise over adding several unobserved tools. Save redacted evidence in `docs/evidence/<feature>/` when implementation exists; link exact commits and workflow runs where possible.

## Current specification-only phase

All roadmap features may be drafted before implementation. This phase produces independent feature specifications with deferred clarification; it does not authorize plans, tasks, code, tests, deployments, or infrastructure provisioning. Dependencies govern eventual implementation order. Existing managed feature 001 is preserved.
