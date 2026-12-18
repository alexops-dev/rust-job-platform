# Feature Specification: Job API and Process Health

**Feature Branch**: `001-job-api-health`

**Created**: 2026-12-18

**Status**: Draft

**Input**: User description: "Create a feature specification for 'Job API and process health': submit a text_report job, retrieve it, clear errors, separate liveness and readiness health endpoints, graceful shutdown, temporary in-memory storage, jobs remain queued."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Submit a text report job (Priority: P1)

A client submits a `text_report` job containing some text to the service and immediately receives an identifier it can use later, without waiting for any processing.

**Why this priority**: Submission is the entry point of the whole platform; every later feature depends on jobs existing.

**Independent Test**: Submit a valid job request and verify the acknowledgement contains an identifier, a queued status, and a creation timestamp.

**Acceptance Scenarios**:

1. **Given** the service is running, **When** a client submits a `text_report` job with the text "Quarterly summary", **Then** the service responds with HTTP 202 and a body containing a UUID, the status `queued`, and a creation timestamp.
2. **Given** the service is running, **When** a client submits text of exactly 10,000 Unicode characters, **Then** the job is accepted with HTTP 202.
3. **Given** the service is running, **When** a client submits the same text twice, **Then** two distinct jobs with different identifiers are created.
4. **Given** a job was just accepted, **When** the acknowledgement is received, **Then** the status is `queued` and remains so (no processing occurs in this feature).

---

### User Story 2 - Retrieve a submitted job (Priority: P1)

A client looks up a previously submitted job by its identifier to see its type, status, and creation time.

**Why this priority**: Without retrieval, submission cannot be verified and later processing results have nowhere to be read.

**Independent Test**: Submit a job, then request it by the returned identifier and compare the details.

**Acceptance Scenarios**:

1. **Given** a job was submitted and acknowledged, **When** the client requests that job by its identifier, **Then** the service responds with HTTP 200 and the same identifier, type `text_report`, status `queued`, and the same creation timestamp, plus the submitted text.
2. **Given** a job was submitted earlier, **When** it is requested repeatedly over time, **Then** it still reports `queued` (no workers exist yet).

---

### User Story 3 - Receive clear errors (Priority: P2)

A client that sends bad input, a malformed identifier, or asks for an unknown job gets an unambiguous error that explains what went wrong, so it can correct the request.

**Why this priority**: Clear errors make the API usable and testable, but only matter once the happy path works.

**Independent Test**: Send each class of bad request and verify a distinct, descriptive error and no job created.

**Acceptance Scenarios**:

1. **Given** the service is running, **When** a client submits empty text or text containing only whitespace, **Then** the service rejects it with a client-error response explaining the text is required, and no job is created.
2. **Given** the service is running, **When** a client submits text longer than 10,000 Unicode characters, **Then** the service rejects it with a client-error response stating the limit, and no job is created.
3. **Given** the service is running, **When** a client submits a request that is not valid structured data, lacks the text field, has an unsupported job type, or has a text field that is not text, **Then** the service rejects it with a client-error response describing the problem.
4. **Given** the service is running, **When** a client requests a job using an identifier that is not a valid UUID, **Then** the service responds with a client-error response (distinct from "not found") saying the identifier is malformed.
5. **Given** the service is running, **When** a client requests a well-formed identifier for a job that does not exist, **Then** the service responds with HTTP 404 saying the job was not found.

---

### User Story 4 - Check process health (Priority: P2)

An operator or automated checker can independently ask whether the process is alive and whether it is ready to accept job traffic.

**Why this priority**: Separate health signals are needed to learn container and cluster health handling later, but do not deliver value to job submitters directly.

**Independent Test**: Query both health endpoints on a running service and during shutdown.

**Acceptance Scenarios**:

1. **Given** the process has started, **When** the liveness endpoint is queried, **Then** it reports healthy with HTTP 200 without depending on job storage state.
2. **Given** the service is fully started and able to accept jobs, **When** the readiness endpoint is queried, **Then** it reports ready with HTTP 200.
3. **Given** the service is shutting down, **When** the readiness endpoint is queried, **Then** it reports not ready (HTTP 503) while liveness continues to report healthy until the process exits.
4. **Given** the service is still starting and not yet able to accept jobs, **When** readiness is queried, **Then** it reports not ready (HTTP 503).

---

### User Story 5 - Shut down gracefully (Priority: P3)

When the process is asked to terminate, it stops accepting new work, lets in-flight requests finish, and exits cleanly.

**Why this priority**: Matters for safe restarts and later orchestration, but is not required for basic use.

**Independent Test**: Start a request, send a termination signal, and verify the request completes, new requests are refused, and the process exits successfully.

**Acceptance Scenarios**:

1. **Given** a request is in progress, **When** a termination signal is received, **Then** the in-progress request completes normally.
2. **Given** a termination signal was received, **When** a new job submission arrives, **Then** it is not accepted as a new job.
3. **Given** a termination signal was received and no requests are in flight, **When** shutdown completes, **Then** the process exits with a success status within a bounded time.
4. **Given** a request that does not complete, **When** the shutdown time limit is reached, **Then** the process exits anyway.

---

### Edge Cases

- Text containing multi-byte characters (accented letters, emoji, CJK): the 10,000 limit counts Unicode characters, not bytes; exactly 10,000 is accepted, 10,001 is rejected.
- Text with leading/trailing whitespace but non-whitespace content: accepted; the text is stored as submitted.
- Text containing newlines and tabs among other content: accepted.
- Whitespace-only text, including Unicode whitespace: rejected.
- Uppercase and lowercase UUID forms in lookups: a valid UUID in either form identifies the same job.
- Identifier that is empty, partial, or contains extra characters: treated as malformed.
- Unsupported job type or missing type: rejected with a clear error.
- Request body that is empty, truncated, or not valid structured data: rejected with a clear error.
- Unsupported HTTP method on a known path, or unknown path: standard "method not allowed" / "not found" responses, not a server failure.
- Many jobs submitted in rapid succession or concurrently: each receives a unique identifier and none overwrite another.
- Service restarted: previously submitted jobs are no longer found (expected, per temporary storage).
- Multiple termination signals received: shutdown proceeds once without error.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The service MUST let clients submit a job of type `text_report` containing a text value.
- **FR-002**: The service MUST accept text that contains at least one non-whitespace character and has at most 10,000 Unicode characters.
- **FR-003**: On accepting a job, the service MUST respond with HTTP 202 and include a unique UUID, the status `queued`, and the job creation timestamp.
- **FR-004**: The service MUST assign each accepted job a distinct identifier, including when identical text is submitted repeatedly.
- **FR-005**: The service MUST let clients retrieve a submitted job by identifier, returning HTTP 200 with its identifier, type, status, creation timestamp, and submitted text.
- **FR-006**: Jobs MUST remain in the `queued` status for their whole life in this feature; no processing, status change, or result is produced.
- **FR-007**: The service MUST reject text that is missing, empty, whitespace-only, or longer than 10,000 Unicode characters with a client-error response and MUST NOT create a job.
- **FR-008**: The service MUST reject requests with an invalid body, missing or unsupported job type, or non-text text value with a client-error response and MUST NOT create a job.
- **FR-009**: The service MUST respond to a retrieval request with a malformed identifier with a client-error response that is distinguishable from a missing-job response.
- **FR-010**: The service MUST respond with HTTP 404 when a well-formed identifier matches no job.
- **FR-011**: All error responses MUST use one consistent structure containing a machine-readable error category and a human-readable message, and MUST NOT expose internal details.
- **FR-012**: The service MUST provide a liveness check that reports whether the process is running, independent of whether it can accept jobs.
- **FR-013**: The service MUST provide a separate readiness check that reports ready only when the service can accept and retrieve jobs, and reports not ready (HTTP 503) while starting or shutting down.
- **FR-014**: On receiving a termination signal, the service MUST stop accepting new job submissions, report not ready, allow in-flight requests to complete within a bounded time, and then exit with a success status.
- **FR-015**: Job data MUST be held only in temporary in-memory storage; losing jobs on restart is expected and MUST NOT be treated as an error.
- **FR-016**: The service MUST handle concurrent submissions and retrievals without losing, duplicating, or corrupting jobs.

### Key Entities

- **Job**: A unit of requested work. Attributes: unique identifier (UUID), type (`text_report`), submitted text, status (`queued`), creation timestamp.
- **Error response**: A consistent description of a failure with an error category and a human-readable message.
- **Health status**: The liveness result (process running) and readiness result (able to accept jobs).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of valid submissions (including exactly 10,000 characters) receive an acknowledgement with identifier, `queued` status, and timestamp, and 100% of those jobs can then be retrieved with matching details.
- **SC-002**: 100% of invalid submissions covered by the acceptance scenarios (empty, whitespace-only, over-limit, bad body, unsupported type) are rejected with an explanatory error and create zero jobs.
- **SC-003**: Malformed-identifier lookups and unknown-job lookups return different, correctly categorised errors in 100% of test cases.
- **SC-004**: Submission and retrieval each complete in under 1 second for 99% of requests under a load of 100 concurrent clients, with no lost or duplicated jobs.
- **SC-005**: Both health checks respond in under 1 second, and readiness reports not ready within 1 second of a termination signal while liveness remains healthy until exit.
- **SC-006**: After a termination signal, in-flight requests complete successfully and the process exits with success status within 30 seconds in 100% of test runs.
- **SC-007**: A new developer can submit and retrieve a job following only the documented behavior in under 5 minutes.

## Assumptions

- Clients are developers and automated tools on a trusted local environment; no authentication, authorization, or rate limiting is provided.
- The service is accessed locally only; no network exposure beyond the local machine is in scope.
- The identifier is a standard UUID; the creation timestamp is a UTC date-time.
- The retrieved job includes the submitted text as received.
- Whitespace follows the Unicode definition; text is stored unmodified.
- The graceful-shutdown time limit defaults to 30 seconds.
- Duplicate submissions are not deduplicated.
- Memory limits or job-count limits are not enforced in this feature.
- Later features will add durable storage, background processing, and status transitions; this feature must not preclude them.

## Out of Scope

- Database persistence or any durable storage.
- Worker or background processing, status transitions beyond `queued`, and job results.
- Listing, updating, cancelling, or deleting jobs.
- Container images, Docker, Kubernetes, CI/CD, GitOps, and Argo CD.
- Authentication, authorization, and a frontend.
- Job types other than `text_report`.
