# JWT Deep Dive

## What It Does

JSON Web Tokens encode claims in a signed, Base64-encoded string. They enable stateless authentication across services without session storage, but require careful handling of expiration, rotation, and claims validation.

## Anatomy of a JWT

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyLTEyMyIsInRlbmFudF9pZCI6InRlbmFudC0xMjMiLCJyb2xlcyI6WyJST0xFX0FETUlOIl0sImlzcyI6ImF1dGgiLCJpYXQiOjE3MDAwMDAwMDAsImV4cCI6MTcwMDAwMDAzMH0.signature
↑────────────header─────────.─payload (claims)────.signature
```

### Header
```json
{
  "alg": "HS256",   ← HMAC-SHA256 (symmetric) or RS256 (asymmetric)
  "typ": "JWT",
  "kid": "key-id-1" ← Optional key ID for rotation
}
```

### Payload (Claims)
```java
public class Claims {
    private String sub;           // Subject (user ID)
    private String iss;           // Issuer
    private long iat;             // Issued At (epoch seconds)
    private long exp;             // Expiration (epoch seconds)
    private long nbf;            // Not Before
    private String jti;           // JWT ID (for revocation/duplication)
    private Map<String, Object> additionalClaims;  // custom claims
}
```

## When to Use JWT

| Use Case | JWT is Good | Use Session Instead |
|----------|------------|---------------------|
| Microservices (stateless auth across API Gateway) | Check Yes | X (req session affinity) |
| Mobile apps | Check Yes | Warning (cookie issues) |
| Third-party API access | Check Yes | X |
| Server-to-server (M2M) | Check Yes | Warning |
|Long-lived sessions (> 24h) | Warning (rotation needed) | Check |
| Sensitive session data | Warning (store hash only) | Check |

## JWT Authentication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Gateway
    participant AU as Auth Server
    participant SVC as Microservice

    C->>AU: POST /login (credentials)
    AU-->>C: Access Token + Refresh Token

    C->>API: GET /api/resource (Bearer token)
    API->>API: Validate JWT signature & claims

    alt Token Valid
        API->>SVC: Forward request + user context
        SVC-->>API: Response
        API-->>C: 200 OK
    else Token Expired
        API-->>C: 401 Unauthorized
        C->>C: Use Refresh Token
        C->>AU: POST /refresh (refresh_token)
        AU-->>C: New Access Token
        C->>API: Retry with new token
    else Token Revoked
        API-->>C: 401 Unauthorized
    end
```

## Spring Boot JWT Implementation

### Configuration

```java
@Configuration
public class SecurityConfig {
    @Bean
    public JwtDecoder jwtDecoder() {
        return NimbusJwtDecoder.withJwkSetUri(
            "https://auth.example.com/.well-known/jwks.json")
            .build();
    }
}
```

### Custom Claims Extraction

```java
@Service
@RequiredArgsConstructor
public class JwtService {
    private final JwtDecoder jwtDecoder;

    public AuthenticationContext extractContext(HttpServletRequest request) {
        String authHeader = request.getHeader(HttpHeaders.AUTHORIZATION);
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            throw new UnauthorizedException("Missing or invalid Authorization header");
        }

        String token = authHeader.substring(7);
        Jwt jwt = jwtDecoder.decode(token);

        String userId = jwt.getSubject();
        String tenantId = jwt.getClaimAsString("tenant_id");
        List<String> roles = jwt.getClaimAsStringList("realm_access.roles");

        return new AuthenticationContext(userId, tenantId, roles);
    }
}
```

### Signing with HMAC (Simpler, for Testing)

```java
@Configuration
public class JwtSigningConfig {
    @Bean
    public JwtEncoder jwtEncoder() {
        // HMAC-SHA256 (symmetric)
        SecretKey secretKey = Keys.hmacShaKeyFor(
            "your-256-bit-secret-key-here-must-be-long-enough".getBytes()
        );
        return new NimbusJwtEncoder(
            new ImmutableSecret(secretKey));
    }
}
```

### Creating Tokens

```java
@Service
@RequiredArgsConstructor
public class TokenService {
    private final JwtEncoder jwtEncoder;
    private final JwtProperties jwtProperties;

    public String createAccessToken(UUID userId, String tenantId, List<String> roles) {
        Instant now = Instant.now();
        Instant expiry = now.plus(jwtProperties.getAccessTokenExpiration());

        return jwtEncoder.encode(JwtEncoderParameters.from(
            JwsHeader.with(JwsHeader.SIGNATURE_ALGORITHM, jwtProperties.getAlgorithm())
                .build(),
            new JwtClaimsSet.Builder()
                .subject(userId.toString())
                .issuer(jwtProperties.getIssuer())
                .issuedAt(now)
                .expiresAt(expiry)
                .claim("tenant_id", tenantId)
                .claim("roles", roles)
                .claim("jti", UUID.randomUUID().toString())
                .build()
        )).getTokenValue();
    }

    public String createRefreshToken(UUID userId) {
        Instant now = Instant.now();
        Instant expiry = now.plus(jwtProperties.getRefreshTokenExpiration());

        return jwtEncoder.encode(JwtEncoderParameters.from(
            JwsHeader.with(JwsHeader.SIGNATURE_ALGORITHM, jwtProperties.getAlgorithm())
                .build(),
            new JwtClaimsSet.Builder()
                .subject(userId.toString())
                .issuer(jwtProperties.getIssuer())
                .issuedAt(now)
                .expiresAt(expiry)
                .claim("type", "refresh")
                .build()
        )).getTokenValue();
    }
}
```

## JWT Validation Checklist

```java
// NEVER skip these validations
public boolean validateToken(String token) {
    try {
        Jwt jwt = jwtDecoder.decode(token);

        // 1. Expiration (exp claim)
        Instant expiry = jwt.getExpiresAt();
        if (expiry != null && Instant.now().isAfter(expiry)) {
            return false; // Token expired
        }

        // 2. Not Before (nbf claim)
        Instant notBefore = jwt.getNotBefore();
        if (notBefore != null && Instant.now().isBefore(notBefore)) {
            return false; // Token not yet valid
        }

        // 3. Issuer (iss claim) — compare against trusted list
        String issuer = jwt.getIssuer();
        if (!trustedIssuers.contains(issuer)) {
            return false; // Untrusted issuer
        }

        // 4. Audience (aud claim) — if your service requires specific audience
        List<String> audience = jwt.getAudience();
        if (!audience.contains(myServiceName)) {
            return false; // Not intended for this service
        }

        // 5. Algorithm — prevent alg:none attacks
        String alg = jwt.getHeader("alg");
        if (!allowedAlgorithms.contains(alg)) {
            return false; // Algorithm not allowed
        }

        return true;
    } catch (JwtException e) {
        return false;
    }
}
```

## Token Rotation Strategy

### Sliding Window Refresh

```java
@Service
@RequiredArgsConstructor
public class TokenRotationService {
    private final JwtEncoder jwtEncoder;
    private final RefreshTokenRepository refreshTokenRepo;

    public TokenRotationResult rotate(String accessToken, String refreshToken) {
        // Validate refresh token first
        Jwt refreshJwt = jwtDecoder.decode(refreshToken);
        UUID userId = UUID.fromString(refreshJwt.getSubject());

        // Check if refresh token has been used/revoked
        String jti = refreshJwt.getClaimAsString("jti");
        if (refreshTokenRepo.isUsed(jti)) {
            // Reuse detected — possible token theft
            refreshTokenRepo.revokeAllForUser(userId);
            throw new SecurityException("Refresh token reuse detected");
        }

        // Mark old refresh token as used
        refreshTokenRepo.markUsed(jti);

        // Generate new tokens
        String newAccessToken = createAccessToken(userId);
        String newRefreshToken = createRefreshToken(userId);

        return new TokenRotationResult(newAccessToken, newRefreshToken);
    }
}
```

### Force Logout (Token Revocation)

```java
@Service
@RequiredArgsConstructor
public class TokenRevocationService {
    private final RedisTemplate<String, Object> redis;

    // Store revoked token JTI with TTL = remaining token lifetime
    public void revoke(UUID userId) {
        // Get user's current token JTI from session/Cache
        String jti = userSessionCache.getJti(userId);
        if (jti != null) {
            Long ttl = calculateRemainingTtl(jti);
            if (ttl > 0) {
                redis.opsForValue().set("revoked:" + jti, userId.toString(), ttl, TimeUnit.SECONDS);
            }
        }
    }

    public boolean isRevoked(String jti) {
        return Boolean.TRUE.equals(redis.hasKey("revoked:" + jti));
    }
}
```

## Key Insight

> **JWT = signed assertion, not encrypted secret.** Anyone with the signature key can read the claims (just Base64 decode). Never put sensitive data (passwords, full PII) in JWT payload without additional encryption.

## JWT vs Opaque Tokens

| Aspect | JWT | Opaque Token |
|--------|-----|--------------|
| Stateless validation | Check (verify signature) | X (must call auth server) |
| Contains claims | Check | X |
| Revocable | X (until expiry) | Check (via token store) |
| Size | Larger (> 1KB) | Small (32-64 bytes) |
| Scalability | High (no shared state) | Medium (Redis dependency) |
| Use when | Services need to validate without calling auth server | Centralized session control needed |

## Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|----------|
| No algorithm validation | `alg: none` attack allows forging | Whitelist allowed algorithms |
| Missing issuer validation | Tokens from any issuer accepted | Compare `iss` against trusted list |
| Large token size | Header bloat, HTTP header limits | Minimize claims, use `kid` instead of full key |
| No revocation | Compromised token usable until expiry | Short expiry + refresh rotation + revocation store |
| Using symmetric key for third-party | Key sharing = security risk | Use RS256 (asymmetric) |
