# Rust Job Platform

A local-first Rust backend and DevOps learning lab: from a tested API to container delivery, Kubernetes operations, and GitOps with Argo CD.

**Status: specification stage.** This repository currently contains the project overview, feature specifications, and implementation guidance. Application code, workflows, and deployed environments have not yet been implemented or verified. Capabilities below are learning goals until supported by working code and evidence.

## Why this project

Build and operate a small background job service while developing practical skills in Rust, Docker, Kubernetes, CI/CD, GitOps, and incident recovery. Each feature has its own specification and independently reviewable implementation.

The initial API accepts a text-report job and returns its identifier and status. Persistence follows. A later worker generates a deterministic report containing the input's Unicode character count and whitespace-separated word count. Keeping the business logic small leaves room for operational depth.

## Target architecture

```mermaid
flowchart LR
    User[API client] --> API[Rust API]
    API --> DB[(PostgreSQL)]
    Worker[Rust worker - later milestone] --> DB
    Source[GitHub application source] --> CI[GitHub Actions]
    CI --> Registry[GHCR image]
    CI --> Desired[GitOps manifests in Git]
    Desired --> Argo[Argo CD]
    Argo --> Cluster[Local Kubernetes]
    Registry --> Cluster
```

Argo CD runs inside the local cluster and retrieves desired state from Git. GitHub-hosted CI does not need inbound access to the laptop or cluster credentials. Deployment resumes when the local cluster is running and can reach GitHub and GHCR.

## Skills and portfolio evidence

| Area | Planned hands-on work | Evidence to add after implementation |
| --- | --- | --- |
| Rust backend | Axum, Tokio, validation, SQLx, migrations, graceful shutdown | API examples, integration tests, architecture decisions |
| Docker | Multi-stage builds, non-root runtime, Compose, architecture compatibility | Dockerfile, smoke tests, image metadata |
| Kubernetes | Deployments, Services, probes, resource sizing, PVCs | Manifests, rollout checks, troubleshooting notes |
| CI/CD | PR checks, protected release publishing, immutable image references | Workflow files and successful run links |
| GitOps | Argo CD, Kustomize, drift correction, environment promotion | Reviewed deployment commits and reconciliation evidence |
| Operations | Metrics, safe migrations, encrypted secrets, backup/restore | Dashboards, restore results, incident reports |

## Scope and implementation order

**Initial deployment proof of concept: features 001–007.** A submitted job remains queued until the worker milestone. A separate application-complete milestone adds feature 008. Features 009–015 deepen operational practice. Feature 016 is an optional remote deployment.

1. Job API contract and process health.
2. Durable PostgreSQL storage and initial migrations.
3. Docker packaging and local Compose workflow.
4. Pull-request quality checks.
5. Local Kubernetes deployment.
6. Immutable image publishing to GHCR.
7. Argo CD reconciliation from Git.
8. Durable background processing.
9. Safe schema evolution during deployment.
10. Dev-to-staging image promotion.
11. Metrics and operational dashboards.
12. Encrypted secrets in GitOps.
13. Database backup and restore.
14. Failure drills and recovery through Git.
15. Repeatable lab rebuild.
16. Optional remote K3s deployment.

See the [feature map](docs/feature-map.md) for individual specifications and dependencies.

## Planned stack

Rust, Axum, Tokio, SQLx, PostgreSQL, Docker, Compose, kind, kubectl, Kustomize, GitHub Actions, GHCR, and Argo CD. Colima supplies the Docker runtime on macOS. Prometheus, Grafana, and SOPS with age are later additions.

Start with one application repository, including `deploy/` GitOps manifests. Once the workflow is understood, the manifests may move to `rust-job-platform-gitops`. Splitting repositories is optional; it is not a prerequisite for learning GitOps.

## Start here

1. Read the [project overview](docs/project-overview.md).
2. Follow the [Spec Kit and Copilot guide](docs/specify-guide.md).
3. Adopt the [project constitution](docs/constitution-input.md) once.
4. Generate the managed specification for feature 001 from its reviewed input, then implement only that feature.
5. Repeat the feature workflow after each verified merge.

There is no application quickstart yet. Add verified run commands as features land. Do not copy planned commands into a working quickstart before they have been exercised.

## Cost model

Run Kubernetes locally and use public GitHub repositories with standard hosted Actions runners. GHCR holds container images. These choices target zero additional hosting or software subscription cost; electricity, internet, hardware, and any paid Copilot usage are separate. Actions artifact/cache allowances still apply. Copilot is optional and its account limits must be checked separately.

Current provider references: [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), [GHCR billing](https://docs.github.com/en/billing/concepts/product-billing/github-packages).

## Definition of done

A feature is complete when its acceptance scenarios work, relevant automated checks pass, the runbook explains how to verify it, and evidence is recorded. Update this README with implemented behavior only after verification. This lab demonstrates operational practice; a single-machine cluster does not demonstrate high availability across independent machines.
