# Secrets Management with Vault

## What It Does

Centralized secrets management using HashiCorp Vault. Provides secure storage, dynamic credentials, audit logging, and access control for sensitive data like passwords, API keys, and certificates.

## Why It Matters

Secrets in config files are a disaster:

```
Problem: Secrets in code/config
application.yml → database_password: "my$tr0ngP@ssw0rd"
                 → api_key: "sk_live_abcd1234"
                 → jwt_secret: "your-256-bit-secret"

Problems:
1. Committed to git → exposed in history forever
2. Same password everywhere → one breach exposes all
3. No rotation → stolen credentials remain valid
4. No audit trail → who accessed what, when?
```

Vault solves this:

```
Vault:
1. Secrets centralized, not in code
2. Dynamic credentials (auto-rotated)
3. Access control (least privilege)
4. Audit trail (who accessed what)
5. Secrets encrypted at rest
```

## Spring Boot Integration

```yaml
# application.yml
spring:
  cloud:
    vault:
      host: vault.example.com
      port: 8200
      scheme: https
      authentication: TOKEN
      token: ${VAULT_TOKEN}
      database:
        role: myapp-rw
        backend: database
```

```java
@Configuration
public class VaultConfig {
    @Bean
    public VaultTemplate vaultTemplate(VaultTemplateConfigurer configurer) {
        VaultTemplate vault = new VaultTemplate();
        configurer.configure(vault);
        return vault;
    }
}

@Service
public class SecretService {
    private final VaultTemplate vault;

    public String getDatabasePassword() {
        VaultResponse response = vault.read("database/creds/myapp-rw");
        return response.getData().get("password");
    }

    public String getApiKey(String service) {
        VaultResponse response = vault.read("secret/" + service + "/api-key");
        return response.getData().get("key");
    }
}
```

## Dynamic Credentials

```java
@Service
public class DynamicDbCredentials {
    private final VaultTemplate vault;

    public DbCredentialPair generateCredentials() {
        // Vault dynamically generates PostgreSQL credentials
        VaultResponse response = vault.read("database/creds/myapp-rw");

        return new DbCredentialPair(
            response.getData().get("username"),
            response.getData().get("password"),
            Duration.ofSeconds((long) response.getLeaseDuration())
        );
    }

    // Credentials auto-expire - renew or regenerate
    public void renewCredentials(DbCredentialPair creds) {
        vault.renew(creds.leaseId());
    }
}
```

## Vault Policies

```hcl
# policy.hcl
path "secret/myapp/*" {
  capabilities = ["read", "list"]
}

path "database/creds/myapp-rw" {
  capabilities = ["read"]
}

path "database/roles/myapp-rw" {
  capabilities = ["read"]
}
```

## Key Insight

> **Vault provides centralized, audited, dynamic secrets management.** Your app asks Vault for secrets at startup or runtime rather than storing them in config files. Dynamic credentials auto-rotate, and Vault's audit log tracks all accesses.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Static secrets in env vars | Visible in process list | Use Vault agent sidecar |
| No secret rotation | Long exposure if leaked | Use dynamic credentials |
| Overly broad policies | More exposure than needed | Least-privilege policies |
| No audit logging | No access tracking | Enable Vault audit log |
| Vault token in code | Token exposed | Use Vault agent or k8s service account |
