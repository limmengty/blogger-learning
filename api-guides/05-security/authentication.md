# Authentication in Spring Boot APIs

## What It Does

Authentication verifies who the client is. Spring Security supports multiple strategies: session cookies for browser clients, JWT Bearer tokens for stateless APIs, and basic auth for simple cases.

## Authentication Architecture

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Spring Security Filter Chain
    participant AU as AuthService
    participant DB as Database

    Note over C,S: POST /api/auth/login
    C->>S: {email, password}
    S->>AU: authenticate(email, password)
    AU->>DB: SELECT * FROM users WHERE email = ?
    DB-->>AU: User {salt, hash}
    AU-->>AU: BCrypt.verify(password, hash)
    AU-->>S: Authentication token
    S-->>C: 200 OK + JWT or Session cookie

    Note over C,S: Subsequent requests
    C->>S: Authorization: Bearer eyJ...
    S->>S: Validate JWT / Check session
    S->>S: Populate SecurityContext
    S-->>C: 200 OK
```

## JWT Authentication

### JWT Structure

```json
// Header
{"alg": "HS256", "typ": "JWT"}

// Payload
{
  "sub": "user-123",
  "email": "john@email.com",
  "roles": ["ROLE_USER"],
  "iat": 1699900000,
  "exp": 1699986400
}
```

### Security Configuration

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthenticationFilter;
    private final RateLimitFilter rateLimitFilter;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthenticationFilter,
                          RateLimitFilter rateLimitFilter) {
        this.jwtAuthenticationFilter = jwtAuthenticationFilter;
        this.rateLimitFilter = rateLimitFilter;
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())  // Disable CSRF for stateless JWT APIs
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            // Rate limit BEFORE authentication — extract client ID from IP/API key only.
            // Do NOT try to read Spring Security context here; it hasn't been populated yet.
            .addFilterBefore(rateLimitFilter, UsernamePasswordAuthenticationFilter.class)
            // JWT filter runs AFTER rate limit — can safely read authentication context
            .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

### JWT Token Generation

```java
@Service
public class JwtService {

    private final SecretKey secretKey;
    private final long expirationMs;

    // SECURE: Inject secret from environment variable or secret manager.
    // NEVER hardcode the secret in source code.
    public JwtService(
            @Value("${security.jwt.secret}") String secretString,
            @Value("${security.jwt.expiration-ms:3600000}") long expirationMs) {
        // In production: load from AWS Secrets Manager, Vault, or K8s secret
        this.secretKey = Keys.hmacShaKeyFor(secretString.getBytes(StandardCharsets.UTF_8));
        this.expirationMs = expirationMs;
    }

    public String generateToken(User user) {
        Instant now = Instant.now();
        Instant expiry = now.plusMillis(expirationMs);

        return Jwts.builder()
            .subject(user.getId().toString())
            .claim("email", user.getEmail())
            .claim("roles", user.getRoles())
            .issuedAt(Date.from(now))
            .expiration(Date.from(expiry))
            .signWith(secretKey, Jwts.SIG.HS256)
            .compact();
    }

    public boolean validateToken(String token) {
        try {
            Jwts.parser().verifyWith(secretKey).build().parseSignedClaims(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }

    public Claims getClaims(String token) {
        return Jwts.parser()
            .verifyWith(secretKey)
            .build()
            .parseSignedClaims(token)
            .getPayload();
    }
}
```

### JWT Authentication Filter

```java
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        String authHeader = request.getHeader("Authorization");

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        String token = authHeader.substring(7);

        if (jwtService.validateToken(token)) {
            Claims claims = jwtService.getClaims(token);
            String userId = claims.getSubject();
            List<String> roles = claims.get("roles", List.class);

            List<GrantedAuthority> authorities = roles.stream()
                .map(role -> (GrantedAuthority) new SimpleGrantedAuthority(role))
                .toList();

            Authentication auth = new JwtAuthenticationToken(
                new UserPrincipal(userId, claims.get("email", String.class)),
                null,  // credentials (token already validated)
                authorities
            );

            SecurityContextHolder.getContext().setAuthentication(auth);
        }

        filterChain.doFilter(request, response);
    }
}
```

### Login Endpoint

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthService authService;

    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(@Valid @RequestBody LoginRequest request) {
        return authService.authenticate(request)
            .map(token -> ResponseEntity.ok(new AuthResponse(token, "Bearer", 3600)))
            .orElseThrow(() -> new AuthenticationFailedException("Invalid credentials"));
    }
}
```

## Session-Based Authentication

```java
@Configuration
@EnableWebSecurity
public class SessionSecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.ignoringRequestMatchers("/api/**"))  // Disable CSRF for API
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginProcessingUrl("/api/auth/login")
                .successHandler((request, response, authentication) -> {
                    response.setStatus(200);
                    response.setContentType("application/json");
                    response.getWriter().write("{\"message\":\"Logged in\"}");
                })
                .failureHandler((request, response, exception) -> {
                    response.setStatus(401);
                    response.setContentType("application/json");
                    response.getWriter().write("{\"error\":\"Invalid credentials\"}");
                })
            )
            .logout(logout -> logout
                .logoutUrl("/api/auth/logout")
                .invalidateHttpSession(true)
                .deleteCookies("JSESSIONID")
            );

        return http.build();
    }
}
```

## Password Hashing with BCrypt

```java
@Service
public class UserService {

    private final PasswordEncoder passwordEncoder;

    public UserService(PasswordEncoder passwordEncoder) {
        this.passwordEncoder = passwordEncoder;
    }

    public User createUser(String email, String rawPassword) {
        // Never log or return the encoded password
        String encoded = passwordEncoder.encode(rawPassword);
        return userRepository.save(new User(email, encoded));
    }

    public boolean checkPassword(User user, String rawPassword) {
        return passwordEncoder.matches(rawPassword, user.getPasswordHash());
    }
}

@Configuration
public class PasswordEncoderConfig {
    @Bean
    public PasswordEncoder passwordEncoder() {
        // Cost factor 12: higher = more secure but slower
        return new BCryptPasswordEncoder(12);
    }
}
```

## Key Insight

> **Use JWT for stateless APIs (mobile, SPAs) and sessions for browser-based apps.** JWTs are self-contained — the server doesn't need to look up the user. Sessions are stored server-side and can be revoked immediately. Neither is universally better.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Storing passwords in plain text | Database breach exposes all passwords | BCrypt with cost factor ≥ 10 |
| JWT without expiration | Token stolen = permanent access | Always set `exp` claim |
| JWT secret in source code | Commits expose secrets | Environment variables / Vault |
| Using MD5/SHA for passwords | Too fast, brute-forceable | BCrypt / Argon2 / scrypt |
| Disabling CSRF without alternative | Browser-based XSS attack possible | Use SameSite cookies or CSRF token |
| Sessions without idle timeout | Abandoned sessions stay active | Set reasonable session timeout |

## Docs

- [Spring Security Architecture](https://spring.io/guides/topicals/spring-security-architecture)
- [Spring Security JWT](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/jwt.html)
- [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [Java Guides: JWT Deep Dive](https://github.com/mengty/mengt.github.io/blob/main/java-guides/spring-security/jwt-deep-dive.md)
