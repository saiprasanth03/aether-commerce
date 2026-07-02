# Aether Commerce Auth Service Documentation

Welcome to the documentation for the Auth Service. This service handles all authentication, authorization, token lifecycle management, Multi-Factor Authentication (MFA), and security auditing for the Aether Commerce platform.

## Table of Contents

1. [Architecture Diagram & Layering](./architecture.md) - Clean architecture, Domain-Driven Design (DDD) principles, and Ports & Adapters details.
2. [API Spec & Contracts](./api.md) - Details on REST API endpoints, request/response structures, and status codes.
3. [Database Schema](./database.md) - Details on database models in PostgreSQL and Redis structure for caching.
4. [Security Policies](./security.md) - Cryptographic controls, JWT specifications, MFA setup, and brute-force protections.
5. [Event Contracts](./events.md) - Apache Kafka topics and event schemas consumed or published by the service.
6. [Deployment & Containerization](./deployment.md) - Docker setup, Kubernetes manifests, and deployment configs.
7. [Observability & Monitoring](./monitoring.md) - Metrics collections, logs tracking, and traces setup (Prometheus, Grafana, Loki).
8. [Testing Guide](./testing.md) - Unit, integration, E2E, and contract tests configurations.
9. [Development Guide](./development.md) - Local system prerequisites, bootstrap instructions, and coding standards.
10. [Troubleshooting & Runbooks](./troubleshooting.md) - On-call alerts resolution steps, common error codes, and disaster recovery.
11. [Changelog](./changelog.md) - Release tracking and version migration logs.
12. [Architecture Decisions (ADRs)](./decisions.md) - Architecture Decision Records detailing technical trade-offs.

## Technology Stack Recap
- **Runtime**: Node.js (v20+ LTS) with TypeScript (v5+)
- **HTTP Server**: Express / Fastify
- **Relational DB**: PostgreSQL
- **Key-Value Store**: Redis
- **Message Broker**: Apache Kafka
- **Observability**: OpenTelemetry API, Prometheus metrics exporter, Winston/Pino logger
- **Testing Tools**: Jest, Supertest, Testcontainers
