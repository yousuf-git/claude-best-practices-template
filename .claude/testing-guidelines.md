# Testing Standards

## Test Structure
- Follow Arrange, Act, Assert (AAA) pattern
- One logical assertion per test method (use assertAll for related assertions)
- Use descriptive test names: `shouldReturnNotFoundWhenUserDoesNotExist()`
- Use @DisplayName for more readable test descriptions
- Group related tests using @Nested classes

## Test Naming Convention
```java
// Pattern: should[ExpectedBehavior]When[StateUnderTest]
@Test
void shouldReturnUserDTOWhenValidIdProvided() { }

@Test
void shouldThrowResourceNotFoundExceptionWhenUserDoesNotExist() { }

@Test
void shouldHashPasswordWhenCreatingNewUser() { }
```

## What to Test

### Must Test
- Business logic and edge cases
- Security validations (authentication, authorization)
- Error handling paths and exception scenarios
- JWT token generation and validation
- Role-based access control logic
- Data validation and constraint violations
- Service layer methods with complex logic
- Custom validators and mappers
- Repository custom queries
- API endpoints with various inputs and security contexts

### Don't Test
- Spring framework internals
- JPA/Hibernate ORM behavior
- Simple getters/setters without logic
- Auto-generated code (Lombok, MapStruct)
- Third-party library internals
- Configuration classes (test via integration tests)
- Trivial constructor assignments

## Test Types

### Unit Tests (70% of tests)
- Test service layer in isolation
- Mock all dependencies
- Fast execution (milliseconds)
- No Spring context required

### Integration Tests (25% of tests)
- Test controller, service, and repository together
- Use @SpringBootTest or @WebMvcTest
- Test security configuration
- Use test database (H2 or Testcontainers)

### End-to-End Tests (5% of tests)
- Test complete API flows
- Include authentication and authorization
- Use actual database container
- Test OAuth2.0 flows if applicable

## Mocking Strategy
- Mock external dependencies (databases, APIs, OAuth2.0 providers)
- Use @Mock and @InjectMocks from Mockito
- Don't mock the class under test
- Use @MockBean for Spring integration tests
- Create test data builders/factories for complex objects
- Mock JWT token creation in tests

## Unit Test Example
```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @Mock
    private RoleRepository roleRepository;
    
    @Mock
    private PasswordEncoder passwordEncoder;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    @DisplayName("Should create user with hashed password and default role")
    void shouldCreateUserWithHashedPasswordAndDefaultRole() {
        // Arrange
        CreateUserRequestDTO request = CreateUserRequestDTO.builder()
                .email("test@example.com")
                .password("plainPassword")
                .build();
        
        Role defaultRole = new Role(1L, RoleType.ROLE_USER);
        User expectedUser = User.builder()
                .id(1L)
                .email(request.getEmail())
                .password("hashedPassword")
                .roles(Set.of(defaultRole))
                .build();
        
        when(userRepository.existsByEmail(request.getEmail())).thenReturn(false);
        when(roleRepository.findByName(RoleType.ROLE_USER)).thenReturn(Optional.of(defaultRole));
        when(passwordEncoder.encode(request.getPassword())).thenReturn("hashedPassword");
        when(userRepository.save(any(User.class))).thenReturn(expectedUser);
        
        // Act
        UserDTO result = userService.createUser(request);
        
        // Assert
        assertAll(
                () -> assertThat(result.getEmail()).isEqualTo(request.getEmail()),
                () -> assertThat(result.getId()).isEqualTo(1L),
                () -> verify(passwordEncoder).encode("plainPassword"),
                () -> verify(userRepository).save(argThat(user -> 
                        !user.getPassword().equals("plainPassword")
                ))
        );
    }
    
    @Test
    @DisplayName("Should throw DuplicateResourceException when email already exists")
    void shouldThrowDuplicateResourceExceptionWhenEmailExists() {
        // Arrange
        CreateUserRequestDTO request = CreateUserRequestDTO.builder()
                .email("existing@example.com")
                .password("password")
                .build();
        
        when(userRepository.existsByEmail(request.getEmail())).thenReturn(true);
        
        // Act & Assert
        assertThrows(DuplicateResourceException.class, 
                () -> userService.createUser(request));
        
        verify(userRepository, never()).save(any(User.class));
    }
}
```

## Integration Test Example
```java
@WebMvcTest(UserController.class)
@Import(SecurityConfig.class)
class UserControllerIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @MockBean
    private JwtTokenProvider jwtTokenProvider;
    
    @Test
    @DisplayName("Should return 201 when admin creates user successfully")
    @WithMockUser(roles = "ADMIN")
    void shouldReturn201WhenAdminCreatesUser() throws Exception {
        // Arrange
        CreateUserRequestDTO request = new CreateUserRequestDTO("new@example.com", "password");
        UserDTO response = UserDTO.builder()
                .id(1L)
                .email(request.getEmail())
                .build();
        
        when(userService.createUser(any(CreateUserRequestDTO.class))).thenReturn(response);
        
        // Act & Assert
        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(new ObjectMapper().writeValueAsString(request)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.success").value(true))
                .andExpect(jsonPath("$.data.email").value(request.getEmail()));
    }
    
    @Test
    @DisplayName("Should return 403 when non-admin tries to create user")
    @WithMockUser(roles = "USER")
    void shouldReturn403WhenNonAdminTriesToCreateUser() throws Exception {
        // Arrange
        CreateUserRequestDTO request = new CreateUserRequestDTO("new@example.com", "password");
        
        // Act & Assert
        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(new ObjectMapper().writeValueAsString(request)))
                .andExpect(status().isForbidden());
        
        verify(userService, never()).createUser(any());
    }
}
```

## Security Testing
```java
@SpringBootTest
@AutoConfigureMockMvc
class SecurityIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    @DisplayName("Should return 401 when accessing protected endpoint without token")
    void shouldReturn401WhenNoTokenProvided() throws Exception {
        mockMvc.perform(get("/api/v1/users/1"))
                .andExpect(status().isUnauthorized());
    }
    
    @Test
    @DisplayName("Should return 403 when user without required role accesses endpoint")
    @WithMockUser(roles = "USER")
    void shouldReturn403WhenInsufficientPermissions() throws Exception {
        mockMvc.perform(delete("/api/v1/users/1"))
                .andExpect(status().isForbidden());
    }
    
    @Test
    @DisplayName("Should accept valid JWT token")
    void shouldAcceptValidJwtToken() throws Exception {
        String validToken = generateValidJwtToken();
        
        mockMvc.perform(get("/api/v1/users/1")
                .header("Authorization", "Bearer " + validToken))
                .andExpect(status().isOk());
    }
}
```

## Test Data Builders
```java
public class UserTestDataBuilder {
    
    public static User.UserBuilder defaultUser() {
        return User.builder()
                .id(1L)
                .email("test@example.com")
                .password("encodedPassword")
                .enabled(true)
                .accountNonLocked(true)
                .roles(Set.of(new Role(1L, RoleType.ROLE_USER)));
    }
    
    public static User userWithRole(RoleType roleType) {
        return defaultUser()
                .roles(Set.of(new Role(1L, roleType)))
                .build();
    }
    
    public static CreateUserRequestDTO createUserRequest() {
        return CreateUserRequestDTO.builder()
                .email("newuser@example.com")
                .password("securePassword123")
                .build();
    }
}
```

## Repository Tests
```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class UserRepositoryTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine");
    
    @Autowired
    private UserRepository userRepository;
    
    @Test
    @DisplayName("Should find user with roles by email")
    void shouldFindUserWithRolesByEmail() {
        // Arrange
        User user = UserTestDataBuilder.defaultUser().build();
        userRepository.save(user);
        
        // Act
        Optional<User> result = userRepository.findByEmailWithRoles(user.getEmail());
        
        // Assert
        assertThat(result).isPresent();
        assertThat(result.get().getRoles()).isNotEmpty();
    }
}
```

## Test Coverage Goals
- Minimum 80% line coverage for service layer
- Minimum 70% line coverage overall
- 100% coverage for security-critical code (authentication, authorization)
- Focus on meaningful tests, not just coverage numbers