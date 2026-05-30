# Multi-Tenancy Security

## What It Does

Mechanisms for isolating tenant data and enforcing tenant-level access control in multi-tenant applications. Ensures tenants can only access their own data.

## Why It Matters

Multi-tenancy without proper isolation causes data leaks:

```
Problem: Tenant A's data visible to Tenant B
GET /api/customers → Returns all customers from all tenants
                    → Privacy breach, compliance violation

Proper isolation:
GET /api/customers
  → Extract tenant from header/token
  → Filter to just Tenant A's customers
  → Return only Tenant A's data
```

## Tenant Identification

```java
@Service
public class TenantContext {
    private static final ThreadLocal<String> currentTenant =
        new ThreadLocal<>();

    public static void setCurrentTenant(String tenantId) {
        currentTenant.set(tenantId);
    }

    public static String getCurrentTenant() {
        return currentTenant.get();
    }

    public static void clear() {
        currentTenant.remove();
    }
}

@Component
public class TenantFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) {
        String tenantId = request.getHeader("X-Tenant-ID")
            ?? extractFromJwt(request);

        if (tenantId == null) {
            response.setStatus(HttpStatus.BAD_REQUEST);
            response.getWriter().write("Missing tenant context");
            return;
        }

        try {
            TenantContext.setCurrentTenant(tenantId);
            chain.doFilter(request, response);
        } finally {
            TenantContext.clear();
        }
    }
}
```

## Tenant-Aware Queries

```java
public interface TenantAwareRepository<T> {
    default List<T> findAll() {
        return findAll(TenantContext.getCurrentTenant());
    }

    List<T> findAll(String tenantId);

    default Optional<T> findById(UUID id) {
        return findById(id, TenantContext.getCurrentTenant());
    }

    Optional<T> findById(UUID id, String tenantId);
}

@Repository
public class CustomerRepository implements TenantAwareRepository<Customer> {
    private final EntityManager em;

    @Override
    public List<Customer> findAll(String tenantId) {
        return em.createQuery("""
            SELECT c FROM Customer c
            WHERE c.tenantId = :tenantId
            """, Customer.class)
            .setParameter("tenantId", tenantId)
            .getResultList();
    }

    @Override
    public Optional<Customer> findById(UUID id, String tenantId) {
        return em.createQuery("""
            SELECT c FROM Customer c
            WHERE c.id = :id AND c.tenantId = :tenantId
            """, Customer.class)
            .setParameter("id", id)
            .setParameter("tenantId", tenantId)
            .getResultList()
            .stream()
            .findFirst();
    }
}
```

## JPA Tenant Filtering

```java
@Entity
@Table(name = "orders")
@FilterDef(name = "tenant", parameters = @ParamDef(name = "tenantId", type = String.class))
@Filter(name = "tenant", condition = "tenant_id = :tenantId")
public class Order {
    @Id
    private UUID id;

    @Column(name = "tenant_id")
    private String tenantId;

    @Column(name = "customer_id")
    private UUID customerId;
}

@Configuration
public class TenantJpaConfig {
    @Bean
    public EntityManagerFactory entityManagerFactory(...) {
        // Configure tenant filter to be enabled by default
    }
}

@Service
public class TenantAwareService {
    @Transactional
    public void doSomething() {
        Session session = em.unwrap(Session.class);
        session.enableFilter("tenant")
            .setParameter("tenantId", TenantContext.getCurrentTenant());
        // All queries now automatically filtered by tenant
    }
}
```

## Row-Level Security (PostgreSQL)

```sql
-- Row-level security policy
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    tenant_id TEXT NOT NULL,
    customer_id UUID NOT NULL,
    total_amount DECIMAL(19,4) NOT NULL
);

-- Enable RLS
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- Policy: users can only see their tenant's rows
CREATE POLICY tenant_isolation ON orders
    USING (tenant_id = current_setting('app.tenant_id'));
```

```java
@Service
public class RowLevelSecurityService {
    @Transactional
    public void setTenantContext(EntityManager em, String tenantId) {
        Session session = em.unwrap(Session.class);
        session.createNativeQuery(
            "SET app.tenant_id = :tenantId")
            .setParameter("tenantId", tenantId)
            .executeUpdate();
    }
}
```

## Authorization Checks

```java
@Service
public class TenantAuthorizationService {
    private final TenantContext tenantContext;

    public boolean canAccess(UUID resourceId, String resourceTenantId) {
        return tenantContext.getCurrentTenant()
            .equals(resourceTenantId);
    }

    public void verifyAccess(UUID resourceId, String resourceTenantId) {
        if (!canAccess(resourceId, resourceTenantId)) {
            throw new AccessDeniedException(
                "Tenant " + tenantContext.getCurrentTenant() +
                " cannot access resource from tenant " + resourceTenantId);
        }
    }
}

@Service
public class OrderService {
    @PreAuthorize("hasRole('ADMIN') or hasRole('ORDER_VIEWER')")
    public Order getOrder(UUID orderId) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));
        
        // Verify tenant access
        authService.verifyAccess(order.getId(), order.getTenantId());
        
        return order;
    }
}
```

## Key Insight

> **Tenant isolation must be enforced at query time, not just at access time.** A single forgotten filter can expose all tenants' data. Use automated tests that verify tenant isolation, and consider row-level security in the database as a defense-in-depth measure.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Missing tenant filter | Data leakage | Filter on every query |
| Tenant ID in path params | Tampering risk | Extract from authentication |
| No cross-tenant authorization | Tenant A accesses Tenant B | Verify tenant match |
| Tenant context thread leakage | Context in wrong request | Reset in finally block |
| Soft-delete without tenant filter | Deleted data still queryable | Filter by tenant + deleted |
