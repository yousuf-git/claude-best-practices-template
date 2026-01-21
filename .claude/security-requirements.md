# Security Checklist

## Authentication & Authorization
- Always validate JWT tokens on protected endpoints using Spring Security filters
- Verify token signature, expiration, and issuer claims
- Check user roles and permissions before data access (@PreAuthorize)
- Implement separate access tokens (15-30 min) and refresh tokens (7-30 days)
- Use BCrypt or Argon2 for password hashing (never MD5 or SHA)
- Implement token blacklisting/revocation for logout
- Rate limit authentication endpoints (e.g., 5 attempts per 15 minutes)
- Implement account lockout after failed login attempts
- Use secure session management for OAuth2.0 flows

## JWT Security
- Store JWT secret in environment variables or secure vault (AWS Secrets Manager, Azure Key Vault)
- Use strong signing algorithms (HS256 minimum, RS256 preferred for production)
- Keep JWT payload minimal (user ID, roles, expiration only)
- Never include sensitive data in JWT payload (it's base64, not encrypted)
- Validate JWT on every request (don't cache authentication)
- Set appropriate token expiration times
- Implement token refresh mechanism with refresh token rotation
- Validate "aud" (audience) and "iss" (issuer) claims

## OAuth2.0 Security
- Always validate state parameter to prevent CSRF attacks
- Use PKCE (Proof Key for Code Exchange) for authorization code flow
- Validate redirect URIs against whitelist
- Store OAuth2.0 tokens securely server-side
- Never expose client secrets in frontend code
- Implement proper scope validation
- Use HTTPS for all OAuth2.0 endpoints
- Validate ID tokens from OAuth2.0 providers
- Implement token introspection for resource servers

## RBAC Implementation
- Define roles at application level (ROLE_USER, ROLE_ADMIN, ROLE_MODERATOR)
- Store permissions in database, not hardcoded
- Validate resource ownership before operations (user can only access their own data)
- Implement hierarchical roles if needed
- Use @PreAuthorize("hasRole('ADMIN')") for method-level security
- Use @PreAuthorize("@accessValidator.canAccessResource(#userId, authentication)") for custom checks
- Log all permission-based access denials for audit
- Implement principle of least privilege

## Data Validation
- Validate ALL user input with @Valid and javax.validation annotations
- Use custom validators for complex business rules
- Sanitize input to prevent XSS attacks
- Use parameterized queries (JPA/Hibernate handles this automatically)
- Never trust client-side validation alone (always validate server-side)
- Validate file uploads (type, size, content)
- Implement input length limits
- Validate and sanitize path parameters to prevent path traversal

## API Security
- Implement CORS properly (don't use allowedOrigins = "*" in production)
- Use HTTPS only (HSTS header enabled)
- Implement rate limiting per endpoint and per user
- Set appropriate HTTP security headers (CSP, X-Frame-Options, X-Content-Type-Options)
- Validate Content-Type header on POST/PUT requests
- Implement request size limits
- Use API versioning (/api/v1/)
- Document security requirements in OpenAPI/Swagger

## Sensitive Data
- Never log passwords, tokens, API keys, or PII
- Use @JsonIgnore on sensitive entity fields
- Redact sensitive data in logs (use custom log filters)
- Use environment variables for all secrets (never commit to Git)
- Encrypt sensitive data at rest in database
- Use HTTPS for all data transmission
- Implement proper password reset flow (time-limited tokens)
- Hash security questions answers if used

## Database Security
- Use database user with minimal required privileges
- Enable SQL query logging only in development
- Use connection pooling with proper timeout settings
- Implement soft deletes for sensitive data
- Encrypt database backups
- Use prepared statements (JPA does this by default)
- Validate database constraints (unique, not null, foreign keys)

## Audit & Monitoring
- Log all authentication attempts (success and failure)
- Log authorization failures with user context
- Log all CRUD operations on sensitive entities
- Implement audit trail with @CreatedDate, @CreatedBy, @LastModifiedDate, @LastModifiedBy
- Monitor for suspicious patterns (multiple failed logins, privilege escalation attempts)
- Set up alerts for security events
- Store audit logs securely and immutably
- Comply with data retention policies

## Exception Handling Security
- Never expose stack traces to clients in production
- Use generic error messages for security failures ("Invalid credentials" not "User not found")
- Log detailed errors server-side only
- Don't reveal system information in error responses
- Handle all exceptions gracefully with @ControllerAdvice
- Implement proper error codes for different failure types