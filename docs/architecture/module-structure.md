# KumiRota — Module Structure

## 1. Architecture Overview

KumiRota follows a Modular Monolith architecture using Spring Boot and Spring Modulith.

The application is organized using a package-by-feature approach, where each business module encapsulates its own responsibilities, business logic, and data access operations.

## 2. Core Business Modules

| Module | Responsibility |
|---|---|
| identity | User accounts, authentication, and access control |
| organization | Organizations, branches, memberships, and invitations |
| workforce | Employees, skills, employment information, and availability |
| scheduling | Shift planning, assignments, and scheduling conflict detection |
| exchange | Shift exchange requests and open shift applications |
| leave | Leave requests and approval workflows |
| notification | Notification management and delivery |
| audit | Business operation tracking and audit history |
| analytics | Workforce statistics, reporting, and operational insights |

## 3. Module Boundaries

Each module is responsible for its own business domain and data.

The following architectural rules apply:

- Modules must encapsulate their internal implementation.
- Modules must not directly access another module's repositories or internal entities.
- Inter-module communication must use exposed public APIs or application events.
- Circular dependencies between modules are prohibited.
- Business logic must remain within its responsible module.
- Tenant isolation must be enforced for organization-scoped operations.
- Shared infrastructure must not contain module-specific business logic.

Module boundaries will be verified using Spring Modulith architecture tests.

## 4. Package Structure

The root package is `com.kumirota`.

- com.kumirota
    - identity
    - organization
    - workforce
    - scheduling
    - exchange
    - leave
    - notification
    - audit
    - analytics
    - shared

Each business module may contain the following internal packages:

- internal.controller
- internal.service
- internal.repository
- internal.entity
- internal.dto
- internal.mapper
- internal.enums
- internal.exception

Public module APIs and application events are exposed through the module's root package or explicitly declared named interfaces.

Internal packages are created when required by the module.

## 5. Naming Conventions

| Component | Convention | Example |
|---|---|---|
| Package | lowercase | workforce |
| Entity | PascalCase | Employee |
| Controller | Controller suffix | EmployeeController |
| Service | Service suffix | EmployeeService |
| Repository | Repository suffix | EmployeeRepository |
| Request DTO | Request suffix | CreateEmployeeRequest |
| Response DTO | Response suffix | EmployeeResponse |
| Mapper | Mapper suffix | EmployeeMapper |
| Enum | PascalCase | EmployeeStatus |
| Enum Constant | UPPER_SNAKE_CASE | FULL_TIME |
| Exception | Exception suffix | EmployeeNotFoundException |
| Method | camelCase | createEmployee |
| Application Event | Past-tense event name | EmployeeCreatedEvent |
| Unit Test | Test suffix | EmployeeServiceTest |
| Integration Test | IntegrationTest suffix | EmployeeIntegrationTest |

## 6. Shared Infrastructure

The shared package contains reusable technical components that support multiple business modules.

| Package | Responsibility |
|---|---|
| config | Common application configuration |
| exception | Global exception handling and standardized error responses |
| security | Shared security and tenant context components |
| persistence | Common persistence and auditing infrastructure |
| validation | Reusable validation components |
| i18n | Internationalization and localization infrastructure |
| util | General-purpose utility functions |

Shared components required by business modules must be exposed through explicit public interfaces.

The shared package must remain independent of business-specific implementation details.

## 7. Architectural Governance

Architectural decisions are documented using Architecture Decision Records (ADRs).

Module boundaries, dependency rules, and naming conventions must be maintained throughout the development lifecycle.

The module structure may evolve as new business requirements are introduced. Significant architectural changes must be documented.