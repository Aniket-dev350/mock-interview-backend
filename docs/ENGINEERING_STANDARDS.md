# Backend Engineering Standards

These standards apply to all backend contributions. Where a product-wide standard is needed, keep the canonical version in the shared documentation repository and synchronize approved changes here.

## 1. General

- Prefer readable, explicit code over clever abstractions.
- Keep changes focused and avoid unrelated refactoring.
- Use meaningful names and small, cohesive classes/functions.
- Avoid premature optimization and premature microservices.
- Document non-obvious behavior and important trade-offs.

## 2. Java and Spring

- Target Java 21.
- Use Spring Boot conventions and dependency injection; avoid service-locator patterns.
- Keep controllers focused on HTTP concerns.
- Put business rules in application/domain services, not controllers or repositories.
- Use constructor injection.
- Avoid returning JPA/persistence entities from APIs.
- Handle errors centrally and consistently; do not swallow exceptions.
- Use immutable DTOs/value objects where practical.
- Manage transactions at clear application-service boundaries.

The exact Spring Boot release, build tool, formatting/lint tooling, and dependency policy must be selected in an ADR or repository configuration before being treated as fixed.

## 3. API design

- Use resource-oriented, versionable REST endpoints by default.
- Define request/response DTOs and validation rules.
- Use consistent HTTP status codes and a stable error schema.
- Do not leak stack traces, internal class names, SQL, or provider errors to clients.
- Define pagination and sorting for potentially large collections.
- Document authorization requirements and ownership checks for every protected resource.
- Coordinate breaking changes with frontend and QA before merge.

## 4. Security and privacy

- Apply least privilege and deny-by-default authorization.
- Validate and normalize untrusted input.
- Store secrets only in approved secret-management/configuration mechanisms.
- Never commit credentials, private keys, access tokens, OTPs, or production data.
- Never log passwords, tokens, OTPs, raw resumes, or sensitive interview content.
- Protect uploaded files with size/type validation, access controls, safe storage, and malware-scanning decisions documented before production use.
- Define retention/deletion behavior for personal data before production launch.
- Review dependencies for known vulnerabilities.

## 5. Reliability and performance

- Set explicit connection/read timeouts for remote calls.
- Use bounded retries with backoff only when safe; avoid retry storms.
- Make duplicate delivery/retries safe for operations that create or mutate business state.
- Use pagination and bounded queries; avoid unbounded data loads.
- Consider concurrency, rate limits, backpressure, and resource limits for AI and file-processing workloads.
- Define graceful degradation and failure handling for external dependencies.
- Measure before optimizing.

## 6. Testing

- Unit-test domain and application behavior.
- Integration-test persistence, messaging, and external adapters where applicable.
- Test validation, authorization, error mapping, duplicate requests, and failure paths.
- Use deterministic test data; do not use real customer data.
- Keep tests independent and repeatable.
- Add API/contract tests for externally consumed endpoints.

## 7. Observability

- Use structured, contextual logs.
- Include correlation/trace identifiers where available.
- Expose health/readiness behavior appropriate to the runtime.
- Add metrics for latency, throughput, error rate, queue/backlog, and dependency health as relevant.
- Ensure telemetry excludes secrets and sensitive personal data.

## 8. Documentation and review

- Record material architecture decisions in ADRs.
- Update API docs and README instructions when behavior or setup changes.
- PRs must explain intent, design, tests, risks, and rollout/rollback implications.
- Link every implementation PR to a GitHub issue.
- Do not push feature work directly to `main`.
