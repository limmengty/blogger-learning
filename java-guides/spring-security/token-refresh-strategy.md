# JWT Refresh Strategy

## What It Does

Mechanisms for handling JWT token renewal without forcing users to re-authenticate. Balances security (short-lived access tokens) with usability (long-lived refresh tokens).

## Why It Matters

Short-lived tokens are more secure but frustrating:

```
Short-lived access token (15 min):
User logs in → Token expires after 15 min → User forced to re-authenticate
           → Bad user experience

Long-lived access token (7 days):
User logs in → Token valid for 7 days → Stolen token usable for 7 days
            → Major security risk

Solution: Short-lived access token + long-lived refresh token
         User gets seamless re-auth via refresh without long exposure
```

## Token Architecture

```java
public class TokenPair {
    private final String accessToken;
    private final String refreshToken;
    private final Instant accessTokenExpiry;
    private final Instant refreshTokenExpiry;

    public record RefreshToken(
        String tokenId,       // Stored in DB, used to validate
        String userId,
        Instant issuedAt,
        Instant expiresAt,
        Instant revokedAt,    // Null if not revoked
        String tokenHash      // SHA-256 hash stored in DB
    ) {}
}
```

## Spring Security Implementation

```java
@Service
public class JwtTokenService {
    private final JwtTokenProvider tokenProvider;
    private final RefreshTokenRepository refreshTokenRepository;
    private final UserRepository userRepository;

    @Transactional
    public TokenPair issueTokens(User user) {
        Instant now = Instant.now();

        String accessToken = tokenProvider.createAccessToken(
            user.getId(),
            user.getRoles(),
            now.plus(15, ChronoUnit.MINUTES)
        );

        RefreshToken refreshToken = createRefreshToken(user);

        return new TokenPair(
            accessToken,
            refreshToken.getTokenHash(),
            now.plus(15, ChronoUnit.MINUTES),
            refreshToken.getExpiresAt()
        );
    }

    private RefreshToken createRefreshToken(User user) {
        RefreshToken token = new RefreshToken(
            UUID.randomUUID().toString(),
            user.getId(),
            Instant.now(),
            Instant.now().plus(30, ChronoUnit.DAYS),
            null,
            generateTokenHash()
        );

        refreshTokenRepository.save(token);
        return token;
    }
}
```

## Refresh Token Rotation

```java
@Service
public class RefreshTokenService {
    private final RefreshTokenRepository refreshTokenRepository;
    private final JwtTokenService jwtTokenService;
    private final Clock clock;

    @Transactional
    public TokenPair refreshAccessToken(String refreshTokenValue) {
        String tokenHash = hashToken(refreshTokenValue);

        RefreshToken stored = refreshTokenRepository
            .findByTokenHash(tokenHash)
            .orElseThrow(() -> new InvalidTokenException("Refresh token not found"));

        // Check if token is valid
        if (stored.isRevoked()) {
            // Token was used and revoked (potential theft!)
            // Invalidate all refresh tokens for this user
            refreshTokenRepository.revokeAllForUser(stored.getUserId());
            throw new TokenTheftException("Refresh token reuse detected");
        }

        if (stored.isExpired()) {
            throw new InvalidTokenException("Refresh token expired");
        }

        // Rotate: revoke old, issue new
        refreshTokenRepository.revoke(stored);
        RefreshToken newRefreshToken = createNewRefreshToken(stored.getUserId());

        return jwtTokenService.issueTokenPair(stored.getUserId());
    }
}
```

## Refresh Endpoint

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {
    private final RefreshTokenService refreshTokenService;

    @PostMapping("/refresh")
    public ResponseEntity<TokenResponse> refresh(@RequestBody RefreshRequest request) {
        try {
            TokenPair tokens = refreshTokenService.refreshAccessToken(
                request.refreshToken()
            );

            return ResponseEntity.ok(new TokenResponse(
                tokens.accessToken(),
                tokens.refreshToken(),
                "Bearer",
                tokens.accessTokenExpiry().getEpochSecond()
            ));
        } catch (InvalidTokenException e) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body(new TokenResponse(null, null, null, null));
        }
    }
}

public record RefreshRequest(String refreshToken) {}
```

## Silent Authentication

```java
@Service
public class SilentAuthService {
    private final RefreshTokenRepository refreshTokenRepository;
    private final JwtTokenService jwtTokenService;

    public Optional<String> getValidAccessToken(String Authorization) {
        String accessToken = extractAccessToken(Authorization);

        if (accessToken == null) {
            return Optional.empty();
        }

        if (jwtTokenService.isValid(accessToken)) {
            return Optional.of(accessToken);
        }

        // Access token expired, try refresh
        RefreshToken stored = findRefreshToken(Authorization);
        if (stored != null && !stored.isExpired()) {
            return Optional.of(jwtTokenService.createAccessToken(stored.getUserId()));
        }

        return Optional.empty();
    }

    private RefreshToken findRefreshToken(String authorization) {
        String tokenValue = extractRefreshToken(authorization);
        if (tokenValue == null) {
            return null;
        }
        String hash = hashToken(tokenValue);
        return refreshTokenRepository.findByTokenHash(hash).orElse(null);
    }
}
```

## Key Insight

> **Refresh token rotation is critical for security.** Each refresh obtains a new refresh token, and the old one is invalidated. If an attacker steals a refresh token, they're limited to one use before it's invalid, and the legitimate user gets an alert when their stolen token is used.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No refresh token rotation | Stolen token usable indefinitely | Rotate on each refresh |
| Refresh token in URL | Leaked in server logs | Use request body or header |
| No refresh token storage | Can't revoke tokens | Store hashed tokens in DB |
| Access token too long | Security risk | 15 minutes max |
| No refresh expiry | No forced re-auth | 7-30 days, with inactivity timeout |
