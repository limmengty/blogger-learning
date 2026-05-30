# Unit Testing Spring Boot APIs

## What It Does

Unit tests verify individual components in isolation. @WebMvcTest creates a minimal Spring context with only the web layer (controller + @RestControllerAdvice), mocking all dependencies.

## Test Pyramid

```mermaid
graph TD
    A["Test Pyramid"]
    A --> B["Integration Tests<br/>(10-20%)<br/>Real DB, full context"]
    A --> C["Unit Tests<br/>(70-80%)<br/>Isolated components"]
    A --> D["E2E / Contract Tests<br/>(5-10%)<br/>Full system"]

    B --> E["@SpringBootTest<br/>Testcontainers<br/>@AutoConfigureTestDatabase"]
    C --> F["@WebMvcTest<br/>@MockBean<br/>MockMvc"]
    D --> G["REST Assured<br/>Contract Tests"]
```

## @WebMvcTest - Controller Slice Test

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @MockBean
    private OrderService orderService;

    @MockBean
    private OrderMapper orderMapper;

    @Test
    void getOrder_WhenExists_Returns200() throws Exception {
        UUID orderId = UUID.randomUUID();
        Order order = new Order("john@email.com", "PENDING");
        OrderResponse response = new OrderResponse(orderId, "john@email.com", "PENDING",
            BigDecimal.valueOf(99.99), List.of(), Instant.now());

        when(orderService.findById(orderId)).thenReturn(Optional.of(order));
        when(orderMapper.toResponse(order)).thenReturn(response);

        mockMvc.perform(get("/api/orders/{id}", orderId)
                .contentType(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(orderId.toString()))
            .andExpect(jsonPath("$.customerEmail").value("john@email.com"))
            .andExpect(jsonPath("$.status").value("PENDING"));
    }

    @Test
    void getOrder_WhenNotFound_Returns404() throws Exception {
        UUID orderId = UUID.randomUUID();
        when(orderService.findById(orderId)).thenReturn(Optional.empty());

        mockMvc.perform(get("/api/orders/{id}", orderId))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.code").value("ORDER_NOT_FOUND"));
    }

    @Test
    void createOrder_WithValidRequest_Returns201() throws Exception {
        CreateOrderRequest request = new CreateOrderRequest(
            "john@email.com", List.of(new CreateOrderItemRequest(1L, 2)), "CREDIT_CARD"
        );
        Order order = new Order("john@email.com", "PENDING");
        OrderResponse response = new OrderResponse(UUID.randomUUID(), "john@email.com",
            "PENDING", BigDecimal.valueOf(50.00), List.of(), Instant.now());

        when(orderService.createOrder(any(CreateOrderRequest.class)))
            .thenReturn(Optional.of(order));
        when(orderMapper.toResponse(order)).thenReturn(response);

        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(header().exists("Location"));
    }

    @Test
    void createOrder_WithInvalidEmail_Returns400() throws Exception {
        CreateOrderRequest request = new CreateOrderRequest(
            "not-an-email", List.of(new CreateOrderItemRequest(1L, 2)), "CREDIT_CARD"
        );

        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.code").value("VALIDATION_FAILED"))
            .andExpect(jsonPath("$.details.email").isArray());
    }
}
```

## @Service Unit Tests (Mockito)

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository orderRepository;

    @Mock
    private InventoryService inventoryService;

    @InjectMocks
    private OrderService orderService;

    @Test
    void createOrder_WhenInventoryAvailable_CreatesOrder() {
        CreateOrderRequest request = new CreateOrderRequest(
            "john@email.com",
            List.of(new CreateOrderItemRequest(1L, 2)),
            "CREDIT_CARD"
        );

        when(inventoryService.hasStock(1L, 2)).thenReturn(true);
        when(orderRepository.save(any(Order.class))).thenAnswer(inv -> {
            Order o = inv.getArgument(0);
            o.setId(UUID.randomUUID());
            return o;
        });

        Optional<Order> result = orderService.createOrder(request);

        assertTrue(result.isPresent());
        assertEquals("john@email.com", result.get().getCustomerEmail());
        assertEquals("PENDING", result.get().getStatus());
        verify(orderRepository).save(any(Order.class));
    }

    @Test
    void createOrder_WhenInventoryUnavailable_ThrowsException() {
        CreateOrderRequest request = new CreateOrderRequest(
            "john@email.com",
            List.of(new CreateOrderItemRequest(1L, 2)),
            "CREDIT_CARD"
        );

        when(inventoryService.hasStock(1L, 2)).thenReturn(false);
        when(inventoryService.getAvailable(1L)).thenReturn(1);

        assertThrows(InsufficientInventoryException.class,
            () -> orderService.createOrder(request));

        verify(orderRepository, never()).save(any());
    }

    @Test
    void createOrder_WhenDuplicate_ThrowsConflict() {
        CreateOrderRequest request = new CreateOrderRequest(
            "john@email.com",
            List.of(new CreateOrderItemRequest(1L, 2)),
            "CREDIT_CARD"
        );

        when(orderRepository.findByExternalReference(any())).thenReturn(Optional.of(new Order()));

        assertThrows(DuplicateOrderException.class,
            () -> orderService.createOrder(request));
    }
}
```

## Testing @RestControllerAdvice

For testing exception handlers in isolation, use standalone MockMvc setup.
@WebMvcTest loads the full web layer including controllers, which requires
mocking all controller dependencies — use it only when testing controller +
exception handler together.

```java
// ISOLATED: Test exception handler without controller dependencies
class GlobalExceptionHandlerTest {

    private MockMvc mockMvc;
    private ObjectMapper objectMapper = new ObjectMapper()
        .registerModule(new JavaTimeModule());

    @BeforeEach
    void setup() {
        objectMapper.registerModule(new JavaTimeModule());
        GlobalExceptionHandler handler = new GlobalExceptionHandler();
        mockMvc = MockMvcBuilders.standaloneSetup(new OrderController())
            .setControllerAdvice(handler)  // Attach handler under test
            .build();
    }

    @Test
    void handleOrderNotFound_Returns404WithErrorCode() throws Exception {
        UUID orderId = UUID.randomUUID();

        mockMvc.perform(get("/api/orders/{id}", orderId))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.code").value("ORDER_NOT_FOUND"))
            .andExpect(jsonPath("$.timestamp").exists());
    }

    @Test
    void handleValidation_Returns400WithFieldErrors() throws Exception {
        CreateOrderRequest invalidRequest = new CreateOrderRequest(
            "not-valid-email",
            List.of(),  // Empty items
            "INVALID_PAYMENT"
        );

        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(invalidRequest)))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.code").value("VALIDATION_FAILED"))
            .andExpect(jsonPath("$.details").isMap());
    }
}
```

## Key Insight

> **Test behavior, not implementation.** Mock at the service boundary, not inside services. Tests that test internal method calls break when you refactor. Tests that verify inputs → outputs remain stable across refactoring.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Testing through the full application context | Slow, fragile | Use @WebMvcTest for controllers |
| Asserting on entity fields directly | Ties test to entity structure | Test through DTO responses |
| No assertions (just no-exception) | Doesn't verify behavior | Assert expected outcomes |
| Over-mocking | Tests don't reflect real behavior | Mock only external dependencies |
| Testing private methods | Breaks on refactoring | Test public behavior only |

## Docs

- [Spring Boot Testing](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#features.testing)
- [Spring Test - MockMvc](https://docs.spring.io/spring-framework/reference/testing/spring-test-annotations/autowired-mockmvc.html)
- [Mockito](https://javadoc.io/static/org.mockito/mockito-core/5.0.0/org/mockito/Mockito.html)
