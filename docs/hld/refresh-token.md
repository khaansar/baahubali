# Refresh token: high-level design

**Endpoint:** `POST /auth-api/refresh`  
**Purpose:** Rotate a refresh token and issue a new access token for an existing session.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Browser client
    participant Gateway as API gateway
    participant IAM as IAM service
    participant Redis as Redis sessions and token families
    participant DB as IAM database

    Note over Client,Redis: Login establishes a session and refresh-token family
    Client->>Gateway: POST /auth-api/login
    Gateway->>IAM: Forward credentials
    IAM->>DB: Verify credentials and account
    IAM->>Redis: Create session and issue refresh family
    IAM-->>Client: Set access and refresh HttpOnly cookies

    Client->>Gateway: POST /auth-api/refresh with refresh cookie
    Gateway->>IAM: Forward public route without requiring access JWT
    IAM->>Redis: Look up token hash and run atomic rotation
    alt Current token
        Redis-->>IAM: Rotate to new token and mark old token used
    else Recently used token, replacement still current
        Redis-->>IAM: Return same replacement via encrypted grace record
    else Used token outside valid grace case
        Redis-->>IAM: Revoke family and session
        IAM-->>Client: 401 REFRESH_TOKEN_REUSED and clear cookies
    else Grace token superseded by later rotation
        Redis-->>IAM: Superseded
        IAM-->>Client: 409 REFRESH_TOKEN_SUPERSEDED with cookies unchanged
    else Missing or invalid token
        IAM-->>Client: 401 REFRESH_TOKEN_INVALID and clear cookies
    end
    opt Rotation or grace succeeds
        IAM->>DB: Load user and check sign-in eligibility
        IAM->>IAM: Create access JWT with existing session ID
        IAM-->>Client: 200 with new access and refresh cookies
        Client->>Gateway: Retry protected request with access cookie
    end
```

- Redis stores refresh-token hashes and family mappings. During the configured grace window (default 30 seconds), it also holds an encrypted replacement token to allow concurrent refreshes or a lost response to recover without branching the family.
- If the user no longer exists or cannot sign in, IAM revokes the session and family and returns an invalid-refresh response. Logout also revokes them.
- The refresh cookie is scoped to `/auth-api/refresh`; the access cookie uses `/`. Both are HttpOnly, and the response body contains no tokens. Clients should coordinate concurrent refreshes when possible.
- The gateway treats refresh as public so expired access tokens do not block it; IAM still validates the refresh token. See [detailed flow](../features/REFRESH_TOKEN_FLOW.md).

**Implementation:** [AuthController](../../iam-service/src/main/java/com/example/iam/controller/AuthController.java), [AuthServiceImpl](../../iam-service/src/main/java/com/example/iam/service/impl/AuthServiceImpl.java), [RefreshTokenService](../../iam-service/src/main/java/com/example/iam/security/RefreshTokenService.java), [gateway routes](../../api-gateway/src/main/resources/application.yml).
