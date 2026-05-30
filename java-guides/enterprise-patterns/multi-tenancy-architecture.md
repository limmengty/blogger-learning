# Multi-Tenancy Architecture

## What It Does

Provides logical isolation of tenant data at the database/schema level, enabling a single application instance to serve multiple customers (tenants) while sharing infrastructure.

## When to Use

- SaaS applications with per-tenant customization
- White-label products serving different brands
- Compliance requiring tenant data isolation
- Multi-tenant B2B platforms

## Why It Matters

Multi-tenancy determines cost efficiency (shared vs dedicated resources) and compliance posture:

```mermaid
flowchart TB
    subgraph RowLevel["Row-Level Isolation<br/>Shared DB, Shared Schema"]
        TB1[(tenant_id, id, name, plan...)]
        T1A[tenant-1: Acme]
        T1B[tenant-2: Globex]
        TB1 --> T1A
        TB1 --> T1B
        Note1["Filtered by tenant_id"]
    end

    subgraph SchemaLevel["Schema Isolation<br/>Shared DB, Separate Schemas"]
        DB[(Database)]
        SCH1[schema: tenant_1]
        SCH2[schema: tenant_2]
        DB --> SCH1
        DB --> SCH2
    end

    subgraph DBLevel["Database Isolation<br/>Dedicated Databases"]
        DB1[(tenant_1<br/>Acme)]
        DB2[(tenant_2<br/>Globex)]
    end

    style RowLevel fill:#fff9c4
    style SchemaLevel fill:#bbdefb
    style DBLevel fill:#c8e6c9
```

## Isolation Models

### 1. Row-Level Isolation (Shared Database, Shared Schema)

```java
@Entity
@Table(name = "orders")
public class Order {
    @Column(name = "tenant_id", nullable = false)
    private UUID tenantId;

    @PrePersist
    public void setTenantContext() {
        if (tenantId == null) {
            tenantId = StoreContext.get().tenantId();
        }
    }
}

public class TenantAwareSpecification {
    public static Specification<Order> withCurrentTenant() {
        UUID tenantId = StoreContext.get().tenantId();
        return (root, query, cb) ->
            tenantId != null ? cb.equal(root.get("tenantId"), tenantId) : null;
    }
}

@Service
public class OrderService {
    public Page<Order> findAll(Pageable pageable) {
        // Automatically filter by tenant
        return orderRepository.findAll(
            TenantAwareSpecification.withCurrentTenant(),
            pageable
        );
    }
}
```

### 2. Schema-Level Isolation (Shared Database, Separate Schemas)

```java
@Configuration
public class TenantRoutingConfig {
    @Bean
    public DataSource dataSource(
            @Value("${spring.datasource.url}") String baseurl,
            TenantContext tenantContext) {

        // Route to tenant-specific schema
        String url = baseurl + "?currentSchema=" + tenantContext.getSchema();
        return DataSourceBuilder.create()
            .url(url)
            .build();
    }
}
```

### 3. Database-Level Isolation (Dedicated Database Per Tenant)

```java
@Configuration
public class TenantDataSourceConfig {
    private final Map<UUID, DataSource> dataSources = new ConcurrentHashMap<>();

    public DataSource getDataSource(UUID tenantId) {
        return dataSources.computeIfAbsent(tenantId, this::createForTenant);
    }

    private DataSource createForTenant(UUID tenantId) {
        String dbName = "tenant_" + tenantId.toString().substring(0, 8);
        return DataSourceBuilder.create()
            .url("jdbc:postgresql://db-primary/" + dbName)
            .username("app")
            .password(password)
            .driverClassName("org.postgresql.Driver")
            .build();
    }
}

// All reads/writes for tenant automatically route to their DB
```

## Decision Matrix

| Model | Cost | Isolation | Complexity | Use When |
|-------|------|-----------|------------|----------|
| Row-level (shared schema) | Lowest | Low | Low | Small tenants, non-sensitive data |
| Schema-level | Low | Medium | Medium | Moderate isolation needs, small-medium tenants |
| Database-level | Highest | High | High | Large tenants, sensitive data, compliance |
| Hybrid | Variable | Variable | High | Mix of small + large tenants |

## Tenant Resolution

```java
// How to determine which tenant a request belongs to

@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class TenantResolutionFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req,
                                    HttpServletResponse res,
                                    FilterChain chain) {
        // Resolve tenant from multiple sources (in priority order)
        UUID tenantId = resolveFromPath(req)        // /api/tenant-A/orders
                .or(() -> resolveFromSubdomain(req)) // acme.myapp.com
                .or(() -> resolveFromHeader(req))     // X-Tenant-ID header
                .or(() -> resolveFromJWT(req))      // jwt.tenant_id claim
                .orElseThrow(() -> new TenantNotFoundException());

        StoreContext.get().setTenantId(tenantId);
        try {
            chain.doFilter(req, res);
        } finally {
            StoreContext.get().setTenantId(null);
        }
    }
}
```

## Query Filtering for Row-Level

```java
// Base repository with automatic tenant filtering
@NoRepositoryBean
public interface TenantAwareRepository<T> extends JpaRepository<T, UUID> {
    default Page<T> findAllTenant(Pageable pageable) {
        return findAll(withCurrentTenant(), pageable);
    }
}

public interface OrderRepository extends TenantAwareRepository<Order> {
    Page<Order> findByStatus(OrderStatus status, Pageable pageable);
}

@Service
public class OrderService {
    @Transactional(readOnly = true)
    public Page<Order> findOrders(OrderSearchRequest req, Pageable pageable) {
        // First apply tenant filter, then add spec for search criteria
        Specification<Order> spec = TenantAwareSpecification.withCurrentTenant()
            .and(hasStatus(req.status()));
        return orderRepository.findAll(spec, pageable);
    }
}
```

## Data Migration Between Isolation Models

### Example: Migrating from Row-Level to Database-Level

```java
@Service
public class TenantMigrationService {
    public void migrateTenantToDedicatedDb(UUID tenantId) {
        // 1. Create target database
        jdbcTemplate.execute("CREATE DATABASE tenant_" + tenantId);

        // 2. Export tenant data from shared schema
        List<Order> tenantOrders = orderRepository.findAll(
            TenantAwareSpecification.withTenant(tenantId));

        // 3. Insert into new DB
        DataSource targetDs = tenantDataSourceConfig.getDataSource(tenantId);
        JdbcTemplate targetJdbc = new JdbcTemplate(targetDs);
        for (Order order : tenantOrders) {
            orderRepository.saveToDataSource(order, targetDs);
        }

        // 4. Update DNS/routing
        routingService.pointTenantToDatabase(tenantId, targetDs);
    }
}
```

## Security Considerations

```java
// Row-level security: always filter queries, even if caller forgets

@Component
public class TenantSecurityInterceptor extends ChannelInterceptorAdapter {
    @Override
    public boolean preReceive(Message<?> msg) {
        // Verify tenant context is set before receiving async messages
        if (StoreContext.get().tenantId() == null) {
            throw new TenantSecurityException("No tenant context for message receipt");
        }
        return true;
    }
}

// Prevent cross-tenant queries via SQL injection
public class TenantQueryGuard {
    public static void verifyTenantAccess(UUID resourceTenantId) {
        UUID currentTenant = StoreContext.get().tenantId();
        if (!resourceTenantId.equals(currentTenant)) {
            throw new AccessDeniedException(
                "Tenant " + currentTenant + " cannot access tenant " + resourceTenantId);
        }
    }
}
```

## Key Insight

> **Start with row-level isolation, upgrade to schema/DB level as tenants grow.** The migration complexity is high — design your entity model (with `tenant_id` on every table) early so upgrades are possible. Even row-level isolation benefits from schema-per-tenant indexing strategies.

## Performance Considerations

| Concern | Row-Level | Schema | Dedicated DB |
|---------|-----------|--------|--------------|
| Index efficiency | Tenant indexes add overhead | Per-schema indexes | Full DB resources |
| Connection pool | Shared → tune carefully | Shared, separate schemas | Per-tenant pools |
| Backup/restore | Single backup, restore per-tenant | Per-schema backup | Per-DB backup |
| Compliance audit | `tenant_id` filter everywhere | Schema isolation | Clean separation |
