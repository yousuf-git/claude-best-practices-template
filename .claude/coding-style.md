# Coding Style Guide

## Java Standards
- Always use explicit types, avoid raw types
- Define explicit return types for all methods
- Use Optional<T> for nullable returns instead of null
- Enable all compiler warnings and address them
- Follow Java naming conventions strictly

## Spring Boot Patterns
- Use constructor-based dependency injection over field injection
- Keep controllers thin, delegate to service layer
- Use DTOs for API requests/responses, separate from entities
- Implement proper exception handling with @ControllerAdvice
- Leverage Spring profiles for environment-specific configurations

## Security and Authentication
- Store JWT secrets in environment variables or secure vaults
- Implement token refresh mechanism for long-lived sessions
- Use @PreAuthorize and @Secured annotations for method-level security
- Validate JWT signatures and expiration on every request
- Implement proper CORS configuration for OAuth2.0 flows
- Use BCrypt or Argon2 for password hashing
- Never log sensitive data (tokens, passwords, PII)

## RBAC Implementation
- Make roles flexible (allow CRUD) and attach permissions to roles (Use a Role-Permission model)
- Use GrantedAuthority for Spring Security integration
- Implement custom UserDetails with role/permission mappings
- Store roles and permissions in database, not hardcoded
- Use hierarchical roles when appropriate (ADMIN inherits USER permissions)
- Implement audit logging for permission-based actions

## JWT and OAuth2.0
- Use separate access tokens (short-lived) and refresh tokens (long-lived)
- Include minimal claims in JWT (user ID, roles, expiration)
- Implement token blacklisting for logout functionality
- Validate OAuth2.0 state parameter to prevent CSRF
- Use PKCE flow for public clients
- Store OAuth2.0 tokens securely, never in localStorage client-side
- Implement proper token introspection for resource servers

## Naming Conventions
- Classes: PascalCase (UserService.java, JwtTokenProvider.java)
- Methods: camelCase (generateAccessToken, validateRoles)
- Interfaces: PascalCase, prefer descriptive names (UserRepository, AuthenticationService)
- Constants: SCREAMING_SNAKE_CASE (MAX_LOGIN_ATTEMPTS, TOKEN_EXPIRY_MINUTES)
- Packages: lowercase with dots (com.example.auth.service)
- Boolean methods: is/has/can prefix (isTokenValid, hasPermission, canAccessResource)
- DTOs: suffix with DTO (UserLoginDTO, TokenResponseDTO)
- Entities: no suffix (User, Role, Permission)

## File Organization
```
src/main/java/com/example/project/
  config/
    SecurityConfig.java
    JwtConfig.java
    OAuth2Config.java
  controller/
    AuthController.java
    UserController.java
  service/
    AuthService.java
    UserService.java
    JwtTokenService.java
  repository/
    UserRepository.java
    RoleRepository.java
  security/
    JwtAuthenticationFilter.java
    JwtTokenProvider.java
    CustomUserDetailsService.java
  model/
    entity/
      User.java
      Role.java
      Permission.java
    dto/
      LoginRequestDTO.java
      TokenResponseDTO.java
    enums/
      RoleType.java
  exception/
    GlobalExceptionHandler.java
    UnauthorizedException.java
```

## Comments
- Explain WHY, not WHAT
- Use JavaDoc for public APIs, include @param and @return tags
- Document security implications in security-related methods
- TODO comments must include issue number and assignee
- Add references to OAuth2.0 RFC sections for complex flows