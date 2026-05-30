# Horizontal Scaling Patterns

## What It Does

Scales an application by adding more instances rather than making a single instance more powerful. Enables handling more traffic by distributing load across multiple processes.

## Why It Matters

```mermaid
flowchart TB
    subgraph Vertical["X Vertical Scaling (Scale Up)"]
        V["┌─────────────────────┐
│    Bigger Box       │
│  More CPU, RAM      │
│                     │
│  [App Instance]     │
│                     │
└─────────────────────┘"]
        NoteV["Limits: Hardware max<br/>Cost: Exponential<br/>Single point of failure"]
    end

    subgraph Horizontal["Check Horizontal Scaling (Scale Out)"]
        A1["App Instance 1"]
        A2["App Instance 2"]
        A3["App Instance 3"]
        LB["Load Balancer"]
        A1 --> LB
        A2 --> LB
        A3 --> LB
        NoteH["Check Linear scaling<br/>Check Fault tolerance<br/>Check Pay as you grow"]
    end

    style Vertical fill:#ffcdd2
    style Horizontal fill:#c8e6c9
```

## Load Balancing Strategies

### Round Robin

```java
@Service
public class RoundRobinLoadBalancer<T> {
    private final List<T> instances;
    private final AtomicInteger counter = new AtomicInteger(0);

    public RoundRobinLoadBalancer(List<T> instances) {
        this.instances = new ArrayList<>(instances);
    }

    public T next() {
        int index = counter.getAndUpdate(i -> (i + 1) % instances.size());
        return instances.get(index);
    }
}
```

### Least Connections

```java
@Service
public class LeastConnectionsLoadBalancer<T> {
    private final Map<T, AtomicInteger> connectionCounts = new ConcurrentHashMap<>();
    private final List<T> instances;

    public LeastConnectionsLoadBalancer(List<T> instances) {
        this.instances = new ArrayList<>(instances);
        instances.forEach(i -> connectionCounts.put(i, new AtomicInteger(0)));
    }

    public T next() {
        return connectionCounts.entrySet().stream()
            .min(Map.Entry.comparingByValue(Comparator.comparingInt(AtomicInteger::get)))
            .map(Map.Entry::getKey)
            .orElseThrow();
    }

    public void release(T instance) {
        connectionCounts.get(instance).decrementAndGet();
    }

    public void acquire(T instance) {
        connectionCounts.get(instance).incrementAndGet();
    }
}
```

## Session Affinity

```yaml
# Kubernetes Service with session affinity
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  sessionAffinity: ClientIP  # Or: None, Cookie
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800  # 3 hours
```

### Sticky Sessions Implementation

```java
@Configuration
public class SessionAffinityConfig {

    @Bean
    public CookieSerializer sessionCookieSerializer() {
        DefaultCookieSerializer serializer = new DefaultCookieSerializer();
        serializer.setCookieName("ROUTE_ID");
        serializer.setCookieMaxAge(3600);
        serializer.setUseHttpOnlyCookie(true);
        serializer.setSameSite("Lax");
        return serializer;
    }
}
```

## Stateful vs Stateless

```java
// STATELESS — safe to scale horizontally
@Service
public class OrderService {
    // No instance state
    // All data in DB/cache
    // Safe to load balance

    public OrderDTO getOrder(UUID orderId) {
        return orderRepository.findById(orderId)
            .map(this::toDTO)
            .orElseThrow();
    }
}

// STATEFUL — problematic for horizontal scaling
@Service
public class ProblematicService {
    private final Map<UUID, SomeState> inMemoryState = new ConcurrentHashMap<>();

    // Problem: state not shared across instances
    public SomeState getState(UUID id) {
        return inMemoryState.get(id);
    }
}
```

## Database Scaling Patterns

### Read Replica Routing

```java
@Configuration
public class ReadReplicaRoutingConfig {

    @Bean
    @Primary
    public DataSource dataSource(
            @Qualifier("primary") DataSource primary,
            @Qualifier("replica") DataSource replica) {

        return new AbstractRoutingDataSource() {{
            setTargetDataSources(Map.of(
                READ, replica,
                WRITE, primary
            ));
            setDefaultTargetDataSource(WRITE);
            setLenientFallback(false);
        }};
    }
}

public enum DataSourceType {
    READ, WRITE
}

@Repository
public class OrderRepository {

    @Transactional(readOnly = true)  // Routes to replica
    public Optional<Order> findById(UUID id) {
        return jdbcTemplate.queryForObject(
            "SELECT * FROM orders WHERE id = ?", id
        );
    }

    @Transactional  // Routes to primary
    public Order save(Order order) {
        // write operation
    }
}
```

## Scaling Challenges

| Challenge | Problem | Solution |
|-----------|---------|----------|
| Shared state | Sessions don't work across instances | Redis for sessions, DB for persistent state |
| Local cache invalidation | Cache only valid on one instance | Distributed cache (Redis), avoid local caches |
| Connection pool saturation | Each instance opens connections | Pool sizing + DB connection limit aware |
| Deployment coordination | Rolling updates need careful sequencing | UseDeployment strategies |
| Distributed tracing | One request spans multiple instances | Correlation IDs, proper trace context |

## Key Insight

> Horizontal scaling works best when services are stateless. If you need state, externalize it to Redis, database, or distributed cache. Stateless services can scale independently, deploy independently, and fail independently.

## Auto-Scaling

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "1000"
```