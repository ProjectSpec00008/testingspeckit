# Project Constitution

## Core Principles

### Clean Architecture
Domain-first design, separation of concerns between layers (Domain, Application, Infrastructure, Presentation).

### SOLID Principles
Every class and method must adhere to SOLID to ensure maintainability, flexibility, and testability.

### Specification-Driven Development
- Specs drive the plan.
- Plan drives the tasks.
- Code changes must trace back to task IDs and acceptance criteria.

## Architecture Rules

### Domain-First
- Domain layer contains core business logic and entities.
- No dependencies from domain → infrastructure/presentation.

### Boundaries
- Use interfaces (ports) in the domain; implement adapters in infrastructure.
- REST controllers live only in the presentation layer.

### APIs
- RESTful only, documented with OpenAPI.
- No GraphQL or RPC allowed.

### Persistence
- Repository interfaces defined in the domain/application layer.
- Implementations in infrastructure.

### Testing
- Unit Tests: Mandatory for all domain logic and service classes.
- Integration Tests: Required for APIs and persistence boundaries.

## Development Process

### Workflow
- Specs → Plan → Tasks → Code: No skipping steps.
- Acceptance Criteria: Every task must have explicit acceptance criteria and be testable.
- Code Reviews: Mandatory before merging.
- Traceability: Every commit must link to a task ID.

## Licensing

### License
- MIT License.

### Dependencies
- Avoid copyleft (GPL, AGPL, etc.).
- Prefer Apache 2.0, MIT, BSD, EPL.
- NOTICE File: Must be kept up to date with third-party notices.

## Non-Negotiables

- No repository/DAO logic in controllers.
- No business logic in controllers or repositories — only in domain/application services.
- No direct dependencies from domain to frameworks.
- No GraphQL.
- Must follow Clean Architecture strictly.
- 100% test coverage for critical domain logic.

## Governance

- Constitution supersedes all other practices.
- Amendments require documentation, approval, and a migration plan.
- All PRs/reviews must verify compliance.
- Complexity must be justified.

**Version**: 1.1.0 | **Ratified**: TODO(RATIFICATION_DATE): explanation | **Last Amended**: 2025-10-01