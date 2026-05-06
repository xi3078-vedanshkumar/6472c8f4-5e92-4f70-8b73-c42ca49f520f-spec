# Tasks: Authentication Service (S-AUTH)

- [ ] Define OpenAPI 3.0 spec for all endpoints and schemas listed in the LLD
- [ ] Implement DTO validation schemas for LoginRequest, LoginResponse, ForgotPasswordRequest, ResetPasswordRequest, MeResponse, ErrorResponse, AuditCollectionResponse, LoginSummaryReport
- [ ] Develop controllers: LoginController, PasswordResetController, IntrospectionController, HealthController
- [ ] Develop AuthApplicationService (login, JWT issue, lockout logic, audit log orchestration)
- [ ] Implement LockoutPolicyManager with atomic DB updates (FailedAttempts, AccountLockedUntil)
- [ ] Implement PasswordResetApplicationService (generate/consume hashed tokens, send email)
- [ ] Integrate SessionService for JWT creation/introspection with KMS-based signing/verification
- [ ] Implement UserRepository, ResetTokenRepository, AuditRepository using PostgreSQL with pgBouncer and proper indexing
- [ ] Implement RedisRateLimiter adapter with token-bucket and safe fallback logic
- [ ] Develop EmailClient integration (SendGrid/Mailgun), configure timeouts/retries, mask errors
- [ ] Integrate SecretsAdapter for configuration with reload/rotation logic
- [ ] Add SecurityHeaders and RateLimitMiddleware per endpoint
- [ ] Ensure no logging of secrets/PINs/tokens; structured logs with correlation IDs and PII redaction
- [ ] Instrument service with OpenTelemetry (traces, metrics) and expose Prometheus-compatible /metrics endpoint
- [ ] Implement consistent error handling (ErrorHandler); map all errors to ErrorResponse
- [ ] Write integration tests covering login, lockout, password reset, JWT, audit, rate limiting, and edge cases
- [ ] Document DR/restore, lockout unlock runbooks, and batch archival job for audits
- [ ] Configure CI/CD to include SAST, dependency scanning, and automated security checks
- [ ] Perform load testing on login (500 concurrent), tune bcrypt cost factor
- [ ] Conduct pen-test/security review prior to go-live
- [ ] Validate compliance on audit retention, PII minimization, password handling
- [ ] TODO: Clarify/confirm password policy regex and RBAC roles for /audits, reporting endpoints with security/domain leads
- [ ] TODO: Specify admin/manual unlock runbook for locked accounts (out of scope for self-service Phase 1)

---