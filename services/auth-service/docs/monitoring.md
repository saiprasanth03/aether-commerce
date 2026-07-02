# Monitoring & Observability Spec

The service achieves observability through the three classic pillars: **Metrics** (Prometheus), **Tracing** (OpenTelemetry/Jaeger), and **Logs** (Winston/Pino, aggregated via Loki).

## 1. Custom Prometheus Metrics

Exported via HTTP on port `9090/metrics` or path `/metrics`.

### Key Metrics Defined

| Metric Name | Type | Labels | Description |
| :--- | :--- | :--- | :--- |
| `auth_login_attempts_total` | Counter | `status` (success, failed, locked) | Total authentication login requests processed. |
| `auth_mfa_verifications_total`| Counter | `status` (success, failed) | Total MFA verify attempts. |
| `auth_token_refreshes_total` | Counter | `status` (success, failed) | Total refresh token swaps performed. |
| `auth_http_request_duration_seconds` | Histogram | `method`, `route`, `status` | Sliding latencies for REST API responses. |
| `auth_redis_operations_duration_seconds` | Histogram | `operation` (get, set, delete) | Latency profiles of cache transactions. |

---

## 2. Distributed Tracing (OpenTelemetry)

Distributed tracing provides transactional context mapping across boundaries.
- **Trace Context Propagation**: W3C Trace Context standard is parsed from `traceparent` headers.
- **Span Annotations**:
  - `http.method`: e.g., `POST`
  - `http.route`: e.g., `/api/v1/auth/login`
  - `auth.user_id`: Mapped upon successful resolution.
  - `auth.login_type`: e.g., `credentials`, `oauth2_google`.
- **Database Spans**: Database transactions auto-instrumented by ORM providers (Prisma/TypeORM) to capture query latency and tracing spans.

---

## 3. Logging Strategy & Standards

Logs are formatted as structured JSON to stdout.

### JSON Log Schema
```json
{
  "timestamp": "2026-07-02T11:44:00.123Z",
  "level": "info",
  "message": "User login transaction completed successfully.",
  "service": "auth-service",
  "environment": "production",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "spanId": "00f067aa0ba902b7",
  "context": {
    "userId": "usr_9f83a21b",
    "ipAddress": "192.168.1.100",
    "elapsedMs": 42
  }
}
```

### MDC Context Fields
Ensure key tracking correlation indicators exist on every log:
- `traceId`: Matches tracing headers.
- `userId`: Matches active user.
- `correlationId`: Match string injected by API Gateways.
- `deviceId`: Identify origin device configurations.
