# Changelog

All notable changes to the Auth Service will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0-beta.1] - 2026-07-02

### Added
- **Clean Architecture Scaffolding**: Structured directory layout separating core domain rules, use-cases, and external adapters.
- **Node.js Config**: Created initial typescript declarations (`tsconfig.json`), scripts configurations (`package.json`), and sample start entry point (`src/main.ts`).
- **Observability Hooks**: Initial configurations for Winston log mappings and OpenTelemetry metrics endpoints.
- **Docker Compose Definitions**: Configured local database, cache, and messaging infrastructure orchestration setups.
- **Architecture Documentation**: Detailed guides explaining database configurations, REST API contracts, and security rules.
