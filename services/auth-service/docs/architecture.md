# Auth Service Architecture

The Auth Service is designed using **Clean Architecture** (Ports & Adapters / Hexagonal Architecture) combined with **Domain-Driven Design (DDD)** principles. This layout ensures strict isolation of core business logic from framework concerns, infrastructure details, and delivery mechanisms.

## Core Architectural Layers

The codebase is partitioned into three main layers:

```
                  ┌──────────────────────────────────────────────┐
                  │                 INFRASTRUCTURE               │
                  │   (Express, Redis, Postgres, Kafka, etc.)    │
                  └──────────────────────┬───────────────────────┘
                                         │  (Implements)
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │                  APPLICATION                 │
                  │       (Use Cases, Commands/Queries, Ports)   │
                  └──────────────────────┬───────────────────────┘
                                         │  (Uses)
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │                    DOMAIN                    │
                  │   (Entities, Aggregates, Value Objects)      │
                  └──────────────────────────────────────────────┘
```

### 1. Domain Layer (`src/domain/`)
- Contains the heart of the business rules. It has absolutely zero external dependencies on Node frameworks, libraries (like Express or Prisma), or drivers.
- **Models (`models/`)**: Domain entities (like `User` which has mutable identities) and Value Objects (like `Email`, `PasswordHash` which are immutable).
- **Events (`events/`)**: Semantic business occurrences (e.g., `UserRegisteredDomainEvent`).
- **Services (`services/`)**: Domain services containing logic that operates across multiple entities.
- **Exceptions (`exceptions/`)**: Specific failures (e.g., `InvalidCredentialsException`).

### 2. Application Layer (`src/application/`)
- Orchestrates the flow of data to and from the domain layer.
- **Use Cases (`use-cases/`)**: Implementations of business workflows (e.g., `VerifyOtpUseCase`).
- **Commands & Queries (`commands/`, `queries/`)**: CQRS payloads representing actions to execute or data to fetch.
- **Ports (`ports/`)**: Boundaries defining inputs and outputs.
  - *Input Ports*: Interfaces representing workflows called by input adapters (e.g., HTTP Controller calls use cases).
  - *Output Ports*: Interfaces defining what the infrastructure must implement (e.g., `UserRepositoryPort`, `CachePort`, `MessageBrokerPort`).

### 3. Infrastructure Layer (`src/infrastructure/`)
- Handles low-level implementation details, frameworks, and external dependencies.
- **Adapters (`adapters/`)**:
  - *Input Adapters*: Controllers handling HTTP requests (`adapters/input/http/`) or event consumers listening to Kafka (`adapters/input/events/`).
  - *Output Adapters*: Implementations of output ports (e.g., `PrismaUserRepository` in `/persistence`, `RedisCacheAdapter` in `/cache`).
- **Security (`security/`)**: Cryptographic operations, JWT strategy implementations, MFA validation.
- **Config (`config/`)**: Hashing, database connections, environment settings bootstrap.

## Flow of Control (Request Lifecycle)

1. A REST request (`POST /api/v1/auth/login`) hits the Express Router.
2. The HTTP Input Adapter (Controller) parses the payload, validates DTO parameters, and maps them to a Command (`LoginCommand`).
3. The Controller executes the `LoginUseCase` (an Input Port implementation).
4. The Use Case requests the User Aggregate via the `UserRepositoryPort` (an Output Port).
5. The `UserRepositoryPort` implementation (Prisma Adapter in Infrastructure) queries PostgreSQL and constructs the Domain Aggregate.
6. The Use Case executes business validation rules on the Aggregate (e.g., checking password, locking account if expired).
7. If validation passes, the Use Case triggers a token generation port and saves state updates back via the repository.
8. The Use Case returns a Result DTO to the Controller.
9. The Controller maps the DTO to an HTTP Response (e.g., `200 OK` with JSON tokens).
