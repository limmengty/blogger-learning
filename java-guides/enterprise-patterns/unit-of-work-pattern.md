# Unit of Work Pattern

## What It Does

Maintains a list of objects affected by a business transaction and coordinates the writing out of changes and the resolution of concurrency problems.

## Why It Matters

Without Unit of Work, each repository call immediately persists changes, making atomic transactions difficult:

```
Without Unit of Work:
orderRepository.save(order);     → immediate INSERT
itemRepository.save(item);       → immediate INSERT
paymentRepository.save(payment); → immediate INSERT
// If payment fails, order and item already committed

With Unit of Work:
work.registerNew(order);
work.registerNew(item);
work.registerNew(payment);
work.commit();  // All happen in one transaction
```

## Implementation

```java
public interface UnitOfWork {
    void registerNew(Entity entity);
    void registerDirty(Entity entity);
    void registerDeleted(Entity entity);
    void registerClean(Entity entity);
    void commit();
    void rollback();
}

public class JpaUnitOfWork implements UnitOfWork {
    private final EntityManager entityManager;
    private final Set<Entity> registered = new HashSet<>();
    private final List<Entity> toInsert = new ArrayList<>();
    private final List<Entity> toUpdate = new ArrayList<>();
    private final List<Entity> toDelete = new ArrayList<>();

    public JpaUnitOfWork(EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    @Override
    public void registerNew(Entity entity) {
        registered.add(entity);
        toInsert.add(entity);
    }

    @Override
    public void registerDirty(Entity entity) {
        if (!registered.contains(entity)) {
            registered.add(entity);
            toUpdate.add(entity);
        }
    }

    @Override
    public void registerDeleted(Entity entity) {
        registered.remove(entity);
        toDelete.add(entity);
    }

    @Override
    public void commit() {
        try {
            entityManager.getTransaction().begin();

            for (Entity entity : toDelete) {
                entityManager.remove(entity);
            }

            for (Entity entity : toUpdate) {
                entityManager.merge(entity);
            }

            for (Entity entity : toInsert) {
                entityManager.persist(entity);
            }

            entityManager.getTransaction().commit();
        } catch (Exception e) {
            entityManager.getTransaction().rollback();
            throw e;
        } finally {
            clear();
        }
    }

    @Override
    public void rollback() {
        entityManager.getTransaction().rollback();
        clear();
    }

    private void clear() {
        registered.clear();
        toInsert.clear();
        toUpdate.clear();
        toDelete.clear();
    }
}
```

## Integration with Repository

```java
public interface OrderRepository {
    void add(Order order, UnitOfWork work);
    void update(Order order, UnitOfWork work);
    void remove(Order order, UnitOfWork work);
    Optional<Order> findById(UUID id);
}

public class JpaOrderRepository implements OrderRepository {
    private final EntityManager entityManager;

    @Override
    public void add(Order order, UnitOfWork work) {
        work.registerNew(order);
    }

    @Override
    public void update(Order order, UnitOfWork work) {
        work.registerDirty(order);
    }

    @Override
    public void remove(Order order, UnitOfWork work) {
        work.registerDeleted(order);
    }
}
```

## Transactional Service Using Unit of Work

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final UnitOfWork unitOfWork;
    private final OrderRepository orderRepository;
    private final InventoryRepository inventoryRepository;
    private final PaymentRepository paymentRepository;

    public void createOrder(CreateOrderRequest request) {
        try {
            Order order = Order.create(request.customerId(), request.items());
            orderRepository.add(order, unitOfWork);

            for (OrderLine line : order.getLines()) {
                InventoryReservation reservation =
                    inventoryService.reserve(line.getProductId(), line.getQuantity());
                inventoryRepository.add(reservation, unitOfWork);
            }

            Payment payment = paymentService.charge(order.getCustomerId(), order.getTotal());
            paymentRepository.add(payment, unitOfWork);

            unitOfWork.commit();
        } catch (Exception e) {
            unitOfWork.rollback();
            throw e;
        }
    }
}
```

## Key Insight

> Unit of Work batches database operations and defers writes until commit. This enables atomic transactions across multiple repositories without each repository directly managing transactions. The transaction boundary is pushed to the application service layer.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Repository manages own transactions | Double-transaction issues | Unit of Work owns transaction |
| Changes visible outside Unit of Work | Dirty reads | Only commit at end |
| Long-lived Unit of Work | Stale data, concurrency issues | Keep short-lived |
| Unit of Work with no clear owner | Who calls commit? | Single service owns Unit of Work |