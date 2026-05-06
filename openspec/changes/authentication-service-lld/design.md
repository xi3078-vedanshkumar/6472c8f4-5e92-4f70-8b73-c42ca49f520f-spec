# Design: Authentication Service (S-AUTH)

## Technical Approach & Architecture Decisions

- Single stateless Node.js service in a hexagonal architecture.
- REST DSL surface, DTOs for boundaries, strong input/output typing.
- Controllers delegate to application/domain services; pure domain logic behind adapters (DB, Email, KMS, Redis).
- PostgreSQL as primary store, using short, atomic transactions.
- pgBouncer deployed for connection pooling under high concurrency.
- Redis (optional) reinforces distributed rate limiting—fallback to strict edge limits during outage.
- Email provider integration is decoupled for retries/backoff/failover.
- JWTs issued for 30 min (RS256/ES256) with KMS, never persist private keys.
- Observability is built in: structured/PII-redacted logs, OTel instrumentation, Prometheus /metrics endpoint.
- All configs/secrets injected via 12-factor principles and rotated via Secrets Manager/KMS.
- Endpoints and data models strictly mapped to OpenAPI 3 schema; consistent error contract.

## Data Flow

- **Login:** `/api/v1/auth/login` → DTO → Validation → RateLimit → LockoutPolicyManager → AuthService → UserRepo(Bcrypt check/atomic counter) → JWT(KMS) → AuditRepo → Response
- **Password reset (request/confirm):** Same pattern, with reset tokens stored hashed; EmailClient invoked with retries/timeout; token consumed atomically.
- **Audit:** All login actions append to audit log (immutable); batch archivers run as scheduled process for cold storage.
- **Metrics & Health:** /metrics endpoint exposes Prometheus-compatible metrics; spans both successes and failures.

## APIs

- See OpenAPI endpoints in spec file; strictly REST, versioned under /api/v1.
- Secure CORS, HTTPS, JWT-based Bearer auth for protected endpoints.
- Observability and info endpoints not exposed to public (metrics, health guardrails via network/API key).

## File/Component Mapping

- `/controllers/`: AuthController, PasswordResetController, IntrospectionController, HealthController.
- `/services/`: AuthApplicationService, PasswordResetApplicationService, LockoutPolicyManager, SessionService.
- `/repositories/`: UserRepository (atomic-latch/lockout logic), ResetTokenRepository, AuditRepository.
- `/adapters/`: EmailClient, KMSAdapter, RedisRateLimiter, SecretsAdapter.
- `/validation/`: Zod/Joi schemas, middleware chain.
- `/dto/`: Typed request/response objects.
- `/middleware/`: Express/Fastify chains for validation, error, securityheaders, rate limit.
- `/metrics/`: OpenTelemetry traces, Prometheus collector.
- `/config/`: 12-factor (env/config), schema validation at startup.

## Notable Architectural Patterns

- Hexagonal ports/adapters for all external dependencies.
- Consistent error mapping with correlation IDs.
- Atomic lockout and audit ensure race-free, auditable flows.
- Single-use reset tokens as hash-only DB entries, expiring naturally.

## Integration and Interfaces

- External interfaces: PostgreSQL via pgBouncer, Redis (RESP via secure channel), Email Provider (REST), KMS/HSM for JWT signing, Secrets Manager.
- No direct dependency between core logic and integration specifics (testable, mockable).

## Security & Compliance

- No secrets in logs; redaction at logger level.
- JWTs embed last password update to block replay; minimal claim surface.
- TLS enforced everywhere; strong security headers and CORS checks.
- PII minimization: only email (citext), IP in audit; retention policy drives SIEM export/archival.

---