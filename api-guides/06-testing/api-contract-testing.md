# API Contract Testing

## What It Does

Contract tests verify that the API provider and consumers agree on the request/response structure. Consumer-driven contracts ensure the API doesn't break existing clients, even when the provider evolves.

## Contract Testing vs Integration Testing

```mermaid
graph TD
    subgraph "Integration Test (Provider Side)"
        A["Tests MY API against MY expectations"]
        A --> B["Does my API return what I expect?"]
    end

    subgraph "Contract Test (Consumer-Driven)"
        C["Tests MY API against CONSUMER expectations"]
        C --> D["Does my API return what my CONSUMERS need?"]
    end

    subgraph "Schema Validation"
        E["Does my API conform to the OpenAPI spec?"]
    end
```

## OpenAPI Schema Validation

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

```java
@SpringBootTest
@AutoConfigureMockMvc
class OpenApiContractTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    void orderResponse_MatchesOpenApiSchema() throws Exception {
        // This test validates responses against the OpenAPI spec
        mockMvc.perform(get("/api/orders/{id}", 1L))
            .andDo(result -> {
                // Validate against OpenAPI spec
                OpenAPIV3Validator.validate(
                    new ResourceParseContext(),
                    objectMapper.readTree(result.getResponse().getContentAsString())
                );
            });
    }
}
```

## REST Assured Contract Testing

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class OrderContractTest {

    @LocalServerPort
    private int port;

    @Test
    void createOrder_Returns201WithCorrectSchema() {
        CreateOrderRequest request = new CreateOrderRequest(
            "john@email.com",
            List.of(new CreateOrderItemRequest(1L, 2)),
            "CREDIT_CARD"
        );

        given()
            .baseUri("http://localhost:" + port)
            .contentType(ContentType.JSON)
            .body(request)
        .when()
            .post("/api/orders")
        .then()
            .statusCode(201)
            .header("Location", matchesPattern("/api/orders/[a-f0-9-]+"))
            .body("id", notNullValue())
            .body("customerEmail", equalTo("john@email.com"))
            .body("status", equalTo("PENDING"))
            .body("totalAmount", notNullValue())
            .body("items", hasSize(1))
            .body("createdAt", notNullValue());
    }

    @Test
    void getOrder_NotFound_Returns404WithCorrectSchema() {
        given()
            .baseUri("http://localhost:" + port)
        .when()
            .get("/api/orders/{id}", UUID.randomUUID())
        .then()
            .statusCode(404)
            .body("code", equalTo("ORDER_NOT_FOUND"))
            .body("message", notNullValue())
            .body("timestamp", notNullValue());
    }

    @Test
    void createOrder_ValidationError_Returns400WithFieldErrors() {
        CreateOrderRequest request = new CreateOrderRequest(
            "invalid-email",
            List.of(),  // Empty items
            "UNKNOWN"
        );

        given()
            .baseUri("http://localhost:" + port)
            .contentType(ContentType.JSON)
            .body(request)
        .when()
            .post("/api/orders")
        .then()
            .statusCode(400)
            .body("code", equalTo("VALIDATION_FAILED"))
            .body("details.email", hasItem("Must be a valid email address"))
            .body("details.items", hasItem("At least one item is required"));
    }
}
```

## Consumer-Driven Contracts (Spring Cloud Contract)

### Provider Side (API Publisher)

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {
        // Implementation
    }
}
```

```groovy
// build.gradle
plugins {
    id 'spring-cloud-contract' version '4.0.0'
}

contracts {
    packageWithBaseClasses = 'com.example.orders'
    testFramework = org.springframework.cloud.contract.verifier.config.TestFramework.JUNIT5
}
```

```groovy
// src/test/resources/contracts/OrderContract.groovy
Contract.make {
    description "Creating an order"

    request {
        method POST()
        url '/api/orders'
        headers {
            contentType(applicationJson())
        }
        body(
            customerEmail: $(consumer(regex(email())),
            items: [
                productId: $(consumer(regex('[0-9]+')),
                quantity: $(consumer(regex('[0-9]+'))
            ],
            paymentMethod: $(consumer(regex('CREDIT_CARD|DEBIT_CARD|PAYPAL'))
        )
    }

    response {
        status CREATED()
        headers {
            contentType(applicationJson())
            header('Location', $(producer(regex('/api/orders/[a-f0-9-]+'))))
        }
        body(
            id: $(producer(regex('[a-f0-9-]+')),
            customerEmail: $(producer('john@email.com')),
            status: $(producer('PENDING')),
            totalAmount: $(producer(99.99)),
            createdAt: $(producer(regex('.*')))
        )
    }
}
```

### Generate Tests from Contracts

```bash
./gradlew generateContractTests
```

This generates tests that verify your controller matches the contract. If you change the API and break the contract, the test fails.

## Backward Compatibility Testing

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class BackwardCompatibilityTest {

    @LocalServerPort
    private int port;

    @Test
    void addingNewFields_DoesNotBreakExistingClients() throws Exception {
        // Simulate old client that doesn't know about new fields
        String oldClientResponse = """
            {
                "id": "123",
                "customerEmail": "john@email.com",
                "status": "PENDING",
                "totalAmount": 99.99
            }
            """;

        // New API might add fields — verify old fields still present
        ResponseEntity<String> response = given()
            .baseUri("http://localhost:" + port)
        .when()
            .get("/api/orders/1")
        .then()
            .statusCode(200)
            .extract().response();

        JsonNode json = new ObjectMapper().readTree(response.getBody());

        // Old client expects these exact fields
        assertTrue(json.has("id"));
        assertTrue(json.has("customerEmail"));
        assertTrue(json.has("status"));
        assertTrue(json.has("totalAmount"));

        // New fields are allowed (additive changes are backward-compatible)
        // Removing or renaming fields is NOT backward-compatible
    }
}
```

## Key Insight

> **Contract tests protect both provider and consumer.** The provider knows exactly what clients need. Consumers are protected from provider changes. Use schema validation to ensure the OpenAPI spec matches what your controllers actually return.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| No contract tests | Breaking changes go undetected | Consumer-driven contracts |
| Only testing what you control | Don't test consumer expectations | Contract tests from consumer perspective |
| Adding required fields to responses | Breaks existing clients | New fields must be optional |
| Removing fields without deprecation | Breaks clients relying on them | Deprecate first, remove in next version |
| Not validating OpenAPI spec matches code | Spec and implementation drift | Auto-generate spec from code or validate |

## Docs

- [Spring Cloud Contract](https://spring.io/projects/spring-cloud-contract)
- [REST Assured](https://rest-assured.io/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [GOV.UK API Contract Testing](https://www.gov.uk/guidance/how-to-document-apis)
