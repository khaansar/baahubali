# Refresh-token flow

## Purpose and scope

This flow keeps a signed-in user authenticated after the short-lived access token expires, without exposing either token to browser JavaScript. It is implemented by `iam-service`, routed through the API gateway, and uses Redis as the refresh-token store.

The public endpoint is `POST /auth-api/refresh`. It is intentionally a gateway public path because an expired access token must not prevent a refresh request from reaching IAM.

## Tokens and cookies

Successful login creates one server-side gateway session, one access JWT, and one refresh-token family.

| Item | Value / location | Purpose |
| --- | --- | --- |
| Access token | `ACCESS_TOKEN` HttpOnly cookie | Short-lived JWT used by the gateway to authenticate normal requests. |
| Refresh token | `REFRESH_TOKEN` HttpOnly cookie, restricted to `/auth-api/refresh` | Long-lived opaque token used only to request a new token pair. |
| Session | Redis key `user:session:<userId>` | Ties the gateway session to the user and is removed when the token family is revoked. |
| Refresh-family state | Redis `refresh:*` keys | Tracks the current token hash, used-token hashes, and the user's active family. |

Cookie domain, `Secure`, and `SameSite` behavior come from `app.jwt.cookie-domain`, `app.jwt.cookie-secure`, and `app.jwt.cookie-same-site`. Both cookies are HttpOnly. The access-cookie lifetime is `app.jwt.expiration-ms`; the refresh-cookie lifetime is `app.jwt.refresh-expiration-ms`.

The refresh cookie is sent only to `/auth-api/refresh`, whereas the access cookie uses the root path. That restriction reduces unnecessary refresh-token exposure to other application routes.

## Login establishes the token family

```text
Client -> POST /auth-api/login (credentials)
IAM verifies credentials, account status, and verified email
IAM -> Redis: create gateway session
IAM -> Redis: issue one random refresh token in a new family
IAM -> Client: Set-Cookie ACCESS_TOKEN and REFRESH_TOKEN
```

`RefreshTokenService.issue` first revokes any existing family for that user, then creates a new family UUID and a 32-byte random, base64url-encoded token. Redis stores only the SHA-256 hash of the refresh token, never the usable token itself. It maintains:

```text
refresh:token:<hash>        -> <familyId>|<userId>|<sessionId>
refresh:family:<familyId>   -> <currentTokenHash>
refresh:user-family:<userId> -> <familyId>
```

The current-token, family, and user-family keys use the configured refresh-token lifetime as their TTL. During rotation, the old-token record also uses that lifetime; the temporary grace record instead uses the shorter configured grace-window TTL.

## Normal refresh and rotation

When the access JWT is rejected or is close to expiry, the client calls `POST /auth-api/refresh` with credentials included so the browser attaches the refresh cookie. There is no request body and the endpoint does not require `X-User-Id`.

```text
Client -> Gateway -> IAM: POST /auth-api/refresh + REFRESH_TOKEN cookie
IAM: SHA-256 the presented token and find its family
IAM: atomically rotate the family in Redis
IAM: load and validate the user
IAM: mint a new access JWT using the existing session ID
IAM -> Client: Set-Cookie ACCESS_TOKEN and REFRESH_TOKEN
Client: retry the original protected request
```

Rotation is a single Redis Lua operation. On a normal first use of the refresh token it:

1. Deletes `refresh:token:<oldHash>`.
2. Creates `refresh:used:<oldHash>` so later use can be detected.
3. Stores the replacement token hash as the only current token in the family.
4. Refreshes the TTL of the current user-family entry and the gateway session when that family is still the user's active family.
5. Returns the new opaque refresh token to IAM, which emits it only in the replacement cookie.

IAM then returns HTTP 200 with the normal API envelope and an empty data object:

```json
{
  "success": true,
  "status": 200,
  "message": "Token refreshed",
  "data": {}
}
```

The useful result is the two `Set-Cookie` headers, not a token in JSON.

## Concurrent refreshes and the grace window

Several failed API calls can otherwise use the same refresh cookie at nearly the same time. The preferred client behavior is **single-flight refresh**: allow one refresh call and make other failed requests await it before retrying.

IAM additionally tolerates a short race window configured by `app.jwt.refresh-reuse-grace-ms` (default: 30 seconds; it must be non-negative and shorter than the refresh lifetime). On the first rotation it temporarily records an AES-GCM encrypted copy of the replacement token under `refresh:grace:<oldHash>`. Its encryption key is derived from the old token, so Redis still has no plaintext replacement token.

If the just-rotated old token is presented again during that window and the family has not advanced again, IAM decrypts and returns the **same** replacement token. This covers simultaneous browser tabs and lost refresh responses. It does not create another branch in the token family.

## Failure and revocation behavior

| Condition | HTTP result | Server action | Client action |
| --- | --- | --- | --- |
| Missing, blank, unknown, malformed, or expired refresh token | `401`, `REFRESH_TOKEN_INVALID` | Clears both auth cookies. | Treat the session as ended and send the user to sign in. |
| Previously used token presented outside the valid grace case | `401`, `REFRESH_TOKEN_REUSED` | Deletes the current family token, family mapping, user-family mapping, and gateway session; clears both cookies. | Sign in again. |
| Old token presented during its grace window after the family has already rotated again | `409`, `REFRESH_TOKEN_SUPERSEDED` | Leaves the newer cookies untouched. | Retry using the browser's current cookie/session state; do not blindly log out. |
| User no longer exists or cannot sign in | invalid-refresh handling | Revokes the user's session/family. | Sign in again if appropriate. |

Logout calls `AuthService.logout`, which deletes `user:session:<userId>`, revokes the user's current refresh family, and returns expired access and refresh cookies. A password reset also ends the user's session through this same logout path.

## Security and implementation guarantees

- Refresh tokens are high-entropy random values; only their SHA-256 hashes are persisted.
- Rotation, grace evaluation, replay detection, and family revocation are atomic in Redis.
- A replay revokes the entire active family and its gateway session, not merely the presented token.
- The browser cannot read the token cookies through JavaScript because they are HttpOnly.
- The refresh endpoint response deliberately has no token fields in its JSON body.
- The gateway treats `/auth-api/refresh` as public only in the sense that it does not require a valid access JWT; refresh-token validation remains IAM's responsibility.

## Relevant code

- `iam-service/.../controller/AuthController.java` — `/login`, `/logout`, and `/refresh` HTTP endpoints.
- `iam-service/.../service/impl/AuthServiceImpl.java` — authentication and access-JWT renewal.
- `iam-service/.../security/RefreshTokenService.java` — issuance, atomic rotation, grace handling, and revocation.
- `iam-service/.../security/AuthCookieFactory.java` — cookie construction and cookie paths.
- `iam-service/.../exception/GlobalExceptionHandler.java` — refresh-specific error responses and cookie clearing.
- `api-gateway/src/main/resources/application.yml` — routes and public-path configuration.
