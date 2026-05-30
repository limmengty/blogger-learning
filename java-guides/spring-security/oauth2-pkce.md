# OAuth2 PKCE Implementation

## What It Does

Proof Key for Code Exchange (PKCE) secures OAuth2 authorization code flows against authorization code interception attacks. It adds a cryptographic binding between the authorization request and the token exchange.

## Why It Matters

Standard authorization code flow is vulnerable if an attacker intercepts the authorization code:

```
Vulnerable Attack:
1. Attacker initiates auth flow, gets authorization endpoint URL
2. Attacker tricks victim to complete auth (phishing)
3. Victim's browser completes auth, authorization code goes to attacker
4. Attacker exchanges code for tokens (doesn't have client secret, but doesn't need one in public clients)
```

PKCE prevents this by requiring the authorization requester to prove they initiated the request when exchanging the code:

```
With PKCE:
1. Client generates random code_verifier
2. Client hashes → code_challenge (sent to auth server)
3. Auth server stores code_challenge
4. Victim completes auth, authorization code returned
5. ONLY legitimate client has code_verifier to exchange code for tokens
6. Attacker intercepts code but cannot exchange it (doesn't have verifier)
```

## PKCE Flow Implementation

### 1. Client Generates Code Verifier and Challenge

```java
@Service
public class PkceGenerator {
    private static final SecureRandom secureRandom = new SecureRandom();

    public PkceChallenge generatePkceChallenge() {
        String codeVerifier = generateCodeVerifier();
        String codeChallenge = generateCodeChallenge(codeVerifier);

        return new PkceChallenge(codeVerifier, codeChallenge);
    }

    private String generateCodeVerifier() {
        // Generate random string between 43-128 characters
        byte[] randomBytes = new byte[32];
        secureRandom.nextBytes(randomBytes);
        return Base64Url.encode(randomBytes)
            .replace("=", "");  // Remove padding
    }

    private String generateCodeChallenge(String codeVerifier) {
        // SHA-256 hash + base64url encoding (S256 method)
        try {
            MessageDigest digest = MessageDigest.getInstance("SHA-256");
            byte[] hash = digest.digest(codeVerifier.getBytes(StandardCharsets.UTF_8));
            return Base64Url.encode(hash).replace("=", "");
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("SHA-256 not available", e);
        }
    }
}

public record PkceChallenge(String verifier, String challenge) {}
```

### 2. Authorization Request with PKCE

```java
@Service
public class OAuth2AuthorizationClient {
    private final WebClient webClient;
    private final PkceGenerator pkceGenerator;
    private final String clientId;
    private final String redirectUri;

    public String initiateAuthorizationFlow(String state, String codeVerifier) {
        PkceChallenge pkce = pkceGenerator.generatePkceChallenge();

        // Store verifier for later token exchange
        storeAuthorizationData(state, pkce.verifier());

        String authUrl = buildAuthorizationUrl(pkce.challenge(), state);
        return authUrl;
    }

    private String buildAuthorizationUrl(String codeChallenge, String state) {
        return UriComponentsBuilder.fromUriString("https://auth.example.com/authorize")
            .queryParam("response_type", "code")
            .queryParam("client_id", clientId)
            .queryParam("redirect_uri", redirectUri)
            .queryParam("state", state)
            .queryParam("code_challenge", codeChallenge)
            .queryParam("code_challenge_method", "S256")
            .build()
            .toUriString();
    }

    @Cacheable(cacheNames = "auth-state", key = "#state")
    private void storeAuthorizationData(String state, String codeVerifier) {
        // Store in Redis or DB for later verification
    }
}
```

### 3. Token Exchange with Code Verifier

```java
@Service
public class OAuth2TokenExchange {
    private final WebClient webClient;
    private final ObjectMapper objectMapper;

    public OAuth2Tokens exchangeCode(String code, String codeVerifier) {
        MultiValueMap<String, String> params = new LinkedMultiValueMap<>();
        params.add("grant_type", "authorization_code");
        params.add("code", code);
        params.add("redirect_uri", redirectUri);
        params.add("client_id", clientId);
        params.add("code_verifier", codeVerifier);  // PKCE verification

        try {
            String response = webClient.post()
                .uri("https://auth.example.com/token")
                .contentType(MediaType.APPLICATION_FORM_URLENCODED)
                .body(FormBodyInserterFactory.create(params))
                .retrieve()
                .bodyToString();

            return objectMapper.readValue(response, OAuth2Tokens.class);
        } catch (WebClientResponseException e) {
            if (e.getStatusCode() == HttpStatus.BAD_REQUEST) {
                throw new InvalidTokenException("Invalid authorization code or PKCE verification failed");
            }
            throw e;
        }
    }
}
```

## Spring Security OAuth2 with PKCE

### Authorization Server Configuration

```java
@Configuration
@EnableAuthorizationServer
public class AuthorizationServerConfig extends AuthorizationServerConfigurerAdapter {

    @Override
    public void configure(ClientDetailsServiceConfigurer clients) throws Exception {
        clients.inMemory()
            .withClient("mobile-app")
                .authorizedGrantTypes("authorization_code", "refresh_token")
                .scopes("openid", "profile", "email")
                .pkceRequired(true)  // Enforce PKCE for this client
                .autoApprove(false)
                .accessTokenValiditySeconds(3600)
                .refreshTokenValiditySeconds(86400);
    }

    @Override
    public void configure(AuthorizationServerEndpointsConfigurer endpoints) {
        endpoints
            .authenticationManager(authenticationManager)
            .allowedTokenEndpointRequestMethods(HttpMethod.POST);
    }
}
```

### Resource Server / Client Configuration

```java
@Configuration
@EnableOAuth2Client
@EnableOAuth2Sso
public class OAuth2ClientConfig extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeRequests(auth -> auth
                .antMatchers("/login", "/oauth2/**").permitAll()
                .anyRequest().authenticated())
            .oauth2Login(oauth2 -> oauth2
                .authorizationEndpoint(authorization -> authorization
                    .baseUri("/oauth2/authorize")
                    .authorizationRequestRepository(authorizationRequestRepository()))
            .oauth2Client(oauth2 -> oauth2
                .authorizationCodeGrant(grant -> grant
                    .accessTokenRequestRepository(authorizationRequestRepository())
                    .stateRepository(stateRepository())));
    }

    @Bean
    public AuthorizationRequestRepository<OAuth2AuthorizationRequest> authorizationRequestRepository() {
        return new HttpSessionAuthorizationRequestRepository();
    }
}
```

## PKCE in Mobile Apps

### Android Implementation

```kotlin
class OAuth2Client {
    private val codeVerifier = generateCodeVerifier()

    private fun generateCodeVerifier(): String {
        val random = ByteArray(32)
        SecureRandom().nextBytes(random)
        return Base64.encodeToString(random, Base64.NO_WRAP)
            .replace("+", "-")
            .replace("/", "_")
            .replace("=", "")
    }

    private fun generateCodeChallenge(): String {
        val digest = MessageDigest.getInstance("SHA-256")
        val hash = digest.digest(codeVerifier.toByteArray(Charsets.UTF_8))
        return Base64.encodeToString(hash, Base64.NO_WRAP)
            .replace("+", "-")
            .replace("/", "_")
            .replace("=", "")
    }

    suspend fun login(): OAuth2Tokens {
        val authUrl = buildAuthorizationUrl()
        val code = openBrowserAndAwaitCallback(authUrl)

        return exchangeCode(code)
    }

    private suspend fun openBrowserAndAwaitCallback(authUrl: String): String {
        // Open system browser, await callback on custom scheme
        val deferred = CompletableDeferred<String>()

        CustomTabsManager.launchUrl(authUrl) { intent ->
            val code = extractCode(intent.data)
            deferred.complete(code)
        }

        return deferred.await()
    }
}
```

### iOS Implementation

```swift
class OAuth2Client: NSObject {
    private var codeVerifier: String = ""

    func login() async throws -> OAuth2Tokens {
        codeVerifier = generateCodeVerifier()
        let authUrl = buildAuthorizationURL()

        let code = try await withCheckedThrowingContinuation { continuation in
            let session = ASWebAuthenticationSession(
                url: authUrl,
                callbackURLScheme: "myapp"
            ) { callbackURL, error in
                if let error = error {
                    continuation.resume(throwing: error)
                    return
                }
                let code = self.extractCode(from: callbackURL!)
                continuation.resume(returning: code)
            }
            session.presentationContextProvider = self
            session.start()
        }

        return try await exchangeCode(code)
    }

    private func generateCodeVerifier() -> String {
        var bytes = [UInt8](repeating: 0, count: 32)
        _ SecRandomCopyBytes(kSecRandomDefault, bytes.count, &bytes)
        return Data(bytes).base64EncodedString()
            .replacingOccurrences(of: "+", with: "-")
            .replacingOccurrences(of: "/", with: "_")
            .replacingOccurrences(of: "=", with: "")
    }
}
```

## Security Best Practices

### Code Verifier Storage

```java
@Service
public class SecureTokenStorage {
    private final SecureStorage secureStorage;

    public void storeCodeVerifier(String state, String verifier) {
        // CRITICAL: Store verifier securely, not in SharedPreferences on mobile
        // On Android: Use EncryptedSharedPreferences or Android Keystore
        // On iOS: Use Keychain
        secureStorage.write("pkce_" + state, verifier);
    }

    public String retrieveCodeVerifier(String state) {
        return secureStorage.read("pkce_" + state);
    }

    public void deleteCodeVerifier(String state) {
        secureStorage.delete("pkce_" + state);
    }
}
```

### PKCE for Confidential Clients

```java
@Configuration
public class ConfidentialClientConfig {
    @Bean
    public OAuth2AuthorizedClientService authorizedClientService(
            ClientRegistrationRepository registrations) {
        return new InMemoryOAuth2AuthorizedClientService(registrations);
    }

    @Bean
    public OAuth2AuthorizedClientRepository authorizedClientRepository() {
        return new HttpSessionOAuth2AuthorizedClientRepository();
    }
}

@Service
public class ConfidentialPkceClient {
    private final OAuth2AuthorizedClientService clientService;

    public void authorizedFlow() {
        ClientRegistration registration = client.registration();

        OAuth2AuthorizeRequest request = OAuth2AuthorizeRequest.builder()
            .clientRegistration(registration)
            .principal(new Principal() {})
            .build();

        // Spring Security handles PKCE automatically for confidential clients
    }
}
```

## Key Insight

> **PKCE is now table-stakes for all OAuth2 flows, not just public clients.** The overhead is minimal (generate verifier, send challenge) and the security benefit is massive — it prevents authorization code interception from being a viable attack vector. Use S256 challenge method, not plaintext.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Storing verifier in local storage | XSS can steal verifier | Use secure storage (Keychain/Keystore) |
| Reusing verifiers | Weakened security | Generate fresh verifier per auth flow |
| Plaintext challenge method | S256 is base requirement | Always use S256 |
| Missing state validation | CSRF attacks possible | Always use and validate state parameter |
| Not enforcing PKCE on server | Vulnerable clients | Require PKCE for public clients |
