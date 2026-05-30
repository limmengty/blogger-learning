# Integration Testing Spring Boot APIs

## What It Does

Integration tests verify the full stack: controller → service → repository → real database. Use Testcontainers to run a real PostgreSQL (or your production DB) instead of H2, which can behave differently.

## Why Not H2

```mermaid
graph TD
    subgraph "H2 (In-Memory)"
        A["H2 Differences from Production"]
        A --> B["No array types"]
        A --> C["Different UUID handling"]
        A --> D["Different JSON support"]
        A --> E["Different pagination behavior"]
        A --> F["Different transaction isolation"]
    end

    subgraph "Testcontainers (Real PostgreSQL)"
        G["Identical to Production"]
        G --> H["Same SQL dialect"]
        G --> I["Same data types"]
        G --> J["Same constraints"]
        G --> K["Same behavior"]
    end
```

H2 passes tests but your app fails in production. Testcontainers runs the actual database your app will use.

## Testcontainers Setup

```xml
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <version>1.19.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>1.19.0</version>
    <scope>test</scope>
</dependency>
```

```java
@TestConfiguration
public class TestcontainersConfiguration {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test");

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.datasource.driver-class-name", () -> "org.postgresql.Driver");
        registry.add("spring.jpa.hibernate.ddl-auto", () -> "create-drop");
    }
}
```

## Full Integration Test

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@Import(TestcontainersConfiguration.class)
@Testcontainers
class OrderIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15");

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", () -> "test");
        registry.add("spring.datasource.password", () -> "test");
        registry.add("spring.jpa.hibernate.ddl-auto", () -> "create-drop");
    }

    @Autowired
    private OrderRepository orderRepository;

    @Autowired
    private RestTemplate restTemplate;

    @Autowired
    private ObjectMapper objectMapper;

    private String baseUrl;

    @BeforeEach
    void setup() {
        orderRepository.deleteAll();
        baseUrl = "http://localhost:" + port;
    }

    @Test
    void createAndRetrieveOrder() throws Exception {
        // Create order
        CreateOrderRequest request = new CreateOrderRequest(
            "john@email.com",
            List.of(new CreateOrderItemRequest(1L, 2)),
            "CREDIT_CARD"
        );

        HttpEntity<CreateOrderRequest> entity = new HttpEntity<>(request);

        ResponseEntity<OrderResponse> createResponse = restTemplate.exchange(
            baseUrl + "/api/orders",
            HttpMethod.POST,
            entity,
            OrderResponse.class
        );

        assertEquals(HttpStatus.CREATED, createResponse.getStatusCode());
        assertNotNull(createResponse.getHeaders().getLocation());

        UUID orderId = createResponse.getBody().id();

        // Retrieve order
        ResponseEntity<OrderResponse> getResponse = restTemplate.exchange(
            baseUrl + "/api/orders/" + orderId,
            HttpMethod.GET,
            HttpEntity.EMPTY,
            OrderResponse.class
        );

        assertEquals(HttpStatus.OK, getResponse.getStatusCode());
        assertEquals("john@email.com", getResponse.getBody().customerEmail());
    }

    @Test
    void createOrder_InvalidEmail_Returns400() {
        CreateOrderRequest request = new CreateOrderRequest(
            "not-an-email",
            List.of(new CreateOrderItemRequest(1L, 2)),
            "CREDIT_CARD"
        );

        HttpEntity<CreateOrderRequest> entity = new HttpEntity<>(request);

        ResponseEntity<ErrorResponse> response = restTemplate.exchange(
            baseUrl + "/api/orders",
            HttpMethod.POST,
            entity,
            ErrorResponse.class
        );

        assertEquals(HttpStatus.BAD_REQUEST, response.getStatusCode());
        assertEquals("VALIDATION_FAILED", response.getBody().code());
    }

    @Test
    void getOrder_NotFound_Returns404() {
        ResponseEntity<ErrorResponse> response = restTemplate.exchange(
            baseUrl + "/api/orders/" + UUID.randomUUID(),
            HttpMethod.GET,
            HttpEntity.EMPTY,
            ErrorResponse.class
        );

        assertEquals(HttpStatus.NOT_FOUND, response.getStatusCode());
    }
}
```

## Repository Tests

```java
@DataJpaTest
@Import(TestcontainersConfiguration.class)
@Testcontainers
class OrderRepositoryTest {

    @Autowired
    private OrderRepository orderRepository;

    @Autowired
    private TestEntityManager entityManager;

    @Test
    void findByCustomerEmail_ReturnsMatchingOrders() {
        Order order1 = new Order("john@email.com", "PENDING");
        Order order2 = new Order("jane@email.com", "PENDING");
        entityManager.persist(order1);
        entityManager.persist(order2);
        entityManager.flush();

        List<Order> johnsOrders = orderRepository.findByCustomerEmail("john@email.com");

        assertEquals(1, johnsOrders.size());
        assertEquals("john@email.com", johnsOrders.get(0).getCustomerEmail());
    }

    @Test
    void findByStatusWithPagination_ReturnsCorrectPage() {
        for (int i = 0; i < 25; i++) {
            entityManager.persist(new Order("customer@email.com", "PENDING"));
        }
        entityManager.flush();

        Page<Order> page = orderRepository.findByStatus("PENDING", PageRequest.of(0, 10));

        assertEquals(10, page.getContent().size());
        assertEquals(25, page.getTotalElements());
        assertEquals(3, page.getTotalPages());
        assertTrue(page.hasNext());
        assertFalse(page.hasPrevious());
    }
}
```

## Transaction Rollback in Tests

```java
@SpringBootTest
@Testcontainers
class OrderServiceIntegrationTest {

    @Autowired
    private OrderService orderService;

    @Autowired
    private OrderRepository orderRepository;

    @Test
    @Transactional  // Rolls back after each test
    void createOrder_PersistsToDatabase() {
        CreateOrderRequest request = new CreateOrderRequest(
            "john@email.com",
            List.of(new CreateOrderItemRequest(1L, 2)),
            "CREDIT_CARD"
        );

        orderService.createOrder(request);

        // Verified in same transaction
        assertEquals(1, orderRepository.count());
        assertEquals("john@email.com",
            orderRepository.findAll().get(0).getCustomerEmail());
    }

    // After test: transaction rolls back, database is clean
}
```

## Key Insight

> **Use @DataJpaTest for repository tests (auto-rollback) and @SpringBootTest for full integration tests.** Testcontainers ensures your integration tests run against the same database engine as production, catching dialect-specific issues before deployment.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Using H2 instead of production DB | Different behavior in production | Use Testcontainers |
| No cleanup between tests | Test pollution | @Transactional rollback or @BeforeEach cleanup |
| Testing through MockMvc in @SpringBootTest | Defeats purpose of integration test | Use @WebMvcTest for slices, @SpringBootTest only when needed |
| Hardcoded port in tests | Port conflicts in CI | Use WebEnvironment.RANDOM_PORT |
| Slow tests without parallelism | CI takes too long | Use JUnit parallel execution |

## Docs

- [Testcontainers](https://testcontainers.com/)
- [Spring Boot Testcontainers](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#features.testing.testcontainers)
- [Spring Data JPA Test](https://docs.spring.io/spring-data/jpa/reference/testing.html)
