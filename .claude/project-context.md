# Project Context

## Tech Stack
- Framework: Spring Boot 3.x
- Language: Java 17+ (LTS)
- Database: PostgreSQL with JPA/Hibernate
- Authentication: JWT with OAuth2.0 integration
- Authorization: Spring Security with RBAC
- Build Tool: Maven or Gradle
- Testing: JUnit 5, Mockito, Spring Boot Test
- API Documentation: SpringDoc OpenAPI (Swagger)
- Logging: SLF4J with Logback

## Architecture Patterns
- Layered architecture (Controller -> Service -> Repository -> Entity)
- DTO pattern for API requests/responses (separate from entities)
- Feature-based package structure within layers
- Mapper pattern for Entity-DTO conversions (MapStruct recommended)
- Repository pattern with Spring Data JPA
- JWT-based stateless authentication
- Role-based access control with method-level security
- Global exception handling with @ControllerAdvice

## Project Structure
```
src/main/java/com/example/project/
  config/              # Configuration classes
  controller/          # REST controllers
  service/             # Business logic layer
  repository/          # Data access layer
  model/
    entity/            # JPA entities
    dto/               # Data transfer objects
    enums/             # Enumerations (roles, status)
  security/            # Security components (JWT, filters)
  exception/           # Custom exceptions and handlers
  mapper/              # Entity-DTO mappers
  util/                # Utility classes
  validator/           # Custom validators
```

## Code Conventions
- Use constructor-based dependency injection (final fields with @RequiredArgsConstructor)
- Prefer immutability where possible (final variables, @Builder with toBuilder)
- Use Optional<T> for potentially null returns, never return null collections
- Early returns for guard clauses and validation
- Keep controller methods thin (delegate to services)
- Keep service methods focused (single responsibility)
- Use @Transactional appropriately (readOnly = true for queries)
- Use method references and streams for collection operations
- Avoid nested if statements (extract to separate methods)
- Keep classes under 300 lines (extract if larger)

## Security Best Practices
- Never expose entity IDs in URLs without authorization checks
- Validate resource ownership before operations
- Use @PreAuthorize for method-level security
- Implement proper CORS configuration
- Rate limit authentication endpoints
- Log security-relevant events (login attempts, permission denials)
- Sanitize error messages (don't expose system details)

## Don't Use
- Raw types (always use generics)
- Field injection (@Autowired on fields)
- System.out.println in production code (use logger)
- Hardcoded values (use application.properties/yaml)
- Deprecated Spring Security patterns (WebSecurityConfigurerAdapter)
- @RequestMapping without specific HTTP method annotations
- Catching generic Exception without proper handling
- Returning entities directly from controllers (use DTOs)