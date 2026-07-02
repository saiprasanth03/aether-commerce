# Event Contracts (Apache Kafka)

The Auth Service leverages asynchronous event-driven messages via Apache Kafka to coordinate security states, trigger notifications, and feed analytics.

## Topic Topologies

| Topic Name | Purpose | Producer | Consumers |
| :--- | :--- | :--- | :--- |
| `auth.user.registered` | Broadcasts new user account creation. | Auth Service | Notification, User Services |
| `auth.security.alert` | Alert for suspicious activities (e.g., brute force lockouts). | Auth Service | Admin, Security Operations |
| `auth.user.updated` | Tracks credential updates (e.g., password change). | Auth Service | Session invalidation consumers |
| `user.status.suspended` | Instructs Auth Service to invalidate all active tokens. | User Service | Auth Service |

---

## Event Schemas

### 1. Published Event: `auth.user.registered`
Published immediately after a user submits the signup form.
- **Key**: `userId` (String) - enforces partition alignment.
- **Payload Schema**:
```json
{
  "eventId": "evt_7f23a9b1c",
  "eventType": "USER_REGISTERED",
  "timestamp": "2026-07-02T11:44:00Z",
  "payload": {
    "userId": "usr_9f83a21b",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "verificationCode": "verify_9fa872bca"
  }
}
```

### 2. Published Event: `auth.security.alert`
Emitted upon detection of suspicious patterns.
- **Key**: `email` (String)
- **Payload Schema**:
```json
{
  "eventId": "evt_9c12b7fa1",
  "eventType": "SECURITY_ALERT",
  "timestamp": "2026-07-02T11:44:00Z",
  "payload": {
    "userId": "usr_9f83a21b",
    "email": "user@example.com",
    "alertType": "BRUTE_FORCE_LOCKOUT",
    "ipAddress": "192.168.1.100",
    "userAgent": "Mozilla/5.0...",
    "details": {
      "failedAttempts": 5,
      "lockedUntil": "2026-07-02T11:59:00Z"
    }
  }
}
```

### 3. Consumed Event: `user.status.suspended`
Listened to by Auth Service to revoke active refresh sessions when an admin suspends a user.
- **Key**: `userId` (String)
- **Payload Schema**:
```json
{
  "eventId": "evt_8b11c9f83",
  "eventType": "USER_SUSPENDED",
  "timestamp": "2026-07-02T11:44:00Z",
  "payload": {
    "userId": "usr_9f83a21b",
    "reason": "Violation of terms of service"
  }
}
```
*Action Taken*: Upon receipt of this event, Auth Service removes all session hashes (`auth:refresh:<token>`) for `userId` from Redis and blacklists the current JWT `jti` configurations.
