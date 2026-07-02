# Auth Service API Specifications

All endpoints are prefixed with `/api/v1/auth`. Response bodies are formatted as JSON.

## Base Error Response Format
If an API request fails, the service returns a standard error contract:
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "The username or password provided was incorrect.",
    "details": {},
    "timestamp": "2026-07-02T11:44:00Z"
  }
}
```

---

## Endpoint Details

### 1. User Registration
Creates a new user account with pending verification.
- **URL**: `POST /register`
- **Headers**: `Content-Type: application/json`
- **Request Body**:
```json
{
  "email": "user@example.com",
  "password": "StrongPassword123!",
  "firstName": "John",
  "lastName": "Doe"
}
```
- **Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "userId": "usr_9f83a21b",
    "email": "user@example.com",
    "status": "PENDING_VERIFICATION",
    "mfaSetupRequired": false
  }
}
```

### 2. User Login (Password)
Performs initial validation. If MFA is enabled, returns a session payload requesting verification.
- **URL**: `POST /login`
- **Headers**: `Content-Type: application/json`
- **Request Body**:
```json
{
  "email": "user@example.com",
  "password": "StrongPassword123!"
}
```
- **Response (Standard - 200 OK)**:
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1Ni...",
    "refreshToken": "ref_84af312b9...",
    "expiresIn": 900
  }
}
```
- **Response (MFA Required - 200 OK)**:
```json
{
  "success": true,
  "data": {
    "mfaRequired": true,
    "mfaSessionId": "mfa_sess_82da8b7",
    "challengeType": "TOTP"
  }
}
```

### 3. Verify MFA Challenge
Verifies OTP code for logins requiring MFA.
- **URL**: `POST /mfa/verify`
- **Request Body**:
```json
{
  "mfaSessionId": "mfa_sess_82da8b7",
  "code": "123456"
}
```
- **Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1Ni...",
    "refreshToken": "ref_84af312b9...",
    "expiresIn": 900
  }
}
```

### 4. Refresh Tokens
Uses a valid refresh token to rotate keys.
- **URL**: `POST /refresh`
- **Request Body**:
```json
{
  "refreshToken": "ref_84af312b9..."
}
```
- **Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1Ni_new...",
    "refreshToken": "ref_91cb82fa8_new...",
    "expiresIn": 900
  }
}
```

### 5. Logout / Token Revocation
Revokes current tokens and clears active sessions.
- **URL**: `POST /logout`
- **Headers**: `Authorization: Bearer <accessToken>`
- **Request Body**:
```json
{
  "refreshToken": "ref_84af312b9..."
}
```
- **Response**: `200 OK`
```json
{
  "success": true,
  "message": "Successfully logged out."
}
```
