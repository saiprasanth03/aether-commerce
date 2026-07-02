# Architectural Decision Records (ADR)

This document tracks major technical decisions, explaining the context, trade-offs, and reasons behind each choice.

---

## ADR-001: Pivot to Node.js/TypeScript for Microservices Backend

### Context
Initially, the service was planned to run on Java 21 with Spring Boot. However, to optimize execution costs, startup latency (Cold Start times in serverless models), and scale development flexibility across client/server boundaries, the backend platform has transitioned to a Node.js runtime.

### Decision
Implement the backend architecture using **TypeScript** on a Node.js runtime (v20+ LTS).

### Consequences & Trade-offs
- **Pros**:
  - Extremely fast start times (~200ms vs ~3-5s in JVM models), perfect for serverless scaling.
  - Reduced runtime memory footprint (usually <100MB per container vs JVM >512MB).
  - Standardized tooling language (TypeScript) across the frontend client and backend APIs, increasing developer mobility.
- **Cons**:
  - Node.js runs on a single-threaded event loop. CPU-bound calculations (like password hashing) can block request processing if not managed asynchronously (e.g., using native C++ multi-threaded bcrypt libraries).
  - Lack of Spring Boot's comprehensive dependency injection ecosystem (requires manual ports orchestration or modular frameworks like NestJS).

---

## ADR-002: Hexagonal Architecture (Clean Architecture / Ports & Adapters)

### Context
Microservices frequently outgrow their early persistence tools (e.g., swapping SQL for Document Stores, moving Express to Fastify). Tying domain rules directly to frameworks creates significant code rewrites during technology updates.

### Decision
Apply a strict Port & Adapters architecture pattern. Define interfaces (ports) in the application layer and implement them in the infrastructure layer.

### Consequences & Trade-offs
- **Pros**:
  - **Framework Agnostic**: The core domain can run without any HTTP server framework.
  - **High Testability**: Core logic is isolated, allowing fast unit testing without database connections.
- **Cons**:
  - Introduces boilerplate code (many interface ports, DTO-to-Entity mapping layers).

---

## ADR-003: Distributed Token Revocation using Redis Blacklisting

### Context
JSON Web Tokens (JWT) are stateless. Once signed, they remain valid until expiration, which presents a security vulnerability if a token is stolen.

### Decision
Verify the JWT ID (`jti`) claim against a Redis blacklist during gateway/service routing checks. Revoked tokens are cached with a TTL matching the token's remaining lifespan.

### Consequences & Trade-offs
- **Pros**:
  - Instant token revocation upon logout or password updates.
  - High performance: Redis memory scans add <2ms of overhead per API request.
- **Cons**:
  - Adds dependency on a highly available Redis cache cluster. If Redis goes down, validation falls back to stateless checks (fails closed or fails open security trade-offs).
