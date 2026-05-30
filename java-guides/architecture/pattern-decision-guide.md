# Pattern Decision Guide

## What This Guide Is

A quick-reference map from **scenario** to **recommended pattern(s)** — for when you know the problem and need to recall the right solution.

---

## Scenario → Pattern Map

### Order / Entity State Management

| Scenario | Pattern(s) | Key File |
|----------|-----------|---------|
| Order must follow valid lifecycle states | State Machine | `state-machine-pattern.md` |
| State transition triggers side effects (email, inventory) | State Machine + Observer | `state-machine-pattern.md`, `observer-event-bus-pattern.md` |
| Need to reject invalid transitions based on business rules | State Machine (with validation) | `state-machine-pattern.md` |

### Data Consistency

| Scenario | Pattern(s) | Key File |
|----------|-----------|---------|
| Entity + event must succeed together or both fail | Outbox Pattern | `outbox-pattern.md` |
| Prevent duplicate emails from repeated events | Job Buffer | `job-queue-job-buffer-pattern.md` |
| Entity changed → notify downstream services | Observer / Event Bus | `observer-event-bus-pattern.md` |
| Distributed transaction across services | Saga (orchestrated choreography) | `saga-choreography.md`, `saga-orchestration-pattern.md` |

### Query Performance

| Scenario | Pattern(s) | Key File |
|----------|-----------|---------|
| N+1 queries when loading entity with lazy collections | JOIN FETCH, EntityGraph, @BatchSize | `jpa-query-optimization.md` |
| Complex dynamic search/filter (3+ optional params) | JPA Specification | `spring-specification-pattern.md` |
| Need cached query results | @Cacheable | `spring-annotations-reference.md` |
| Large result sets | Pageable | `jpa-query-optimization.md` |

### Code Structure

| Scenario | Pattern(s) | Key File |
|----------|-----------|---------|
| Multiple storage backends (local vs S3) | Strategy Pattern | `strategy-pattern.md` |
| Multiple payment providers | Strategy Pattern | `strategy-pattern.md` |
| Complex object construction with validation | Builder Pattern | `chain-of-responsibility-pattern.md` (composable builder variant) |
| Reduce coupling between publisher and consumer | Observer / Event Bus | `observer-event-bus-pattern.md` |
| Sequential pipeline: validate → transform → persist | Chain of Responsibility | `chain-of-responsibility-pattern.md` |

### Async Processing

| Scenario | Pattern(s) | Key File |
|----------|-----------|---------|
| Background job with deduplication | Job Buffer | `job-queue-job-buffer-pattern.md` |
| Async notification after DB commit | Observer + @Async | `observer-event-bus-pattern.md` |
| Polling-based reliable messaging | Outbox Pattern | `outbox-pattern.md` |

### Request / Thread Context

| Scenario | Pattern(s) | Key File |
|----------|-----------|---------|
| Pass tenant/user context without explicit params | ThreadLocal + Request Context Filter | `request-context-pattern.md` |
| Correlation IDs for distributed tracing | MDC + Filter | `request-context-pattern.md` |

### Transaction Management

| Scenario | Pattern(s) | Key File |
|----------|-----------|---------|
| Read-only query optimization | @Transactional(readOnly = true) | `transaction-best-practices.md`, `spring-annotations-reference.md` |
| Method must commit independently of caller | REQUIRES_NEW propagation | `transaction-best-practices.md` |
| Side effect must run after DB commit | @TransactionalEventListener(AFTER_COMMIT) | `transaction-best-practices.md` |

---

## Pattern Relationships

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'lineColor': '#333'}}}%%
flowchart TB
    subgraph OP["Observer Pattern"]
        OP1[Observer Pattern]
    end

    OP1 --> OP2["Outbox Pattern (durable Observer)"]
    OP2 --> OP3["Job Buffer (downstream throttle)"]

    subgraph SM["State Machine"]
        SM1[State Machine] --> SM2[Validates transition]
        SM1 --> SM3[Observer (side effects on transition)]
    end

    subgraph ST["Strategy"]
        ST1[Strategy] --> ST2[Swappable backends]
        ST1 --> ST3[Request Context (selects backend per tenant)]
    end
```

---

## Quick Anti-Pattern Checklist

| Anti-Pattern | What It Looks Like | Correct Pattern |
|-------------|-------------------|----------------|
| Anemic Domain Model | Entity has no behavior; services do all the work | State Machine +rich domain entity |
| God Service | One service with 50 methods, all business logic | Split by aggregate + domain services |
| Transactional Spy | `@Transactional` on private methods | TransactionTemplate or injected proxy |
| Synchronous Events | Event published + broker call in same transaction | Outbox Pattern |
| Cache Stampede | Many concurrent requests recomputing same cache key | `cache-aside` with mutex/lock |
| Hard-coded Backend | `if (useS3) { s3Client.put() } else { local.put() }` | Strategy Pattern |

---

## When in Doubt

| Question | Answer |
|----------|---------|
| Should this be a strategy or template method? | **Strategy** if runtime selection; **Template Method** if compile-time fixed |
| Observer or Outbox? | **Outbox** if cross-service messaging or needs durability; **Observer** if in-process only |
| State Machine or simple enum check? | **State Machine** if transitions have side effects, validation, or are extensible |
| Job Buffer or just debounce in consumer? | **Job Buffer** if deduplication window needed; debounce if consumer can absorb duplicates |
| Chain or Observer? | **Chain** if pipeline with short-circuit or rollback needed; **Observer** if all handlers must run independently |
| ThreadLocal or pass as parameter? | **Pass as parameter** if testability is paramount; **ThreadLocal** if hundreds of call sites |
