# Security Policies & Configurations

The Auth Service enforces industry-standard security patterns to protect user data, identity credentials, and APIs.

## 1. Cryptographic Safeguards

### Password Hashing
- **Algorithm**: bcrypt (Blowfish-based key derivation function).
- **Work Factor (Rounds)**: `12` (provides strong CPU cost scaling for password validation resistance).
- **Salting**: Automatically generated per-password by bcrypt.

### Encryption of Sensitive Fields
- **Fields**: MFA Secrets, Backup Codes.
- **Algorithm**: AES-256-GCM (Authenticated encryption with associated data).
- **Key Derivation**: Keys are loaded at boot via environment variables (derived via PBKDF2).

---

## 2. JWT Configuration (Tokens)

The service issues asymmetric JSON Web Tokens (JWT) signed with RSA-256 keys to assert identity to downstream resource services.

- **Signature Algorithm**: `RS256` (Asymmetric Private/Public key pair). The Auth service owns the private key; downstream services fetch the public key (JWKS) to verify integrity.
- **Access Token Expiry**: `15 minutes`. Short lifespan reduces the impact of token leakages.
- **Refresh Token Expiry**: `30 days`. Long-lived token rotated on every usage (Refresh Token Rotation - RTR) to detect replay attacks.

### Token Claims Structure
```json
{
  "iss": "aether-commerce-auth",
  "sub": "usr_9f83a21b",
  "aud": "aether-commerce-services",
  "exp": 1782998640,
  "nbf": 1782997740,
  "iat": 1782997740,
  "jti": "jwt_uuid_9fa872b",
  "role": "BUYER",
  "permissions": ["products:read", "orders:create"]
}
```

---

## 3. Session & Token Revocation

Since JWTs are stateless, instant token revocation is managed via a distributed blacklist:
1. **Revocation Trigger**: When a user logs out, rotates a token, or changes their password, the token ID (`jti`) is added to Redis.
2. **TTL Constraint**: Blacklist keys are set with a TTL matching the remaining lifetime of the access token.
3. **Downstream Verification**: Downstream gateways query the Redis cache (or a cached local bloom filter) to verify the `jti` is active.

---

## 4. Multi-Factor Authentication (MFA)

- **Standard**: RFC 6238 (TOTP: Time-Based One-Time Password Algorithm).
- **Verification Window**: `30 seconds`. We permit a drift window of `±1` step (30s before/after) to account for client clock synchronization variance.
- **Backup Codes**: Cryptographically random 8-character numeric strings. Validated codes are destroyed immediately (single-use constraint).

---

## 5. Brute Force Protection (Lockout)

- **Max Failures**: `5` consecutive incorrect login attempts.
- **Lock duration**: `15 minutes` sliding lockout window.
- **Lock Mechanism**: The `failed_attempts` counter is reset to `0` upon successful login or after the 15-minute lock expiration.
