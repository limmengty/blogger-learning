# mTLS and Certificate-Based Authentication

## What It Does

Mutual TLS authenticates both client and server using X.509 certificates, providing stronger security than password or token-based auth for service-to-service communication.

## Why It Matters

```mermaid
flowchart LR
    subgraph OneWay["One-Way TLS X"]
        B[Browser] -->|HTTPS| S[Server]
        S -->|certificate| B
        Note1["Client verifies server only"]
    end

    subgraph MutualTLS["Mutual TLS Check"]
        A[Service A] <-->|mTLS| B2[Service B]
        A -->|certificate| B2
        B2 -->|certificate| A
        Note2["Both present certificates<br/>Both verify certificates"]
    end

    style OneWay fill:#ffcdd2
    style MutualTLS fill:#c8e6c9
```

## Spring Boot Configuration

```yaml
server:
  port: 8443
  ssl:
    enabled: true
    client-auth: need        # REQUIRED = mTLS, WANT = try if available
    key-store: classpath:keystore.p12
    key-store-password: ${KEYSTORE_PASSWORD}
    key-store-type: PKCS12
    trust-store: classpath:truststore.p12
    trust-store-password: ${TRUSTSTORE_PASSWORD}
    trust-store-type: PKCS12
    enabled-protocols: TLSv1.3
```

## Certificate Generation (for Development)

```bash
# Generate CA
openssl req -x509 -newkey rsa:4096 -keyout ca-key.pem -out ca-cert.pem -days 365 -nodes -subj "/CN=DevCA"

# Generate Service A certificate (signed by CA)
openssl req -newkey rsa:4096 -keyout service-a-key.pem -out service-a.csr -nodes -subj "/CN=service-a"
openssl x509 -req -in service-a.csr -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out service-a-cert.pem -days 365

# Convert to PKCS12 for Java
openssl pkcs12 -export -in service-a-cert.pem -inkey service-a-key.pem -out service-a.p12 -name "service-a"
```

## RestTemplate with mTLS

```java
@Configuration
public class MtlsRestTemplateConfig {

    @Bean
    public RestTemplate mtlsRestTemplate() throws Exception {
        SSLContext sslContext = SSLContexts.custom()
            .loadKeyMaterial(
                ResourceUtils.getFile("classpath:service-a.p12"),
                "password".toCharArray(),
                "password".toCharArray()
            )
            .loadTrustMaterial(
                ResourceUtils.getFile("classpath:truststore.p12"),
                "password".toCharArray()
            )
            .build();

        CloseableHttpClient httpClient = HttpClients.custom()
            .setSSLContext(sslContext)
            .build();

        return new RestTemplateBuilder()
            .httpClient(httpClient)
            .build();
    }
}
```

## WebClient with mTLS

```java
@Configuration
public class MtlsWebClientConfig {

    @Bean
    public WebClient mtlsWebClient() throws Exception {
        SslContext sslContext = ClientTlsConfigBuilder.create()
            .keyManager(ResourceUtils.getFile("classpath:service-a.p12"), "password")
            .trustManager(ResourceUtils.getFile("classpath:truststore.p12"))
            .build();

        HttpClient httpClient = HttpClient.create()
            .secure(sslContext -> sslContext.sslContext(sslContext));

        return WebClient.builder()
            .clientConnector(new ReactorClientHttpConnector(httpClient))
            .build();
    }
}
```

## Certificate-Based Authentication in Spring Security

```java
@Configuration
public class MtlsSecurityConfig {

    @Bean
    public SecurityFilterChain mtlsSecurityFilterChain(HttpSecurity http) throws Exception {
        http
            .ssl(ssl -> ssl
                .clientAuth(ClientAuth.NEED)
                .truststore(new ClassPathResource("truststore.p12"))
                .keyStoreKeyPassword("${KEYSTORE_PASSWORD}"))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/health", "/ready").permitAll()
                .requestMatchers("/api/**").authenticated()
                .anyRequest().denyAll())
            .x509(x509 -> x509
                .subjectPrincipalRegex("CN=(.*?)(?:,|$)")
                .userDetailsService(userDetailsService()));

        return http.build();
    }

    @Bean
    public UserDetailsService userDetailsService() {
        return username -> {
            // Load user from database based on certificate CN
            return User.builder()
                .username(username)
                .password("")
                .authorities(loadAuthorities(username))
                .build();
        };
    }
}
```

## Service Mesh mTLS (Istio)

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: default
spec:
  host: "*.local"
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
```

## Key Insight

> mTLS provides stronger service-to-service authentication than API keys or tokens because certificates can't be leaked through code reviews or logs. Use it for internal services where you control the PKI. For external-facing APIs, OAuth2/JWT is typically preferred.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Self-signed certs in production | Not trusted by default | Use proper CA or Istio SPIFFE |
| Client auth set to WANT in prod | May allow unauthenticated clients | Use NEED |
| Certificates not rotated | Expired certs cause outages | Automate rotation |
| All services share one cert | One compromised = all compromised | Per-service certificates |