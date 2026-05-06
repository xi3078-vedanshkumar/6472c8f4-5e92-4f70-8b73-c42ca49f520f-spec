# Authentication Service — Behavior Contract

## Purpose

Deliver secure, stateless authentication and session management as a horizontally scalable REST service, with robust protection against account compromise, operational observability, and regulatory compliance.

---
### Requirement: Authentication Endpoints

#### Scenario: User Login
**Given** a POST to `/api/v1/auth/login` with valid email/password  
**When** credentials are valid, account not locked, and request within rate limits  
**Then** system SHALL:
- Validate input payload with generic failure on malformed/email not found.
- Atomically check/increment failed login counters.
- Lock user out after 5 failures for 30 minutes (UTC); unlock after window expires.
- Return HTTP 423 if account is locked (with lock duration).
- On success: issue RS256/ES256-signed JWT (30min); reset failed counters.
- Record audit entry (timestamp, IP, outcome) regardless of result.
- Apply per-IP/account rate limits; return HTTP 429 if exceeded.

#### Scenario: Password Reset Request
**Given** a POST to `/api/v1/auth/forgot-password`
**When** any email is supplied
**Then** system SHALL:
- Always return generic 202 response regardless of user existence.
- For valid email: generate/reset one single-use token (15min expiry), store hash only.
- Send password reset email with opaque token link.
- Apply per-IP and per-email soft rate limits.

#### Scenario: Password Reset Confirmation
**Given** a POST to `/api/v1/auth/reset-password` with reset token & new password
**When** token is valid, unexpired, and unused
**Then** system SHALL:
- Atomically consume/invalidate the reset token.
- Validate and update password (bcrypt).
- Reset account lockouts, invalidate prior JWTs.
- Return HTTP 200 on success, 410 Gone for expired/used, 400 on invalid/new password policy fail.

#### Scenario: Token Introspection
**Given** a GET to `/api/v1/auth/me` with valid Bearer JWT  
**Then** system SHALL:
- Verify JWT signature, expiry, and password invalidation claim.
- Return minimal user profile, session, and lockout state.
- Return 401/403 for invalid/expired tokens.

#### Scenario: Audit and Health APIs
- `/api/v1/login-audits`: paginated, filterable, RBAC-guarded retrieval of login attempts (roles: auditor/ops).
- `/api/v1/reports/login-summary`: aggregated auth stats by time bucket.
- `/health` and `/metrics`: Liveness, readiness, Prometheus metrics (metrics endpoint isolated via API key or mTLS).

---

### Technologies and Stack
- Node.js (v20+), Express/Fastify, TypeScript
- PostgreSQL (with pgBouncer)
- Redis (optional for rate limiting)
- KMS/HSM for JWT (RS256/ES256)
- Bcrypt for password hashing
- Zod/Joi for validation
- Pino/winston for logging, OpenTelemetry, Prometheus

---

### Components (Visible from LLD)

- REST Controllers: Login, PasswordReset, Introspection, Health
- Services: AuthApplicationService, PasswordResetApplicationService, SessionService (JWT), LockoutPolicyManager
- Repositories: UserRepository, ResetTokenRepository, AuditRepository
- Integration adapters: EmailClient (SendGrid/Mailgun), KMSAdapter, RedisRateLimiter, SecretsAdapter
- Utilities: PasswordHasher, TokenGenerator, DTO schemas
- Middleware: Validation, SecurityHeaders, RateLimit, ErrorHandler

---

#### APIs and Main Flows

- **POST /api/v1/auth/login**: Input: {email, password}. Output: JWT, expiresIn, user info. Errors: 400, 401, 423, 429.
- **POST /api/v1/auth/forgot-password**: Input: {email}. Output: 202. Errors: 400, 429.
- **POST /api/v1/auth/reset-password**: Input: {token, newPassword}. Output: {status: success}. Errors: 400, 410.
- **GET /api/v1/auth/me**: JWT-protected. Output: {userId, email, roles, lockout, session}. Errors: 401, 403.
- **GET /api/v1/login-audits**: Query: paginated, filterable (role-based). Output: audit records collection.
- **GET /api/v1/login-audits/{id}**: Output: audit record detail.
- **GET /api/v1/reports/login-summary**: Aggregated login/lockout/latency metrics (role-based).
- **GET /api/v1/info**: Service/version details. Open access.
- **GET /health**: Liveness probe.
- **GET /metrics**: Prometheus metrics (secured).

---

#### Data Models (Key Fields)

- **User:** userId (UUID), email (citext), passwordHash (bcrypt), failedAttempts, accountLockedUntil, passwordUpdatedAt
- **LoginAudit:** logId (UUID), userId, email, timestamp, status (success|failure|locked), ip, reason
- **PasswordResetToken:** id, userId, tokenHash, expiresAt, consumedAt
- **LoginRequest:** email, password
- **LoginResponse:** token, expiresIn, tokenType, user
- **ForgotPasswordRequest:** email
- **ResetPasswordRequest:** token, newPassword (password policy)
- **MeResponse:** userId, email, roles, lockout, session
- **AuditCollectionResponse/AuditRecord/LoginSummaryReport/InfoResponse/ErrorResponse**: see ApiSpec

---

#### Interactions with Dependencies

- **PostgreSQL (Users, LoginAudit, PasswordReset):**  
  - Short, indexed transactions.  
  - Atomic lockout and password resets.  
  - Append-only audit (no updates/deletes).

- **Redis (rate limiting):**  
  - Token-bucket per IP/account.  
  - Timeouts and safe fallback logic if unavailable.

- **Email Provider:**  
  - Outbound reset mails (short timeout, retries).  
  - Opaque single-use, 15-min token links only.

- **KMS/HSM:**  
  - JWT signing: RS256/ES256, with kid.  
  - Key never leaves KMS; verify via JWKS.

- **Secrets Manager:**  
  - Fetch DB creds, API keys, config at startup/TTL expiry.  
  - No secret logged.

- **Centralized Logging/SIEM and Observability:**  
  - Structured logs (event, error, security, correlationId).  
  - Metrics: auth success/failures, 429s, p95 latency.

---

#### Key Flows

**Login/Lockout Flow (high-level steps):**
1. Validate input schema.
2. Check current lockout status atomically (User.failedAttempt, AccountLockedUntil).
3. Increment failedAttempt and check for lockout if password invalid.
4. On success, reset counter, issue JWT, audit outcome.
5. On account lock, return HTTP 423 with lock duration.
6. Always append to LoginAudit; never update.
7. Rate-limits enforced at app and edge.

**Password Reset Flow:**
1. POST forgot-password → always 202 (no enumeration).
2. If user exists: create single-use reset token (hash), 15-min expiry.
3. Send reset email (no info leak if delivery fails).
4. POST reset-password with token and new password.
5. Atomically find and consume token; validate and hash new password.
6. Reset failedAttempt, update PasswordUpdatedAt.
7. Invalidate prior JWTs—issuing new ones reflects this state.

**Audit and Metrics:**
- All attempts (success/failure/lockout) appended as immutable audit.
- Expose audit and login KPIs via paginated/report APIs.
- Health and metrics always available for readiness and monitoring.

---

#### Error and Retry Handling

- **400, 401, 403, 410, 423, 429, 500** codes mapped to consistent ErrorResponse schema, never leaking whether an email exists.
- Detailed errors and correlation IDs included in logs for monitoring/root cause.
- Retry/timeout logic for outbound email, Redis, and KMS/HSM integrations.
- Circuit breakers, timeouts, bulkheads for dependencies.

---

_TODO:  
- Confirm/clarify password policy regular expression from product/security review.  
- Confirm explicit RBAC role list for audits/reports; validate JWT claim propagation for user roles.  
- File-level error handling in audit/batch archival jobs; full DR/restore runbook coverage.
_

---