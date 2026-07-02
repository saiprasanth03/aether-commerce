# Deployment & Containerization Guide

The Auth Service is packaged as a containerized Docker image and deployed to cloud environments using Kubernetes (via Helm).

## Docker Containerization

The microservice utilizes a **multi-stage build** to optimize image sizes and prevent build tools (like TypeScript compiler) from leaking into runtime environments.

### Multi-Stage Flow Diagram
1. **Stage 1 (Build)**: Pulls standard `node:20-alpine`, copies codebase, installs all dependencies (`npm ci`), runs test suites, compiles TypeScript to ES2022 JavaScript code (`npm run build`).
2. **Stage 2 (Runtime Production)**: Pulls lightweight `node:20-alpine`, copies production dependencies only (`npm ci --only=production`), copies `./dist` output from Stage 1, and sets environment execution defaults.

### Port Configuration
- **Internal Port**: `8080` (HTTP Server port)
- **Monitoring Port**: `9090` (Prometheus metrics scraper target)

---

## Kubernetes Orchestration (Deployment Targets)

For orchestration, we leverage standard K8s resources.

### Standard Environment Config Map
Downstream environment values injected:
- `NODE_ENV`: Target execution environment (`production`, `staging`).
- `DB_HOST`, `DB_PORT`, `DB_NAME`: PostgreSQL endpoints.
- `REDIS_HOST`, `REDIS_PORT`: Redis cache nodes.
- `KAFKA_BOOTSTRAP_SERVERS`: Kafka broker arrays.

### Secrets Injection (SealedSecrets or AWS Secrets Manager)
Decrypted and mapped directly to environment inputs:
- `DB_PASSWORD`: Persistent database password.
- `JWT_PRIVATE_KEY` / `JWT_PUBLIC_KEY`: RSA PEM-encoded keys.
- `MFA_CRYPTO_SECRET`: AES encryption key.

### Probes Definition
- **Liveness Probe**: `GET http://localhost:8080/health/liveness` (Ensures server runtime is responding).
- **Readiness Probe**: `GET http://localhost:8080/health/readiness` (Checks active PostgreSQL and Redis connection status).

### Scaling Parameters
- **Replication Scale**: `Min: 3 pods`, `Max: 10 pods` (Supports high availability).
- **Horizontal Pod Autoscaling (HPA)**: Triggers additions at `>70%` target CPU or memory utilization.
- **Resource Constraints**:
  - `Requests`: CPU `500m`, Memory `512Mi`
  - `Limits`: CPU `1000m`, Memory `1024Mi`
