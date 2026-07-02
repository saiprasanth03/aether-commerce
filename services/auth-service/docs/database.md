# Database & Cache Design

The Auth Service relies on two storage layers: **PostgreSQL** for durable persistent transactional data and **Redis** for ephemeral, high-throughput caching and rate limiting.

## Persistent Layer: PostgreSQL

### Conceptual Schema

```
  ┌─────────────────┐             ┌──────────────────┐
  │     roles       │             │   permissions    │
  ├─────────────────┤             ├──────────────────┤
  │ id (PK)         │             │ id (PK)          │
  │ name (UQ)       │             │ name (UQ)        │
  └────────┬────────┘             └────────┬─────────┘
           │                               │
           └──────────────┬────────────────┘
                          ▼
             ┌─────────────────────────┐
             │    role_permissions     │ (Many-to-Many Join)
             ├─────────────────────────┤
             │ role_id (FK)            │
             │ permission_id (FK)      │
             └─────────────────────────┘

                                  ┌──────────────────┐
                                  │      users       │
                                  ├──────────────────┤
                                  │ id (PK)          │
                                  │ email (UQ)       │
                                  │ password_hash    │
                                  │ status           │
                                  │ failed_attempts  │
                                  │ locked_until     │
                                  │ role_id (FK)     ├─────► (Refers to roles.id)
                                  └────────┬─────────┘
                                           │
                           ┌───────────────┴───────────────┐
                           ▼                               ▼
               ┌───────────────────────┐       ┌───────────────────────┐
               │     mfa_configs       │       │     audit_logs        │
               ├───────────────────────┤       ├───────────────────────┤
               │ id (PK)               │       │ id (PK)               │
               │ user_id (FK)          │       │ user_id (FK)          │
               │ secret                │       │ event_type            │
               │ is_enabled            │       │ ip_address            │
               │ backup_codes          │       │ user_agent            │
               └───────────────────────┘       │ timestamp             │
                                               └───────────────────────┘
```

### Table Details

#### `users`
Tracks core user credentials and security state.
- `id` (UUID): Primary Key.
- `email` (VARCHAR(255)): Unique, normalized email.
- `password_hash` (VARCHAR(255)): Hashed password using bcrypt.
- `status` (VARCHAR(50)): ENUM (`PENDING_VERIFICATION`, `ACTIVE`, `SUSPENDED`, `LOCKED`).
- `failed_attempts` (INT): Counter for tracking consecutive bad logins.
- `locked_until` (TIMESTAMP): Expiry timestamp for lock timeouts.
- `role_id` (UUID): Foreign Key referencing `roles`.

#### `mfa_configs`
Contains Totp secret configurations for users.
- `user_id` (UUID): Foreign Key. Unique constraints ensure one record per user.
- `secret` (VARCHAR(255)): Encrypted TOTP seed string.
- `is_enabled` (BOOLEAN): Denotes if MFA challenge is active.
- `backup_codes` (TEXT): Encrypted array of static backup OTPs.

---

## Caching Layer: Redis

Redis is leveraged for transient tokens, session states, and security enforcement mechanisms.

### Key Topology

| Key Pattern | Data Type | TTL | Description |
| :--- | :--- | :--- | :--- |
| `auth:refresh:<refresh_token>` | String | 30 Days | Maps a refresh token UUID to a JSON payload containing `{ userId, deviceId, scopes }`. |
| `auth:blacklist:<jti>` | String | 15 Mins | Access Token ID (`jti`) blacklist to revoke active JWTs upon logout or compromise. |
| `auth:mfa:<session_id>` | String | 5 Mins | Short-lived temporary session tracking MFA authorization state. |
| `auth:limiter:<ip_address>` | String | 1 Min | Rate limiting counter enforcing sliding window limits. |
| `auth:lockout:<email>` | String | 15 Mins | Indicator to bypass Postgres queries for locked out emails. |
