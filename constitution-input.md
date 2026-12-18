# Constitution input for Spec Kit

This is the reviewed input for the project-wide constitution, not a generated Spec Kit artifact. Ask `/speckit-constitution` to incorporate it into `.specify/memory/constitution.md` using the installed template.

## Principles

1. **Small, verifiable increments.** One feature at a time. Every feature needs an observable outcome, explicit exclusions, acceptance criteria, and a dependency boundary. Do not implement the roadmap from the overview.
2. **Local-first and free by default.** The required lab must run without a paid server, paid managed Kubernetes, or a required commercial service. Optional remote hosting has its own feature and cost review.
3. **Explainable engineering.** Choose the simplest design that teaches the intended skill. Keep business logic small; explain why each operational component exists. Avoid speculative abstractions and extra infrastructure.
4. **Honest portfolio evidence.** Distinguish planned, implemented, and verified work. Do not invent benchmark results, test passes, screenshots, workflow URLs, badges, or production-readiness claims.
5. **Contracts and data safety.** Preserve API behavior across features. Version schema changes. Every data-changing deployment needs a compatibility and recovery strategy; an image rollback alone does not undo a database migration.
6. **Meaningful verification.** Test API behavior and critical boundaries. Exercise real PostgreSQL integration where persistence or concurrency matters. Validate deployment configuration and perform smoke checks. Do not add tests solely to mirror trivial implementation details.
7. **Reproducible delivery.** Commit dependency locks, use immutable deployment image references, and pin tooling/actions in implementation artifacts where supported. Promote an existing image rather than rebuilding it per environment.
8. **Git as deployment intent.** After GitOps adoption, ongoing desired-state changes belong in Git and Argo CD reconciles them. Direct cluster changes are allowed for bootstrap and documented diagnostics/drills, then must be reconciled or reverted.
9. **Secrets and local boundaries.** No real credentials, decrypted secret files, kubeconfigs, private keys, or backups in Git or logs. Keep lab services private. Public ingress or authentication is a separately scoped decision. Use least privilege for CI and workload identities.
10. **Operational visibility.** Provide health signals, graceful shutdown, structured logs, resource sizing, and useful failure diagnostics as their features are introduced. Success criteria must be measurable without invented performance promises.

## Governance

The constitution applies across features. Feature specifications describe outcomes; plans explain implementation. Record material deviations and update affected artifacts. Review each artifact before advancing to the next workflow step. A feature is done only when requirements have been checked against observed behavior and its documentation is current.
