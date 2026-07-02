# Troubleshooting & Runbook

This runbook acts as the primary operational triage reference for on-call engineers handling service issues.

## Diagnostic Commands & Logs

### Querying Logs in Grafana/Loki
To isolate logs for a specific error context, utilize the following LogQL query:
```logql
{service="auth-service", environment="production"} | json | level="error"
```

### Isolating Transactions via Trace Correlation
1. Find the `traceId` inside the failing API client response header (e.g., `x-trace-id: 4bf92f...`).
2. Paste the `traceId` value into the Jaeger search query input to isolate performance bottlenecks.

---

## 1. Out-of-Memory / Connection Issues

### Problem: PostgreSQL Database Connection Pool Exhausted
- **Symptoms**: Logs throw `TimeoutError: Connection acquisition timed out` and HTTP endpoints respond with `503 Service Unavailable`.
- **Causes**: Large user traffic peaks or unoptimized slow database queries holding connections open.
- **Triage & Mitigation**:
  1. Temporary scale out: Scale replication pods to partition traffic (decreases individual pod connection loads).
  2. Database inspection: Run diagnostics to find blocked transactions:
     ```sql
     SELECT pid, query, state, age(clock_timestamp(), query_start) 
     FROM pg_stat_activity 
     WHERE state != 'idle' AND age(clock_timestamp(), query_start) > interval '5 seconds';
     ```
  3. Kill slow blocked query processes:
     ```sql
     SELECT pg_cancel_backend(pid);
     ```

### Problem: Redis Connection Timeouts
- **Symptoms**: JWT revocation calls fail, logins requiring blacklisting timeout.
- **Triage & Mitigation**:
  1. Check Redis instance availability:
     ```bash
     redis-cli -h $REDIS_HOST -p $REDIS_PORT ping
     ```
  2. If Redis is unresponsive, check K8s CPU limits for eviction conditions. If eviction has occurred, verify memory policy flags (should be `volatile-lru` or `allkeys-lru` to auto-evict expired keys).

---

## 2. Security Alerts & Key Compromises

### Scenario: Private Key Leak (Asymmetric Token Signers)
- **Symptoms**: Malicious payloads signed by unauthorized parties bypass downstream gateway validation checks.
- **Mitigation Procedure**:
  1. Generate a new RSA Key Pair locally or via cloud KMS.
  2. Deploy the new public key configuration to the configuration manager (Vault/ConfigMap).
  3. Downstream services will automatically update JWKS public keys from the well-known JWKS endpoint.
  4. Manually revoke active sessions by populating the Redis token blacklist with wildcard patterns or incrementing the `tokenVersion` counter for all users.
