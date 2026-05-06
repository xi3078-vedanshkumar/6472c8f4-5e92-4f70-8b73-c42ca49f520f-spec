# Proposal: Authentication Service — Phase 1

## Purpose and Business Value

The Authentication Service is a stateless, domain-bounded Node.js API that enables secure email/password login, lockout with brute-force protection, JWT-based session management, email-driven password recovery, and immutable login audit logging. This foundational service provides critical security, self-service recovery, and operational readiness needed for all downstream systems. By enforcing strong cryptographic controls, generic error messaging, and append-only auditing, it protects users and the organization against account-takeover, operational downtime, and regulatory/compliance failures.

**Business value:**  
- Accelerates time-to-market with reusable authentication.
- Reduces support and security costs by offering user self-recovery.
- Establishes compliance baselines and scales out as product adoption grows.

## In-Scope vs Out-of-Scope

**In Scope:**  
- Email/password authentication with bcrypt-based hashing.
- Account lockout after 5 failed attempts (30 min auto-unlock).
- Stateless JWT issuance (RS256/ES256, 30 min) via KMS.
- Email password reset (single-use, 15 min tokens).
- Login audit logging and reporting endpoints.
- Distributed rate limiting via Redis and API Gateway.
- Health, readiness, and /metrics endpoints (Prometheus format).
- Secure access via HTTPS, CORS, and OWASP ASVS-aligned headers.

**Out of Scope:**  
- Self-registration, MFA, and external SSO/OIDC (future phases).
- Refresh tokens or sliding sessions (no refresh in Phase 1).
- UI/admin features for unlocking accounts (manual ops only).
- User profile management beyond password resets.

## Key Responsibilities

- Authenticate users and issue JWTs on successful login.
- Enforce brute-force/credential-stuffing protection (lockouts, 429s).
- Handle password reset request/confirmation securely.
- Record all auth events in an immutable audit log.
- Protect API with layered rate limits and generic error responses.
- Integrate with external email, KMS/HSM, Secrets Manager, SIEM/logging, and Redis.
- Expose secure, well-versioned REST APIs.

## Impacted/Depending Systems and Data Stores

### Directly Impacted
- PostgreSQL (Users, PasswordReset, LoginAudit tables)
- Redis (rate limiting/hot counters)
- Email Provider (reset notifications)
- KMS/HSM (JWT signing)
- Centralized Logging/SIEM (audit/event logs)
- Secrets Manager (configuration, secrets)
- API Gateway/Load Balancer (ingress, throttling)
- Observability stack (Prometheus, OTel)

### Downstream
- End Users accessing via Web/Mobile clients
- Operational/admin personas for manual account unlock
- Analytics/reporting pipelines (via audit/reporting APIs)

## Acceptance Criteria

### API Endpoints (see ##ApiSpec)
- POST /api/v1/auth/login
- POST /api/v1/auth/forgot-password
- POST /api/v1/auth/reset-password
- GET /api/v1/auth/me
- GET /api/v1/login-audits (paginated)
- GET /api/v1/login-audits/{id}
- GET /api/v1/reports/login-summary
- GET /health
- GET /metrics

### Key Behavioral Criteria
- Account lockout triggers after 5 failures; unlocks after 30min or manual reset.
- Password reset tokens are single-use and 15min expiry; only token hash is stored.
- JWTs expire within 30 minutes and are invalidated on password change.
- Rate limits enforced (per-IP, per-account); consistent, generic error messaging.
- All login attempts and password events append to audit log.
- Sensitive errors are mapped to generic responses; no account enumeration possible.
- Observability: logs, metrics, and traces emit all auth flows with structured correlation.
- SLA targets: API availability ≥99.9%, p95 login latency <300ms under load, recovery validation before launch.
- All requirements mapped to Feature IDs: F-01, F-02, F-03, F-04, F-05, F-06, F-07

---