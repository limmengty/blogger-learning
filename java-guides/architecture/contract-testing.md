# Contract Testing

## What It Does

Tests that verify API compatibility between services without requiring full integration environments. Consumer-driven contracts ensure providers don't break existing consumers.

## Why It Matters

Integration tests catch breakages too late:

```mermaid
flowchart TB
    subgraph Without["X Without Contract Testing"]
        DEV[Dev] --> IT[Integration Tests]
        IT -->|pass| DEPLOY[Deploy]
        DEPLOY -->|Consumer A uses v1| BREAK[Consumer A breaks<br/>in production]
    end

    subgraph With["Check With Contract Testing"]
        CA[Consumer A defines contract]
        CA --> P[Provider verifies contract]
        P -->|pass| CI[Breaks in CI<br/>not in production]
    end

    Without --> With

    style Without fill:#ffcdd2
    style With fill:#c8e6c9
```

## Consumer-Driven Contracts with Pact

### Consumer Test

```java
@SpringBootTest
@PactTest(consumer = "order-service")
public class OrderServiceConsumerPactTest {
    @ PactFor(consumer = "order-service", provider = "customer-service")
    public RequestResponsePact createFragment(PactDslWithProvider builder) {
        return builder
            .uponReceiving("a request for customer")
                .path("/api/customers/123")
                .method("GET")
                .headers(acceptHeader())
            .willRespondWith()
                .status(200)
                .body(newJsonBody(body -> {
                    body.stringValue("id", "123");
                    body.stringValue("name", "John Doe");
                    body.stringValue("email", "john@example.com");
                }).build())
            .toPact();
    }

    @TestTemplate
    @ExtendWith(PactVerificationInvocationContextProvider.class)
    void verifyContract(MockerverTarget target, VerificationContext context) {
        HttpResponse response = target.sendRequest();
        assertEquals(200, response.getStatus());
    }
}
```

### Provider Verification

```java
@Provider("customer-service")
@PactFolder("pacts")
public class CustomerServiceContractTest {
    @Test
    @PactVerifyProvider("a request for customer")
    void verifyConsumerContract(MockServer mockServer,
                                @Pact(consumer = "order-service") RequestResponsePact pact) {
        // Verify against running mock or in-memory
    }
}
```

## Spring Cloud Contract

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-contract-verifier</artifactId>
</dependency>
```

```groovy
// contracts/OrderService specifying customer-service.groovy
org.springframework.cloud.contract.spec.Contract.make {
    request {
        method 'GET'
        url '/api/customers/123'
        headers {
            accept(application/json())
        }
    }
    response {
        status 200
        body(
            id: value(or isomorphic UUID, consumer('123'), producer(regex('\\d+')))),
            name: 'John Doe',
            email: value(consumer('john@example.com'), producer(regex('.+@.+')))
        )
        headers {
            contentType(application/json())
        }
    }
}
```

## Contract Repository Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                      Contract Flow                             │
├─────────────────────────────────────────────────────────────────┤
│ 1. Consumer writes contract tests                              │
│ 2. CI generates contract from tests → commits to repo        │
│ 3. Provider CI pulls new contract                             │
│ 4. Provider runs contract tests against their code            │
│ 5. If provider breaks contract → CI fails → deploy blocked   │
│ 6. If provider follows contract → CI passes → deployok       │
└─────────────────────────────────────────────────────────────────┘
```

## Key Insight

> **Consumer-driven contracts shift the burden of compatibility testing to consumers.** Providers must pass all registered contracts before deploying. This gives consumers confidence they'll continue working, and providers confidence their changes are safe.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No contract for critical API | Unknown breakage | All critical APIs get contracts |
| Outdated contracts | False confidence | Auto-update on CI |
| Contract tests without provider verification | Only catches one side | Provider must run contract tests |
| Complex contract matchers | Brittle tests | Keep matchers broad unless needed |
