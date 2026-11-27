# Backend Engineering Development Standards
## Node.js · TypeScript · Express · Production-Grade Services

**Document type:** Engineering standards and operating baseline  
**Version:** 1.0  
**Status:** Proposed baseline for team review and adoption  
**Applies to:** Node.js backend applications and independently deployable services  
**Last updated:** 27 November 2026

---

## 1. Purpose

This document defines the engineering standards used to design, build, test, secure, deploy, and operate maintainable Node.js backend systems.

The objective is to establish a consistent, verifiable baseline so each service is maintainable, secure, predictable under load, resilient during failures, observable in production, and independently testable, buildable, deployable, and operable where appropriate.

Apply these standards proportionately. A small internal API does not automatically need the same infrastructure as a high-volume payment service.

## 2. Scope and assumptions

The baseline is designed primarily for:
- A supported Node.js LTS release.
- TypeScript with strict compiler settings.
- Express for HTTP APIs.
- REST APIs with explicit versioning and OpenAPI documentation.
- Vitest and Supertest for automated testing.
- Structured JSON logging.
- Container-based or equivalent repeatable deployment.
- Cloud hosting, with the provider selected according to workload, team capability, compliance, and cost.

The standards are technology-aware but not tied to a specific cloud provider, database, message broker, authentication provider, or deployment platform. Record those decisions in Architecture Decision Records (ADRs).

For independently deployed services, each service should have clear ownership of its code, runtime configuration, API contracts, data, deployment pipeline, and operations. Separate repositories may be appropriate where that is the chosen organizational model; a repository layout alone does not establish service independence.

## 3. Standard levels

| Level | Meaning | Expected treatment |
|---|---|---|
| **L1 — Mandatory** | Required for security, correctness, maintainability, or safe production operation. | Implement or obtain an approved, time-bound exception. |
| **L2 — Recommended** | Strong default that improves quality or operations in most services. | Adopt unless the service documents why it is unnecessary. |
| **L3 — Contextual** | Useful only when justified by workload, risk, scale, or business need. | Adopt only after documenting the problem and trade-offs. |

The required outcome is mandatory; the implementation technology may vary. No tool is mandatory merely because it appears in this document.

## 4. Architecture and code organization

### 4.1 Separation of concerns — L1
- Keep HTTP transport concerns separate from business rules and persistence details.
- Keep controllers/routes thin: validate input, invoke application logic, and map results to HTTP responses.
- Keep business rules out of Express middleware and database hooks unless genuinely persistence-specific.
- Define explicit module boundaries and avoid circular dependencies.
- Do not import another service's private source code. Integrate through a published API or event contract.
- Keep configuration and environment-specific values out of business logic.

### 4.2 Design guidance — L2
- Organize by business capability or feature where this improves cohesion.
- Use application/use-case modules to coordinate workflows.
- Introduce repository/adapter abstractions when they isolate meaningful infrastructure dependencies; avoid abstraction without a clear benefit.
- Keep shared libraries small, independently versioned, and backward-compatible.
- Avoid a generic `common` module becoming a dumping ground.

Illustrative structure (adapt to the repository; do not copy blindly):

```text
src/
  app.ts
  server.ts
  config/
  modules/
    example/
      example.routes.ts
      example.controller.ts
      example.schema.ts
      example.service.ts
      example.repository.ts
      example.types.ts
  middleware/
  integrations/
  database/
  errors/
  observability/
  workers/
  utils/
tests/
docs/
```

### 4.3 Dependency rules — L1
- Dependencies should point toward stable business/application logic, not force core rules to depend on Express or a specific database.
- Do not use hidden cross-module coupling through shared mutable state.
- Do not expose database entities or internal implementation types as public API contracts.
- Avoid circular imports and undocumented import-time side effects.
- Use explicit parameters or dependency injection for dependencies that need substitution in tests (L2).

### 4.4 Architecture decisions — L1
Record significant decisions in ADRs: context, options, decision, consequences, owner, and date. Examples include service boundaries, database selection, authentication, synchronous versus asynchronous communication, and deployment platform.

## 5. Node.js, TypeScript, and Express foundation

### 5.1 Runtime and dependencies — L1
- Use a supported Node.js LTS release and document the supported version.
- Commit a lockfile and use reproducible dependency installation.
- Define scripts for build, test, lint, type-check, and local execution.
- Review dependency maintenance, security advisories, license, and necessity before adoption.
- Remove unused packages and avoid unnecessary dependencies.
- Define a dependency and Node.js upgrade cadence (L2).

### 5.2 TypeScript — L1
- Enable strict type checking (`strict: true`).
- Avoid `any`; use `unknown` at untrusted boundaries and narrow safely.
- Do not treat TypeScript types as runtime validation.
- Validate request bodies, query/route parameters, environment variables, and external responses at runtime.
- Keep public types explicit and avoid leaking internal implementation types.
- Consider `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` where compatible (L2).

### 5.3 Express lifecycle — L1
- Separate app construction from network startup (for example, `app.ts` and `server.ts`) so tests can import the app without binding a port.
- Register middleware in a deliberate order.
- Use central error-handling middleware and consistent async route failure handling.
- Implement graceful shutdown: stop accepting new work, drain in-flight requests, close database/broker connections, and exit within a defined deadline.
- Do not start listeners or workers as import-time side effects.
- Keep middleware focused on one responsibility (L2).

## 6. Configuration and secrets

**L1 — Mandatory**
- Validate required environment variables at startup and fail fast with a safe, actionable error.
- Centralize configuration access; do not read `process.env` throughout business modules.
- Separate configuration by environment without committing secrets.
- Never log, return, or expose passwords, tokens, API keys, private keys, connection strings, or sensitive personal data.
- Use a secrets manager or secure hosting-platform secret facility for production secrets.
- Apply least privilege to service identities and secret access.
- Define credential rotation procedures.

**L2 — Recommended**
- Maintain `.env.example` with variable names and safe placeholders only.
- Document which configuration is required, optional, secret, and environment-specific.

## 7. API design and contracts

### 7.1 HTTP conventions — L1
- Use resource-oriented REST conventions consistently.
- Version public APIs deliberately (for example, `/api/v1`) and define deprecation/retirement policy.
- Use appropriate HTTP methods and status codes.
- Validate client-controlled input before business processing.
- Define consistent success and error response formats.
- Implement pagination, filtering, and sorting where collections can grow.
- Set request body and upload size limits.
- Never expose internal stack traces, database errors, or implementation details.
- Define authorization requirements for every protected endpoint.

### 7.2 API documentation — L1
- Maintain an OpenAPI contract for externally consumed APIs.
- Document authentication, permissions, headers, parameters, schemas, error cases, and examples.
- Keep the specification aligned with implementation and validate it in CI where practical.
- Use contract-generated clients or server scaffolding where useful (L2).

### 7.3 Compatibility and idempotency — L1
- Avoid breaking changes without an explicit migration and communication plan.
- Use idempotency controls for operations where duplicate requests could cause financial, contractual, or other consequential side effects.
- Define duplicate-request behavior for webhook handlers and retryable commands.
- Add contract tests for important service boundaries (L2).

## 8. Security standards

Security must be considered during design, implementation, testing, and operations.

### 8.1 Authentication and authorization — L1
- Use a reviewed authentication mechanism appropriate to the application and threat model.
- Enforce authorization on the server for every protected operation.
- Check object-level access on every request; possession of an object ID is not proof of permission.
- Apply least privilege to users, services, database accounts, and infrastructure identities.
- Define token expiry, refresh, revocation, and key rotation where tokens are used.
- Never rely on frontend-only checks for access control.

### 8.2 Input, output, and attack surfaces — L1
- Validate and normalize untrusted input using allowlists and explicit schemas.
- Use parameterized database queries or safe ORM query construction.
- Prevent mass assignment by explicitly selecting writable fields.
- Protect against injection, path traversal, insecure deserialization, and unsafe file handling.
- Protect outbound requests against SSRF; restrict destinations where applicable.
- Verify webhook signatures and enforce replay/duplicate protection.
- Set secure upload constraints, content checks, storage permissions, and malware scanning where appropriate.
- Apply security headers, explicit CORS allowlists, request size limits, and risk-based rate limits.
- Redact secrets and sensitive data from logs and error responses.

### 8.3 Operational security — L1
- Run production processes as non-root where supported.
- Keep production images and operating-system packages patched.
- Scan dependencies and container images in the delivery pipeline.
- Restrict administrative endpoints and internal diagnostics.
- Define vulnerability remediation and incident escalation processes.
- Use OWASP ASVS and OWASP API Security Top 10 as risk-based references (L2).

## 9. Database and data management

### 9.1 Data access — L1
- Use connection pooling and configure pool limits according to database capacity and workload.
- Use parameterized queries or safe query builders.
- Add indexes based on query patterns and validate their impact.
- Avoid unbounded queries and result sets.
- Use transactions where multiple changes must succeed or fail together.
- Handle concurrency and uniqueness constraints at the persistence layer, not only in application code.
- Keep database credentials least-privileged and environment-specific.

### 9.2 Migrations and recovery — L1
- Version and review schema migrations.
- Test migrations against representative data and realistic deployment conditions.
- Prefer backward-compatible expand-and-contract migrations when old and new application versions may coexist.
- Define backup retention and test restoration; an untested backup is not a verified recovery plan.
- Document applicable data retention, deletion, and access requirements.
- Monitor slow queries, pool saturation, connection errors, and storage growth (L2).

### 9.3 Service data ownership — L1 for independently deployed services
- Establish an authoritative owner for each business data set.
- Do not let multiple services informally write to the same service-owned tables.
- Share data through explicit APIs, events, or governed read models.
- Document consistency expectations and recovery behavior for cross-service workflows.
- Avoid uncontrolled dual writes. Evaluate an outbox or equivalent pattern when reliable event publication is required.

## 10. Error handling and resilience

**L1 — Mandatory**
- Use a consistent error model with stable machine-readable error codes.
- Distinguish expected operational failures from unexpected programming failures.
- Return safe client messages; keep diagnostic detail in access-controlled logs.
- Set explicit timeouts for outbound HTTP, database, and other network operations.
- Bound retries, use backoff and jitter where appropriate, and retry only safe-to-retry operations.
- Prevent retry storms and cascading failures.
- Define behavior when critical dependencies are unavailable.
- Give background jobs bounded attempts, failure visibility, and a recovery/dead-letter strategy where applicable.
- Make consequential operations idempotent or otherwise protect against duplicate execution.

**L2 — Recommended**
- Add circuit breakers or bulkheads when dependency behavior and traffic justify failure isolation.
- Define graceful degradation for non-critical features.

## 11. Logging, monitoring, and observability

### 11.1 Logging — L1
- Emit structured logs (JSON in production).
- Include timestamp, severity, service name, environment, and request/correlation ID where relevant.
- Record actionable context without logging secrets or unnecessary sensitive data.
- Use consistent log levels and avoid noisy logs that obscure important signals.
- Include diagnostic context without exposing private information.
- Use a maintained structured logger such as Pino or an equivalent (L2).

### 11.2 Metrics and traces — L1 for production services
- Monitor request rate, latency, error rate, and resource saturation.
- Monitor dependency health and important background-job/queue behavior.
- Provide health and readiness endpoints with clearly defined semantics.
- Define alerts for user-impacting failures and capacity risks.
- Use OpenTelemetry or an equivalent for distributed tracing where service/dependency topology makes it valuable (L2).
- Maintain dashboards for service health, dependencies, deployments, and business-critical workflows (L2).

## 12. Performance and scalability

**L1 — Mandatory**
- Avoid blocking the Node.js event loop with CPU-heavy synchronous work.
- Bound memory, request sizes, concurrency, queue depth, and result sizes.
- Use streaming for large payloads where appropriate.
- Avoid N+1 database access and inefficient repeated remote calls.
- Configure connection pools and outbound concurrency intentionally.
- Keep application instances stateless where horizontal scaling is required.
- Establish performance baselines for critical endpoints and workflows.

**L2 — Recommended**
- Load-test important services before major launches or material workload changes.
- Measure p50, p95, and p99 latency, throughput, error rate, CPU, memory, and dependency saturation.
- Use caching only when freshness and invalidation behavior are understood.

**L3 — Contextual**
- Add worker processes, dedicated job services, distributed caches, queues, or autoscaling only when workload evidence supports them.
- Do not introduce Kubernetes, a service mesh, Kafka, or multi-region deployment by default. Document the problem, trade-offs, and operating cost each solves.

## 13. Testing and quality assurance

### 13.1 Test strategy — L1
- Automate tests for business-critical and regression-prone behavior.
- Include unit tests for isolated business rules.
- Include integration tests for database, cache, queue, and external adapters where used.
- Include API tests for routes, validation, authentication, authorization, and error handling.
- Test important failure paths, not only successful flows.
- Keep tests deterministic and independent of execution order.
- Use safe test data and isolated test environments.
- Use Vitest and Supertest as the default where compatible with the repository (L2).
- Add contract, security, and performance tests proportional to risk (L2).
- Set coverage thresholds based on criticality and risk; do not optimize for arbitrary 100% coverage.

### 13.2 Automated quality gates — L1
CI must run:
- Dependency installation from the lockfile.
- TypeScript type check.
- Lint and formatting validation.
- Automated test suite.
- Production build.
- Dependency vulnerability scan, with a documented triage and exception policy.

OpenAPI validation, migration checks, container scanning, secret scanning, and contract tests are recommended additions (L2). Mandatory checks should block merges when they fail.

## 14. Docker, CI/CD, and release management

### 14.1 Container standards — L1 when containerized
- Use reproducible, multi-stage builds where practical.
- Run as a non-root user.
- Keep runtime images minimal and exclude development dependencies where possible.
- Do not bake secrets into images or source control.
- Define health-check behavior and graceful termination.
- Pin base images intentionally and keep them patched.
- Supply configuration externally.

### 14.2 CI/CD — L1
- Build and test changes automatically before release.
- Promote the same immutable artifact through environments where possible.
- Separate deployment configuration and secrets by environment.
- Use controlled production approvals appropriate to risk.
- Define rollback or roll-forward procedures.
- Coordinate database migrations with application compatibility.
- Record deployed version, commit, and release metadata.
- Use canary, rolling, or blue/green deployment when platform and risk justify it (L2).

## 15. Cloud infrastructure and operations

**L1 — Mandatory for production**
- Separate development, staging, and production with appropriate access controls.
- Use infrastructure as code for repeatable, reviewable changes where feasible.
- Apply least-privilege IAM and network access rules.
- Use managed secret storage and secure TLS configuration.
- Define resource requests/limits or equivalent runtime capacity controls.
- Monitor application, infrastructure, and database capacity.
- Define backup, restore, incident response, and operational ownership.
- Document relevant DNS, ingress, load balancing, firewall, and private connectivity decisions.

**L2 — Recommended**
- Use multiple availability zones when availability objectives and budget justify them.
- Define infrastructure drift detection and change review.
- Maintain cost dashboards, budgets, and alerts.

**L3 — Contextual**
- Multi-region active-active, service mesh, advanced traffic management, and complex cluster orchestration require a documented availability or scale requirement.

## 16. Reliability, availability, and disaster recovery

**L1 — Mandatory for production**
- Define service-level indicators (SLIs) for availability, latency, and error behavior.
- Establish service-level objectives (SLOs) appropriate to business impact.
- Define alert thresholds and an escalation owner.
- Document dependency failure modes and expected service behavior.
- Define recovery time objective (RTO) and recovery point objective (RPO) where business continuity requires them.
- Test backup restoration and critical recovery procedures.
- Ensure shutdown and deployment processes do not abruptly discard in-flight work.
- Maintain incident response and post-incident learning processes.

**L2 — Recommended**
- Run periodic recovery exercises and failure simulations for critical services.
- Track error-budget consumption for services with formal SLOs.

## 17. Documentation and developer experience

**L1 — Mandatory**

Each service should document, as applicable:
- Purpose, ownership, and responsibilities.
- Local setup and supported runtime version.
- Required environment variables (names and descriptions, never secret values).
- Build, test, lint, type-check, and run commands.
- API contract and authentication requirements.
- Data stores, migrations, and local test setup.
- External dependencies and integration behavior.
- Deployment, rollback, health checks, and operational runbooks.
- Known limitations and support/escalation ownership.

Architecture diagrams, complex workflow sequences, troubleshooting guides, and contribution standards are recommended (L2).

## 18. Code review standards

Review each change for the following, as applicable:
1. Does it solve the stated requirement without unrelated scope expansion?
2. Does it preserve business behavior and API compatibility?
3. Are authorization and object-level access checks correct?
4. Is untrusted input validated and output safely handled?
5. Are errors, timeouts, retries, and duplicate execution handled?
6. Are database queries bounded and indexes appropriate?
7. Are logs useful and free of secrets or sensitive data?
8. Are tests meaningful, deterministic, and covering failure paths?
9. Are configuration, migrations, and deployment impacts documented?
10. Are performance and operational impacts understood?
11. Is documentation updated?
12. Are new dependencies and architecture choices justified?

## 19. Production readiness checklist

A service is not production-ready merely because it builds or passes unit tests.

### Application and API
- [ ] Supported runtime and reproducible build are documented.
- [ ] Runtime configuration is validated at startup.
- [ ] Input validation and consistent error handling are implemented.
- [ ] API contract and authorization rules are documented.
- [ ] Pagination and request limits protect potentially unbounded endpoints.

### Security
- [ ] Authentication and authorization are tested.
- [ ] Object-level access checks are tested.
- [ ] Secrets are stored and injected securely.
- [ ] Logs and errors do not expose secrets or sensitive data.
- [ ] Dependency and container scans have been reviewed.
- [ ] Rate limits, CORS, security headers, and upload controls are appropriate.

### Data and resilience
- [ ] Migrations are reviewed and deployment-compatible.
- [ ] Database pool and query behavior are bounded.
- [ ] Backup and restoration procedures are verified.
- [ ] External calls have timeouts and bounded retry behavior.
- [ ] Critical operations are idempotent or protected from duplicates.
- [ ] Dependency failure behavior is documented and tested.

### Testing and delivery
- [ ] Type check, lint, tests, and production build pass.
- [ ] Integration and API tests cover critical flows.
- [ ] CI quality gates are active.
- [ ] Deployment and rollback procedures are documented and tested.
- [ ] Post-deployment smoke checks are defined.

### Operations
- [ ] Health and readiness checks are meaningful.
- [ ] Logs, metrics, dashboards, and alerts are available.
- [ ] Service owner and escalation path are known.
- [ ] Capacity and performance have been assessed for expected load.
- [ ] SLO/SLI and recovery objectives are defined where appropriate.
- [ ] Runbooks and incident procedures are available.
- [ ] Cost and resource consumption are monitored.

Mark an item not applicable only with a rationale and an accountable reviewer.

## 20. Compliance and exceptions

For each applicable standard, maintain a compliance record:

| Field | Description |
|---|---|
| Standard ID | Stable identifier, e.g. `SEC-001`. |
| Level | L1, L2, or L3. |
| Applicability | Applicable, Not Applicable, or Pending Assessment. |
| Status | Compliant, Partially Compliant, Non-Compliant, or Not Verified. |
| Evidence | File, test, pipeline, configuration, dashboard, or operational record. |
| Gap / risk | Missing control and consequence. |
| Remediation | Action, owner, and target date. |
| Exception | Approved exception reference and expiry, if applicable. |

An exception must identify the standard, affected service, reason, risk, compensating controls, owner, approver, and expiry/review date. Security, privacy, and data-integrity exceptions require explicit risk-owner approval. Exceptions are time-bound and reviewed; they must not silently become permanent policy.

## 21. Ownership and change management

- Assign an engineering owner for this standards document.
- Review at least annually and after significant incidents, platform changes, or architectural shifts.
- Use semantic versioning: major for materially incompatible requirements, minor for new/expanded standards, patch for clarifications.
- Announce material changes and provide an adoption window where practical.
- Keep standards technology-neutral where possible; document approved technology choices separately.
- Retire obsolete standards explicitly.

## 22. Adoption roadmap

Adopt incrementally rather than attempting a risky all-at-once rewrite:

1. **Baseline assessment:** map the current codebase and delivery process against these standards.
2. **Prioritize risk:** address security, data integrity, authorization, secrets, and production failure risks first.
3. **Establish quality gates:** introduce type checking, linting, tests, build validation, and dependency scanning.
4. **Improve runtime safety:** configuration validation, error handling, timeouts, graceful shutdown, health checks, and structured logging.
5. **Strengthen operations:** metrics, alerts, runbooks, backup restoration, deployment and rollback verification.
6. **Modernize selectively:** refactor boundaries and extract services only when evidence supports the change.
7. **Track compliance:** maintain a service-level matrix with owners, evidence, and target dates.

Do not combine standards adoption with a broad architectural rewrite unless the business case and migration plan are approved.

## 23. Reference guidance

Verify current versions when adopting or updating implementation details:
- Node.js: https://nodejs.org/docs/
- TypeScript: https://www.typescriptlang.org/docs/
- Express: https://expressjs.com/
- OWASP Application Security Verification Standard: https://owasp.org/www-project-application-security-verification-standard/
- OWASP API Security Top 10: https://owasp.org/www-project-api-security/
- OpenAPI Specification: https://spec.openapis.org/oas/latest.html
- OpenTelemetry: https://opentelemetry.io/docs/
- Twelve-Factor App: https://12factor.net/
- Google SRE resources: https://sre.google/books/

These references inform the standards; they do not replace service-specific threat modeling, architecture decisions, or legal/regulatory obligations.

## Appendix A — Standard identifier scheme

| Prefix | Category |
|---|---|
| `ARC` | Architecture and code organization |
| `RUN` | Runtime, Node.js, TypeScript, Express |
| `CFG` | Configuration and secrets |
| `API` | API design and contracts |
| `SEC` | Security |
| `DB` | Database and data management |
| `REL` | Error handling and resilience |
| `OBS` | Logging and observability |
| `PERF` | Performance and scalability |
| `TST` | Testing and quality assurance |
| `CICD` | Build, deployment, and release |
| `INFRA` | Cloud infrastructure |
| `SRE` | Reliability and disaster recovery |
| `DOC` | Documentation and developer experience |

## Appendix B — Standard definition template

For each new or revised standard, capture:
- **ID and title**
- **Level:** L1 / L2 / L3
- **Scope and applicability**
- **Why it exists:** risk or engineering outcome addressed
- **Required practice:** specific, actionable rule
- **Verification:** how compliance is demonstrated
- **Evidence examples:** code, tests, configuration, pipeline, dashboard, runbook
- **Exception conditions**
- **Owner**
- **Review date / version**

**Core principle:** Every standard must explain *why* it exists, *what* the team must do, and *how* the team can prove it is being followed.
