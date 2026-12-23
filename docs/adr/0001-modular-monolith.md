# ADR-0001: Adopt Modular Monolith Architecture

## Status

Accepted

## Date

2026-12-23

## Context

KumiRota is a workforce management and shift scheduling platform designed to support multiple organizations, workforce operations, scheduling workflows, and future intelligent scheduling capabilities.

The application requires clear business boundaries, maintainability, testability, and extensibility.

Introducing distributed services during the initial development phase would increase infrastructure complexity and operational overhead without sufficient business justification.

An architecture is required that provides strong modularity while maintaining a manageable development and deployment process.

## Decision

KumiRota will adopt a Modular Monolith architecture using Spring Boot and Spring Modulith.

The application will be organized around business capabilities using a package-by-feature approach.

Each business module will encapsulate its own business logic, persistence operations, and internal implementation.

Inter-module communication will be performed through explicitly exposed public APIs and application events.

The application will initially operate as a single deployable unit backed by PostgreSQL.

Spring Modulith will be used to support module organization, architectural verification, and event-driven communication.

## Alternatives Considered

### Traditional Layered Monolith

Advantages:

- Simple initial implementation.
- Familiar development structure.
- Minimal infrastructure requirements.

Disadvantages:

- Business boundaries may become unclear.
- Increased risk of tight coupling.
- Reduced maintainability as the application grows.

### Microservices Architecture

Advantages:

- Independent service deployment.
- Independent service scaling.
- Strong service-level isolation.

Disadvantages:

- Increased infrastructure and operational complexity.
- Distributed transaction challenges.
- Network communication overhead.
- More complex testing and monitoring.
- Higher development and maintenance costs.

### Modular Monolith

Advantages:

- Clear business module boundaries.
- Reduced infrastructure complexity.
- Simplified deployment and local development.
- Improved maintainability and testability.
- Potential for future service extraction.

Disadvantages:

- Modules share a single application runtime.
- Independent module deployment is not supported.
- Individual modules cannot be independently scaled.
- Architectural discipline is required to prevent unwanted coupling.

## Consequences

### Positive

- Business responsibilities are clearly separated.
- Development and deployment remain manageable.
- Architectural boundaries can be verified through automated tests.
- Modules can evolve with reduced coupling.
- Event-driven communication can be introduced without distributed infrastructure.

### Negative

- Application-level failures may affect multiple modules.
- The application is deployed and scaled as a single unit.
- Module isolation depends on architectural rules and their enforcement.

## Future Considerations

The architecture may evolve if business requirements, scalability demands, or operational constraints justify extracting specific modules into independent services.

Any significant architectural changes must be documented through additional Architecture Decision Records.

## References

- Spring Modulith: https://spring.io/projects/spring-modulith
- Spring Boot: https://spring.io/projects/spring-boot