# Mock Interview Platform — Backend

Backend services for the Mock Interview Platform. This repository is the source of truth for backend application code, API contracts owned by the backend team, backend tests, and backend-specific technical documentation.

## Product context

The platform helps candidates prepare for interviews through structured mock interviews, resume and skill-profile workflows, interview scheduling, and AI-assisted interview evaluation. Product scope, user journeys, pricing, and release priorities are governed by the Product Owner and the shared product documentation repository.

## Technology baseline

- Java 21
- Spring Boot
- REST APIs unless an approved architecture decision specifies otherwise

The exact Spring Boot version, build system, persistence technology, identity provider, AI provider/model, and deployment topology must be recorded in Architecture Decision Records (ADRs) before implementation depends on them. Do not silently introduce infrastructure or paid services.

## Repository layout

```text
.
├── AGENTS.md
├── README.md
├── docs/
│   ├── ENGINEERING_STANDARDS.md
│   └── GIT_WORKFLOW.md
└── (application source and tests — added in Sprint 0)
```

## Development setup

The application scaffold and exact run/test commands will be documented in this README when the build system and project structure are approved in Sprint 0. Until then, do not assume commands or configuration that are not present in the repository.

## Engineering principles

- Keep business logic independent of web, persistence, and AI-provider details.
- Validate inputs at system boundaries and return consistent, documented API errors.
- Protect personal information, resumes, interview transcripts, and assessment data.
- Make state-changing operations safe against retries where applicable.
- Add automated tests with every behavior change.
- Keep secrets out of source control; use environment-specific secret management.
- Document material design choices in `docs/adr/`.

## Contribution

Follow [AGENTS.md](AGENTS.md) and [docs/GIT_WORKFLOW.md](docs/GIT_WORKFLOW.md). Work must be delivered through a pull request with tests and review; do not push feature work directly to `main`.

## Status

Sprint 0 — repository initialization and architecture discovery.
