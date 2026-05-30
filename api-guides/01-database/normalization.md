# Database Normalization for API Developers

## What It Does

Normalization organizes database tables to eliminate redundant data and ensure correct relationships. It transforms a flat denormalized schema into a structured set of tables where each fact lives in exactly one place.

## Why It Matters

```
Denormalized (repeating groups):
┌─────────────────────────────────────────────────────────┐
│ orders                                                    │
│ id | customer_name | customer_email | item_name | qty   │
│ 1  | John Doe       | john@email.com   | Widget    | 2   │
│ 1  | John Doe       | john@email.com   | Gadget    | 1   │
│ 1  | John Doe       | john@email.com   | Gizmo     | 3   │
└─────────────────────────────────────────────────────────┘
Problems: Update john@email.com → must update 3 rows. 
          Delete last item → customer data lost.

Normalized (proper relations):
┌────────────┐  ┌─────────────────┐  ┌───────────────────┐
│ customers  │  │ orders          │  │ order_items       │
│ id | name  │  │ id | customer_id │  │ id | order_id | item_name | qty │
│ 1  | John  │  │ 1  | 1           │  │ 1  | 1       | Widget    | 2  │
└────────────┘  └─────────────────┘  │ 2  | 1       | Gadget    | 1  │
                                    │ 3  | 1       | Gizmo     | 3  │
                                    └───────────────────────┘
Fix: Update customer email → 1 row. Delete all items → customer intact.
```

## Normal Forms

### 1NF: Atomic Columns, No Repeating Groups

Every column contains a single value. No repeating groups of columns.

```sql
-- Anti-pattern: repeating group in single column
CREATE TABLE bad_orders (
    id SERIAL PRIMARY KEY,
    customer_name VARCHAR(100),
    items VARCHAR(500)  -- 'Widget, Gadget, Gizmo' — not atomic
);

-- Correct: separate row per item
CREATE TABLE order_items (
    id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES orders(id),
    item_name VARCHAR(100),
    quantity INTEGER
);
```

### 2NF: No Partial Dependencies

No column depends on only part of a composite primary key (for tables with composite keys).

```sql
-- Anti-pattern: partial dependency (order_id is PK, but item_name depends on item_id)
CREATE TABLE bad_order_items (
    order_id INTEGER,
    item_id INTEGER,
    item_name VARCHAR(100),     -- depends only on item_id, not the composite PK
    quantity INTEGER,
    PRIMARY KEY (order_id, item_id)
);

-- Correct: split into order_items and items
CREATE TABLE order_items (
    id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES orders(id),
    item_id INTEGER REFERENCES items(id),
    quantity INTEGER
);

CREATE TABLE items (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);
```

### 3NF: No Transitive Dependencies

No column depends on another non-key column.

```sql
-- Anti-pattern: transitive dependency (customer_email depends on customer_id, not directly on order PK)
CREATE TABLE bad_orders (
    id SERIAL PRIMARY KEY,
    customer_id INTEGER,
    customer_name VARCHAR(100),
    customer_email VARCHAR(255),  -- transitive: email → customer_id → order
    order_date DATE
);

-- Correct: customer_email lives in customers table
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(255)
);

CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    customer_id INTEGER REFERENCES customers(id),
    order_date DATE
);
```

## JPA Entity Mapping

Spring Data JPA maps normalized tables to entity classes:

```java
// Entity → customers table (one side of one-to-many)
@Entity
@Table(name = "customers")
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true)
    private String email;

    // One customer → many orders
    @OneToMany(mappedBy = "customer", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Order> orders = new ArrayList<>();

    // Builder, constructors, getters/setters omitted for brevity
}
```

```java
// Entity → orders table
@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "customer_id", nullable = false)
    private Customer customer;

    @Column(name = "order_date", nullable = false)
    private LocalDate orderDate;

    @Column(length = 20)
    private String status;  // PENDING, CONFIRMED, SHIPPED, DELIVERED

    // One order → many order items
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    // Convenience method for bidirectional consistency
    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this);
    }
}
```

```java
// Entity → order_items table (join table)
@Entity
@Table(name = "order_items")
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;

    @Column(name = "item_name", nullable = false)
    private String itemName;

    @Column(nullable = false)
    private Integer quantity;

    @Column(name = "unit_price", precision = 10, scale = 2)
    private BigDecimal unitPrice;
}
```

## Anomaly Examples

### Insert Anomaly

```sql
-- Cannot insert a customer without an order
INSERT INTO bad_orders (customer_name, customer_email, item_name, qty)
VALUES ('Jane', 'jane@email.com', NULL, NULL);
-- Must provide item even when just adding customer info
```

### Update Anomaly

```sql
-- Must update all 3 rows when John changes email
UPDATE bad_orders SET customer_email = 'new@email.com' WHERE id = 1;
-- Miss one row → inconsistent data
```

### Delete Anomaly

```sql
-- Deleting Gizmo order removes John entirely
DELETE FROM bad_orders WHERE item_name = 'Gizmo';
-- Customer data lost
```

Normalized tables eliminate all three:

```sql
-- Insert customer without order
INSERT INTO customers (name, email) VALUES ('Jane', 'jane@email.com');

-- Update once
UPDATE customers SET email = 'new@email.com' WHERE id = 1;

-- Delete orders only
DELETE FROM order_items WHERE order_id = 1;
DELETE FROM orders WHERE id = 1;
```

## Key Insight

> **Normalization is not anti-performance.** A normalized schema with proper indexes almost always outperforms a denormalized schema with redundant data. Denormalization is a deliberate optimization for specific read-heavy scenarios — not a starting point.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Storing JSON blobs in columns | Cannot query individual fields, no indexes | Separate tables, proper columns |
| Duplicate customer data in orders table | Update anomaly, storage waste | Foreign key to customers table |
| Using application code to enforce uniqueness | Race conditions | DB unique constraints |
| Auto-increment PK on every table | No natural key for business rules | Composite keys or unique constraints where meaningful |
| Eager fetching all relationships | N+1 queries, memory bloat | Lazy fetch + join fetch when needed |

## Docs

- [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL Normalization](https://www.postgresql.org/docs/current/tutorial-concepts.html)
- [Spring Data JPA Entity Mapping](https://docs.spring.io/spring-data/jpa/reference/jpa/entity.html)
