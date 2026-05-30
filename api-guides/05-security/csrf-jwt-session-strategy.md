# CSRF, JWT, and Session Security Strategy

## What It Does

CSRF (Cross-Site Request Forgery) is an attack where a malicious site tricks a victim's browser into making authenticated requests to your API. Your strategy depends on whether your API serves browser clients or only programmatic clients.

## Attack Flow

```mermaid
sequenceDiagram
    participant B as Browser (victim)
    participant M as Malicious Site
    participant A as API Server

    Note over B,A: User already logged in with session/JWT
    B->>M: Visits malicious page
    M->>B: <form action="https://api.example.com/api/orders" method="POST">
    M->>B: Hidden fields: {amount: 999, account: attacker}
    Note over B: Auto-submits via JavaScript

    B->>A: POST /api/orders<br/>Cookie: JSESSIONID=abc123
    A-->>B: 201 Created (attacker gets order!)
```

## Strategy 1: Stateless JWT API (No CSRF Needed)

For APIs consumed by mobile apps, SPAs without cookie auth, or programmatic clients:

```java
@Configuration
@EnableWebSecurity
public class JwtSecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            // Disable CSRF: stateless JWT doesn't use cookies
            .csrf(csrf -> csrf.disable())

            // No session management
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthenticationFilter(),
                UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

**JWT is safe from CSRF because:**
- No cookies sent automatically by the browser
- Token must be explicitly placed in `Authorization: Bearer <token>` header
- The malicious site cannot read the token (CORS prevents cross-origin header injection)

## Strategy 2: Session Cookies for Browser Clients

Browser clients using sessions require CSRF protection:

```java
@Configuration
@EnableWebSecurity
public class SessionSecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            // CSRF protection enabled by default for browser clients
            .csrf(csrf -> csrf
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
                .ignoringRequestMatchers("/api/auth/**")  // Login/register endpoints
            )

            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED))

            // SameSite cookie prevents cross-origin request forgery
            .logout(logout -> logout
                .logoutUrl("/api/auth/logout")
                .addLogoutHandler((request, response, auth) -> {
                    response.setHeader("Set-Cookie",
                        "JSESSIONID=; Path=/; HttpOnly; SameSite=Lax; Max-Age=0");
                })
            )

            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .anyRequest().authenticated()
            );

        return http.build();
    }
}
```

### Client-side CSRF Token Handling

```javascript
// Fetch CSRF token from cookie
function getCsrfToken() {
    const match = document.cookie.match(/XSRF-TOKEN=([^;]+)/);
    return match ? match[1] : null;
}

// Make authenticated POST request
async function createOrder(orderData) {
    const response = await fetch('/api/orders', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'X-XSRF-TOKEN': getCsrfToken()  // Send as header
        },
        body: JSON.stringify(orderData)
    });
    return response.json();
}
```

## Decision Matrix

```mermaid
graph TD
    A["API Client Type?"] --> B{"Browser-based<br/>(HTML forms, SPA with cookies)"}
    A --> C{"Mobile App / SPA with JWT"}

    B --> D["CSRF Protection Required"]
    C --> E["No CSRF Protection Needed<br/>JWT in Authorization header"]

    D --> F["SameSite=Strict (recommended)"]
    D --> G["Double Submit Cookie Pattern"]
    D --> H["CSRF Token in custom header"]

    F --> I["Simplest: cookie only sent on same-origin requests"]
    G --> J["Send token in both cookie AND header"]
    H --> K["CSRF token in header, validated server-side"]
```

| Client Type | Auth Method | CSRF Protection |
|---|---|---|
| Browser SPA (cookie auth) | Session cookie | Required — SameSite + CSRF token |
| Native mobile app | JWT Bearer | Not needed |
| SPA with JWT in header | JWT Bearer | Not needed |
| Third-party API consumers | API key / OAuth | Not needed |
| Server-to-server | mTLS / API key | Not needed |

## SameSite Cookies

```java
// In SecurityConfig
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .sessionManagement(session ->
            session.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED))
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .addFilterBefore(sessionAuthenticationFilter(),
            UsernamePasswordAuthenticationFilter.class);

    return http.build();
}

// Custom logout that sets SameSite properly
@Configuration
public class CookieConfig {
    @Bean
    public CookieSerializer cookieSerializer() {
        DefaultCookieSerializer serializer = new DefaultCookieSerializer();
        serializer.setCookieName("JSESSIONID");
        serializer.setCookiePath("/");
        serializer.setUseHttpOnlyCookie(true);
        serializer.setSameSite("Lax");  // Strict recommended for high security
        return serializer;
    }
}
```

## Secure Cookie Settings

```java
// Always set these cookie attributes
public class SecureCookieFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
        HttpServletResponse httpResponse = (HttpServletResponse) response;

        // All cookies should have these
        httpResponse.setHeader("Set-Cookie",
            "JSESSIONID=abc123; Path=/; HttpOnly; SameSite=Lax; Secure; Max-Age=3600");

        chain.doFilter(request, response);
    }
}
```

| Attribute | Purpose |
|---|---|
| HttpOnly | JavaScript cannot read cookie (prevents XSS theft) |
| Secure | Cookie only sent over HTTPS |
| SameSite=Strict | Cookie not sent on cross-origin requests |
| SameSite=Lax | Cookie sent on safe cross-origin GET requests |
| Max-Age | Expiration prevents session fixation |

## Key Insight

> **Choose based on your client: browser with cookies = CSRF protection required; JWT/mobile/API clients = CSRF protection not needed.** The most common mistake is disabling CSRF for JWT APIs while still using cookies somewhere, or adding CSRF to purely programmatic APIs.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Disabling CSRF without verifying client type | Browser clients vulnerable | Only disable for non-cookie clients |
| HttpOnly=true + JavaScript reads token | XSS can steal tokens | Never read auth tokens via JS |
| No Secure flag on cookies | Cookie sent over HTTP | Set Secure=true |
| No SameSite on cookies | CSRF possible without token | Set SameSite=Lax or Strict |
| CSRF token in URL | Token appears in logs, bookmarks | Use header or form field |

## Docs

- [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP REST Security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [MDN SameSite Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite)
- [Spring Security CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
