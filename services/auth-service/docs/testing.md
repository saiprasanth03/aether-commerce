# Testing Specifications

The Auth Service ensures high test coverage (>90% statement/branch coverage) using modern automated testing tools.

## Testing Framework & Setup
- **Base Test Runner**: Jest (configured via `ts-jest` for native TypeScript support).
- **Assertion Engine**: Jest Expect matching patterns.
- **E2E / Integration HTTP Client**: Supertest (for testing API endpoints without launching the full server listener).

---

## 1. Unit Testing Strategy (`tests/unit/`)
- **Target**: Domain Entities, Value Objects, Use Cases.
- **Rule**: Absolutely no database connection or network dependencies allowed. Use mocks for ports.
- **Mocking**: Outward infrastructure dependencies (like `UserRepositoryPort`, `CachePort`, `MessageBrokerPort`) are mocked using `jest.mock()` or manual test doubles.

### Unit Test Example Flow
1. Instantiate domain objects (e.g., `User` aggregate).
2. Mock the `UserRepositoryPort` to return the instance when queried.
3. Invoke `LoginUseCase` with valid credentials.
4. Verify use case returns token results and updates `lastLoginAt`.

---

## 2. Integration Testing Strategy (`tests/integration/`)
- **Target**: Infrastructure Adapters (`PrismaUserRepository`, `RedisCacheAdapter`, `KafkaEventPublisher`).
- **Isolation tool**: Testcontainers (via `@testcontainers/postgresql` and `@testcontainers/redis`).
- **Rule**: Validates actual SQL queries, transaction configurations, schema structures, and cache invalidation.

---

## 3. End-to-End (E2E) Testing Strategy (`tests/e2e/`)
- **Target**: HTTP Controllers, routers, middlewares, filters, and global error handlers.
- **Execution Flow**:
  1. Boot the application module using a mock config configuration.
  2. Swap out the real Kafka publisher for a memory-based mock tracker.
  3. Dispatch HTTP calls using `supertest` to endpoints.
  4. Query PostgreSQL test container to verify state changes, and check HTTP status/JSON outputs.

---

## 4. Contract Testing (`tests/contract/`)
- **Framework**: Pact (Consumer-Driven Contract Testing).
- **Purpose**: Prevents API breaking changes between Auth Service (provider) and client storefront/gateway (consumers).
- **Execution**: Generates contract pact JSONs stored in pact brokers, running contract validation runs on every commit.
