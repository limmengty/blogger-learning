# Keycloak Integration

## What It Does

Integrating Keycloak as an identity provider for authentication and authorization. Keycloak provides SSO, user federation, and OAuth2/OIDC support out of the box.

## Why It Matters

Building auth from scratch is expensive:

```
Without Keycloak (building auth yourself):
UserService → has password storage, hashing, salting
           → has session management
           → has MFA support
           → has password reset
           → has SSO capability
           → has audit logging

That's 6 months of work you didn't build your product.

With Keycloak:
Keycloak handles all of the above
Your app just validates tokens
Add new identity provider in Keycloak config, not code
```

## Spring Boot Integration

```yaml
# application.yml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://keycloak:8080/realms/myapp
          jwk-set-uri: http://keycloak:8080/realms/myapp/protocol/openid-connect/certs
```

```java
@Configuration
@EnableWebSecurity
public class KeycloakSecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(keycloakRealmRoleConverter())
                )
            )
            .build();
    }

    @Bean
    public JwtAuthenticationConverter keycloakRealmRoleConverter() {
        JwtGrantedAuthoritiesConverter grantedAuthoritiesConverter =
            new JwtGrantedAuthoritiesConverter();
        grantedAuthoritiesConverter
            .setAuthorityPrefix("ROLE_");
        grantedAuthoritiesConverter
            .setAuthoritiesClaimName("realm_access");

        JwtAuthenticationConverter jwtConverter = 
            new JwtAuthenticationConverter();
        jwtConverter.setJwtGrantedAuthoritiesConverter(grantedAuthoritiesConverter);
        return jwtConverter;
    }
}
```

## Keycloak Configuration

```xml
<!-- keycloak.json (import to Keycloak) -->
{
  "realm": "myapp",
  "resource": "myapp-api",
  "bearer-only": true,
  "auth-server-url": "http://keycloak:8080/auth/",
  "ssl-required": "external",
  "credentials": {
    "secret": "${KEYCLOAK_CLIENT_SECRET}"
  }
}
```

## Using Keycloak Admin API

```java
@Service
public class KeycloakAdminClient {
    private final Keycloak keycloak;

    public void createUser(CreateUserRequest request) {
        UserRepresentation user = new UserRepresentation();
        user.setUsername(request.username());
        user.setEmail(request.email());
        user.setFirstName(request.firstName());
        user.setLastName(request.lastName());
        user.setEnabled(true);
        user.setEmailVerified(false);

        String userId = keycloak.realm("myapp")
            .users()
            .create(user);

        // Set temporary password
        CredentialRepresentation credential = new CredentialRepresentation();
        credential.setType(CredentialRepresentation.PASSWORD);
        credential.setValue(request.initialPassword());
        credential.setTemporary(true);

        keycloak.realm("myapp")
            .users()
            .get(userId)
            .resetPassword(credential);
    }

    public void assignRole(String userId, String roleName) {
        RoleRepresentation role = keycloak.realm("myapp")
            .roles()
            .get(roleName)
            .toRepresentation();

        keycloak.realm("myapp")
            .users()
            .get(userId)
            .roles()
            .realmLevel()
            .add(List.of(role));
    }
}
```

## Key Insight

> **Keycloak handles identity so you don't have to.** It provides SSO, MFA, user federation, and OAuth2/OIDC out of the box. Your app just validates JWTs from Keycloak and uses standard Spring Security. This is far cheaper than building auth yourself.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Not using bearer-only | Token theft possible | Use bearer-only for APIs |
| Missing logout handling | Session persists at IdP | Implement back-channel logout |
| Roles in custom claims | Confusion with Keycloak roles | Use standard realm roles |
| No user provisioning | Manual user management | Use SCIM or LDAP federation |
