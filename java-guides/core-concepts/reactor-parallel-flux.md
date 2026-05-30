# Project Reactor Parallel Flux

## What It Does

Utilities for parallelizing reactive streams — combining multiple publishers, running operators on Schedulers, and merging streams for concurrent operations.

## Why It Matters

Reactive doesn't mean parallel by default:

```java
// Default: sequential execution
Flux.fromIterable(userIds)
    .flatMap(userId -> userService.fetchUser(userId))
    // Each call waits for previous to complete

// Parallel: concurrent execution
Flux.fromIterable(userIds)
    .flatMap(userId -> Mono.fromCallable(() ->
        userService.fetchUser(userId))
        .subscribeOn(Schedulers.boundedElastic()),  // Parallelism
    50)  // Concurrency limit
```

## Parallel Execution with subscribeOn

```java
@Service
public class ParallelUserService {
    private final WebClient webClient;

    // Concurrent fetching with subscribeOn
    public Flux<UserDTO> fetchUsersParallel(List<UUID> userIds) {
        return Flux.fromIterable(userIds)
            .flatMap(id -> fetchUser(id), 50)  // Max 50 concurrent
            .subscribeOn(Schedulers.boundedElastic());
    }

    private Mono<UserDTO> fetchUser(UUID userId) {
        return webClient.get()
            .uri("http://user-service/api/users/{id}", userId)
            .retrieve()
            .bodyToMono(UserDTO.class)
            .timeout(Duration.ofSeconds(2))
            .onErrorResume(e -> Mono.empty());
    }
}
```

## Parallel Flux (Dedicated Parallelism)

```java
@Service
public class ParallelOrderService {
    public Flux<Order> fetchOrdersParallel(List<UUID> orderIds) {
        return Flux.fromIterable(orderIds)
            .parallel(50)  // Divide into 50 parallel "rails"
            .runOn(Schedulers.parallel())
            .flatMap(this::fetchOrder)
            .sequential();  // Back to sequential Flux
    }

    private Mono<Order> fetchOrder(UUID orderId) {
        return orderRepository.findById(orderId)
            .switchIfEmpty(Mono.error(
                new OrderNotFoundException(orderId)));
    }
}
```

## Merging Publishers

### concatWith (Sequential)

```java
public Flux<Object> concatExample() {
    Mono<String> first = Mono.just("A");
    Mono<String> second = Mono.just("B");
    Mono<String> third = Mono.just("C");

    return Flux.concat(first, second, third);
    // Emits: A, B, C (sequential, order guaranteed)
}

// With delay
Flux.concatDelayError(
    first.delayElement(Duration.ofMillis(100)),
    second.delayElement(Duration.ofMillis(50)),
    third
)
// Delays error until all complete
```

### mergeWith (Interleaved)

```java
public Flux<String> mergeExample() {
    Mono<String> first = Mono.just("A").delayElement(Duration.ofMillis(100));
    Mono<String> second = Mono.just("B").delayElement(Duration.ofMillis(50));
    Mono<String> third = Mono.just("C").delayElement(Duration.ofMillis(10));

    return Flux.merge(first, second, third);
    // Emits: C, B, A (order by completion time, not emission order)
}
```

### zip (Paired)

```java
public Flux<CombinedDTO> zipExample() {
    Mono<User> userMono = userService.getUser(userId);
    Mono<List<Order>> ordersMono = orderService.getOrders(userId);
    Mono<Product> productMono = productService.getProduct(productId);

    return Flux.zip(userMono, ordersMono, productMono)
        .map(tuple -> new CombinedDTO(
            tuple.getT1(),
            tuple.getT2(),
            tuple.getT3()
        ));
    // Emits only when ALL complete
    // Error if any error
}
```

## Request Parallelism Control

```java
@Service
public class ControlledParallelismService {
    private final OrderRepository orderRepository;

    public Flux<OrderDTO> getOrdersWithBackpressure(
            Flux<UUID> orderIdFlux,
            int maxConcurrency) {

        return orderIdFlux
            .flatMap(id -> orderRepository.findById(id)
                .map(this::toDTO)
                .switchIfEmpty(Mono.empty()),
                maxConcurrency);  // Max parallel requests
    }

    // Controlled by downstream request()
    public Flux<OrderDTO> getOrdersUnbounded(Flux<UUID> orderIdFlux) {
        return orderIdFlux
            .flatMap(id -> orderRepository.findById(id)
                .map(this::toDTO))
            // No concurrency limit — subscriber controls via request)
    }
}
```

## Error Handling in Parallelism

```java
@Service
public class ResilientParallelService {
    private final WebClient webClient;

    public Flux<UserDTO> fetchUsersResilient(List<UUID> userIds) {
        return Flux.fromIterable(userIds)
            .flatMap(this::fetchUserResilient, 50)
            .subscribeOn(Schedulers.boundedElastic());
    }

    private Mono<UserDTO> fetchUserResilient(UUID userId) {
        return webClient.get()
            .uri("http://user-service/api/users/{id}", userId)
            .retrieve()
            .bodyToMono(UserDTO.class)
            .retryWhen(Retry.backoff(3, Duration.ofMillis(100))
                .filter(e -> e instanceof WebClientResponseException.ServiceUnavailable))
            .onErrorResume(e -> {
                log.warn("Failed to fetch user {}, marking unavailable", userId);
                return Mono.just(UserDTO.unavailable(userId));
            });
    }
}
```

## Checkpoint for Debugging

```java
@Service
public class CheckpointedService {
    private final WebClient webClient;

    public Flux<UserDTO> fetchUsersCheckpointed(List<UUID> userIds) {
        return Flux.fromIterable(userIds)
            .flatMap(this::fetchUser, 50)
            .subscribeOn(Schedulers.boundedElastic())
            .checkpoint("UserService.fetchUsers for batch of " + userIds.size(),
                SignalType.ERROR);
    }

    private Mono<UserDTO> fetchUser(UUID userId) {
        return webClient.get()
            .uri("http://user-service/api/users/{id}", userId)
            .retrieve()
            .bodyToMono(UserDTO.class)
            .checkpoint("UserService.fetchUser(" + userId + ")",
                SignalType.ERROR);
    }
}
```

## Key Insight

> **Reactive parallel execution requires explicit scheduling.** Without `subscribeOn` or `parallel()`, everything runs on the calling thread. Use `flatMap` with concurrency for parallel fetching, and `zip` when you need results from multiple sources combined.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No concurrency limit | Memory exhaustion on large datasets | Limit flatMap concurrency |
| Using publishOn unnecessarily | Thread switching overhead | SubscribeOn once, stay there |
| Zip on slow sources | One slow source blocks all | Use forkJoin or timeout |
| Error without recovery | Entire stream fails | onErrorResume or concatEager |
| checkpoint without logging | Long stack traces in errors | Checkpoint with description |
