# Database Denormalization for Read-Heavy APIs

## What It Does

Denormalization intentionally adds redundant data to tables to improve read performance. Instead of joining multiple tables to build an API response, the data is stored pre-joined in a way that matches how the API consumes it.

## Why It Matters

```
Normalized read (3 joins per query):
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   orders    │───→│ order_items │───→│   items     │───→│  categories │
│             │    │             │    │             │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
     ↓                    ↓                   ↓
  JOIN per          JOIN per              JOIN per
  customer         item row              category

Denormalized read (1 table scan):
┌─────────────────────────────────────────────────────────────┐
│ order_summary_view (materialized)                            │
│ order_id | customer_name | item_names | category_names | total│
│ 1        | John Doe     | Widget,Gadget| Electronics         | $149.99 │
└─────────────────────────────────────────────────────────────┘
     ↓
  Single sequential scan or index lookup
```

For a reporting API that serves 10,000 requests/minute, denormalization can reduce query time from 50ms to 2ms.

## When Denormalization Is Justified

1. **Read-heavy workloads** with >90% reads, <10% writes
2. **Reporting/analytics** queries that aggregate across joins
3. **CQRS systems** where separate read models serve specific query patterns
4. **Caching is insufficient** — data changes frequently but queries are even more frequent
5. **Multi-tenant SaaS** where per-customer summary tables reduce cross-tenant joins

Measure first. Denormalization adds write complexity — only do it when you have data proving the bottleneck.

## Materialized Views

PostgreSQL materialized views store query results physically:

```sql
-- Create a materialized view for order summaries
CREATE MATERIALIZED VIEW order_summary AS
SELECT 
    o.id AS order_id,
    o.created_at,
    o.status,
    c.name AS customer_name,
    c.email AS customer_email,
    json_agg(json_build_object(
        'item_name', i.name,
        'quantity', oi.quantity,
        'unit_price', oi.unit_price,
        'category', cat.name
    )) AS line_items,
    SUM(oi.quantity * oi.unit_price) AS total_amount
FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN order_items oi ON o.id = oi.order_id
JOIN items i ON oi.item_id = i.id
JOIN categories cat ON i.category_id = cat.id
GROUP BY o.id, o.created_at, o.status, c.name, c.email;

-- Index the materialized view for fast filtering
CREATE INDEX idx_order_summary_status ON order_summary(status);
CREATE INDEX idx_order_summary_customer ON order_summary(customer_email);

-- Refresh on schedule (not real-time)
REFRESH MATERIALIZED VIEW CONCURRENTLY order_summary;
```

Spring Data JPA usage:

```java
@Repository
public interface OrderSummaryRepository 
    extends JpaRepository<OrderSummary, Long> {

    // Materialized view queried like a regular table
    @Query("SELECT s FROM OrderSummary s WHERE s.status = :status")
    Page<OrderSummary> findByStatus(
        @Param("status") String status,
        Pageable pageable
    );

    @Query("SELECT s FROM OrderSummary s WHERE s.customerEmail = :email")
    List<OrderSummary> findByCustomerEmail(@Param("email") String email);
}
```

## Duplicated Columns for Read Performance

Store frequently-joined data directly on the primary table:

```sql
-- Add denormalized columns to orders
ALTER TABLE orders ADD COLUMN customer_name VARCHAR(100);
ALTER TABLE orders ADD COLUMN customer_email VARCHAR(255);
ALTER TABLE orders ADD COLUMN item_count INTEGER;
ALTER TABLE orders ADD COLUMN total_amount DECIMAL(12,2);
```

Spring JPA entity with denormalized fields:

```java
@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Denormalized: copied from customers table for fast reads
    @Column(name = "customer_name")
    private String customerName;  // Denormalized: no FK, direct string

    @Column(name = "customer_email")
    private String customerEmail;  // Denormalized: enables email-based queries

    @Column(name = "item_count")
    private Integer itemCount;

    @Column(name = "total_amount", precision = 12, scale = 2)
    private BigDecimal totalAmount;

    // Relationships for writes
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "customer_id")
    private Customer customer;

    @OneToMany(mappedBy = "order")
    private List<OrderItem> items = new ArrayList<>();

    // Called before insert/update — sync denormalized fields
    @PrePersist
    @PreUpdate
    public void syncDenormalizedFields() {
        if (customer != null) {
            this.customerName = customer.getName();
            this.customerEmail = customer.getEmail();
        }
        this.itemCount = items.size();
        this.totalAmount = items.stream()
            .map(item -> item.getUnitPrice().multiply(BigDecimal.valueOf(item.getQuantity())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

## Consistency Risks

Denormalized data can become stale:

```
Timeline:
T0: Order placed, denormalized fields populated
T1: Customer renames → orders.customer_name is now stale
T2: REPORT generated → shows old name
T3: Materialized view refreshed → now shows current name
```

Solutions:

1. **Application-level sync** (shown above with `@PrePersist/@PreUpdate`)
2. **Database triggers** — complex, often slower than app-level
3. **Event-driven updates** — update denormalized copies on customer change events
4. **Refresh schedules** — for materialized views, acceptable for non-real-time reports

```java
// Trigger sync when customer data changes
@Service
public class CustomerService {

    private final OrderRepository orderRepository;

    public void updateCustomer(Long customerId, String newName) {
        Customer customer = customerRepository.findById(customerId)
            .orElseThrow(() -> new CustomerNotFoundException(customerId));

        // Sync to denormalized order fields
        List<Order> affectedOrders = orderRepository.findByCustomerId(customerId);
        affectedOrders.forEach(order -> order.setCustomerName(newName));
        orderRepository.saveAll(affectedOrders);

        // Now update the customer record
        customer.setName(newName);
        customerRepository.save(customer);
    }
}
```

## API Response Design Impact

Denormalized storage maps directly to efficient API responses:

```java
// Fast: single query returns the exact shape the API needs
@RestController
public class OrderSummaryController {

    private final OrderSummaryRepository orderSummaryRepository;

    public OrderSummaryController(OrderSummaryRepository orderSummaryRepository) {
        this.orderSummaryRepository = orderSummaryRepository;
    }

    @GetMapping("/api/orders/summary")
    public ResponseEntity<Page<OrderSummaryDto>> getOrderSummaries(
            @RequestParam(defaultValue = "CONFIRMED") String status,
            Pageable pageable) {

        return orderSummaryRepository.findByStatus(status, pageable)
            .map(this::toDto)
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new OrdersNotFoundException());
    }

    private OrderSummaryDto toDto(OrderSummary summary) {
        return new OrderSummaryDto(
            summary.getOrderId(),
            summary.getCustomerName(),
            summary.getCustomerEmail(),
            summary.getLineItems(),  // Already JSON, no transformation
            summary.getTotalAmount()
        );
    }
}
```

## Key Insight

> **Denormalization is a deliberate trade-off: you accept write complexity and potential staleness to gain read performance.** Start normalized. Only denormalize when measurement proves it necessary, and denormalize the specific query pattern, not the entire schema.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Denormalizing everything | Write amplification, consistency nightmares | Normalize by default, denormalize specific hot queries |
| Denormalizing without measurement | Complexity added for no measurable gain | Measure first with slow query log, EXPLAIN ANALYZE |
| No refresh strategy for materialized views | Stale reporting data | Cron job, event-driven refresh, or real-time alternative |
| Storing derived totals without sync | Total mismatch with line items | Trigger or application-level sync on every write |
| JSON blobs for denormalization | Cannot index individual fields | Separate columns or materialized view with proper indexes |

## Docs

- [PostgreSQL Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html)
- [PostgreSQL Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html)
- [Spring Data JPA Repositories](https://docs.spring.io/spring-data/jpa/reference/repositories.html)
