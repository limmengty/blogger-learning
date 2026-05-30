# Spring Security Architecture

## What It Does

Deep dive into how Spring Security's authentication, authorization, and servlet filter chain work together. Understanding this architecture is critical for implementing custom security requirements.

## Why It Matters

Spring Security is complex, and misconfiguration leads to security vulnerabilities:

```java
// Misunderstanding leads to this:
@EnableWebSecurity
public class BadSecurityConfig extends WebSecurityConfigurerAdapter {
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
            .antMatchers("/admin/**").hasRole("ADMIN")  // OK
            .anyRequest().permitAll();  // PROBLEM: /api/orders/** has sensitive data!
    }
}

// Or this:
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) {
    // Forgotten, so Spring Security doesn't activate properly
}
```

Understanding architecture = understanding the filter chain, not just annotations.

## Filter Chain Architecture

```mermaid
flowchart TB
    subgraph FilterChain["Security Filter Chain (Ordered)"]
        R[Request] --> F1[ChannelProcessingFilter<br/>HTTP vs HTTPS]
        F1 --> F2[WebAsyncManagerIntegrationFilter]
        F2 --> F3[SecurityContextPersistenceFilter]
        F3 --> F4[HeaderWriterFilter]
        F4 --> F5[CorsFilter]
        F5 --> F6[CsrfFilter]
        F6 --> F7[LogoutFilter]
        F7 --> F8[RequestCacheAwareFilter]
        F8 --> F9[SecurityContextHolderAwareFilter]
        F9 --> F10[AnonymousAuthenticationFilter]
        F10 --> F11[SessionManagementFilter]
        F11 --> F12[ExceptionTranslationFilter]
        F12 --> F13[FilterSecurityInterceptor<br/>AuthZ decision]
    end

    F13 --> AM[Authentication Manager]
    AM --> AP[Authentication Providers]

    style FilterChain fill:#e3f2fd
```

## Custom Authentication Provider

```java
@Service
public class CustomAuthenticationProvider implements AuthenticationProvider {
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    @Override
    public Authentication authenticate(Authentication authentication)
            throws AuthenticationException {

        String username = authentication.getName();
        String password = authentication.getCredentials().toString();

        User user = userRepository.findByUsername(username)
            .orElseThrow(() -> new BadCredentialsException("Invalid credentials"));

        if (!passwordEncoder.matches(password, user.getPasswordHash())) {
            throw new BadCredentialsException("Invalid credentials");
        }

        if (user.isLocked()) {
            throw new LockedException("Account is locked");
        }

        return new UsernamePasswordAuthenticationToken(
            user.getUsername(),
            user.getPasswordHash(),
            user.getRoles().stream()
                .map(role -> new SimpleGrantedAuthority("ROLE_" + role))
                .toList()
        );
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return UsernamePasswordAuthenticationToken.class.isAssignableFrom(authentication);
    }
}
```

## Custom User Details Service

```java
@Service
public class JpaUserDetailsService implements UserDetailsService {
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    @Override
    @Transactional(readOnly = true)
    

public UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException {

        User user = userRepository.findByUsernameWithRoles(username)
            .orElseThrow(() -> new UsernameNotFoundException(username));

        return new CustomUserDetails(
            user.getId(),
            user.getUsername(),
            user.getPasswordHash(),
            user.isEnabled(),
            user.isAccountNonLocked(),
            user.isCredentialsNonExpired(),
            user.isAccountNonExpired(),
            user.getRoles().stream()
                .map(role -> new SimpleGrantedAuthority("ROLE_" + role.getName()))
                .collect(Collectors.toList())
        );
    }
}
```

## Method Security

```java
@Configuration
@EnableMethodSecurity(
    prePostEnabled = true,
    securedEnabled = true,
    jsr250Enabled = true
)
public class MethodSecurityConfig {
    // Enables @PreAuthorize, @Secured, @RolesAllowed
}

@Service
public class OrderService {
    @PreAuthorize("hasRole('ADMIN') or hasRole('ORDER_VIEWER')")
    public List<Order> getAllOrders() {
        return orderRepository.findAll();
    }

    @PreAuthorize("hasPermission(#order, 'READ')")
    public Order getOrder(Order order) {
        return order;
    }

    @Secured({"ROLE_ADMIN", "ROLE_ORDER_MANAGER"})
    public Order updateOrder(Order order) {
        return orderRepository.save(order);
    }
}
```

## Custom Security Filter

```java
@Component
public class TenantFilter extends OncePerRequestFilter {
    private final TenantContext tenantContext;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        String tenantId = request.getHeader("X-Tenant-ID");

        if (tenantId != null) {
            try {
                tenantContext.setCurrentTenant(UUID.fromString(tenantId));
            } catch (IllegalArgumentException e) {
                response.setStatus(HttpServletResponse.SC_BAD_REQUEST);
                response.getWriter().write("Invalid tenant ID");
                return;
            }
        }

        try {
            filterChain.doFilter(request, response);
        } finally {
            tenantContext.clear();
        }
    }
}

@Configuration
public class SecurityFilterChainConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http,
                        TenantFilter tenantFilter) throws Exception {

        http.addFilterBefore(tenantFilter, ChannelProcessingFilter.class);

        return http.build();
    }
}
```

## OAuth2 Resource Server

```java
@Configuration
@EnableWebSecurity
public class OAuth2ResourceServerConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .authorizeRequests(auth -> auth
                .antMatchers("/actuator/health").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            )
            .build();
    }

    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthorityConverter grantedAuthorityConverter = new JwtGrantedAuthorityConverter();
        grantedAuthorityConverter.setAuthorityPrefix("ROLE_");
        grantedAuthorityConverter.setAuthoritiesClaimName("roles");

        JwtAuthenticationConverter jwtConverter = new JwtAuthenticationConverter();
        jwtConverter.setJwtGrantedAuthoritiesConverter(grantedAuthorityConverter);

        return jwtConverter;
    }
}
```

## Key Insight

> **Spring Security is a servlet filter chain that delegates to AuthenticationManager.** Authentication happens in filters before your controller; authorization happens in FilterSecurityInterceptor. Customization = adding filters or configuring the chain.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Forgetting SecurityFilterChain bean | Default config kicks in | Always define explicit bean |
| Session fixation not protected | Session hijacking risk | Set session fixation protection |
| CSRF disabled globally | CSRF attacks possible | Enable CSRF, use tokens |
|permitAll() for sensitive endpoints | Data exposure | Explicit auth for sensitive paths |
| No method security for service layer | Service layer unprotected | Enable @MethodSecurity |
