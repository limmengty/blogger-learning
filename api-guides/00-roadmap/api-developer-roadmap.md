# API Developer Roadmap

Complete learning path from database fundamentals to advanced distributed API architecture. Each document builds on the previous — work through sequentially.

## Learning Order

```
[00-Roadmap]  ← You are here
│
├── [01-Database]
│   ├── Normalization         → Clean data models, JPA entity mapping
│   ├── Denormalization       → Read-heavy optimizations, materialized views
│   ├── Indexing              → Query performance, composite indexes
│   └── Transactions          → ACID, isolation levels, @Transactional
│
├── [02-HTTP-and-REST]
│   ├── HTTP Basics            → Methods, headers, cookies, status codes
│   ├── REST Principles        → Constraints, resource modeling
│   └── Status Codes           → Correct status for every scenario
│
├── [03-Spring-Boot-Basics]
│   ├── First REST API         → Entity → Repository → Controller
│   ├── Spring Data JPA        → CRUD, @Query, relationships
│   └── Request/Response       → JSON serialization, DTOs, records
│
├── [04-API-Design]
│   ├── DTO Pattern            → Request/response DTOs, mapping
│   ├── Validation             → @Valid, bean validation, messages
│   ├── Exception Handling     → @RestControllerAdvice, error envelopes
│   ├── Pagination/Filtering   → Pageable, cursor, filter params
│   └── Versioning             → URL/header versioning, deprecation
│
├── [05-Security]
│   ├── Authentication         → JWT, sessions, BCrypt
│   ├── Authorization          → @PreAuthorize, role-based access
│   ├── CSRF/JWT Strategy      → When to use which, anti-patterns
│   └── Input Validation       → SQL injection prevention
│
├── [06-Testing]
│   ├── Unit Testing           → @WebMvcTest, MockMvc, Mockito
│   ├── Integration Testing    → Testcontainers, real PostgreSQL
│   └── Contract Testing       → Schema validation, backward compat
│
├── [07-Advanced]
│   ├── Idempotency            → Keys, deduplication, retry safety
│   ├── Caching                → Cache-aside, ETag, Redis
│   ├── Rate Limiting          → Token bucket, 429, Retry-After
│   ├── Retries/Circuit Breakers → Resilience4j, backoff, bulkhead
│   └── Async & Events         → @Async, outbox, event-driven
│
└── [Quick-Reference]          → Cheatsheet summary of all topics
```

## Why This Order

Skipping database fundamentals leads to poorly normalized data that causes update anomalies, redundant storage, and API responses that leak implementation details. Start at the bottom.

```
Database foundations → HTTP/REST theory → Spring CRUD → API quality → Security → Testing → Advanced patterns
     (days 1-7)          (days 8-10)       (days 11-14)    (days 15-20)   (days 21-25)  (days 26-30)   (days 31-35)
```

## Document Structure

Every document follows this template:

```
## What It Does
2–3 sentences.

## Why It Matters
Small ASCII comparison or trade-off diagram.

## Core Concepts
Minimum theory needed.

## Implementation 1/2/3
Complete runnable Java/Spring or SQL examples.

## Key Insight
Bold blockquote.

## Anti-Patterns
Table: Anti-Pattern | Problem | Solution.

## Docs
Official reference links only.
```

## Technology Stack

- **Language**: Java 17+
- **Framework**: Spring Boot 3.x
- **Database**: PostgreSQL (local dev: H2)
- **ORM**: Spring Data JPA / Hibernate
- **Security**: Spring Security with JWT
- **Testing**: JUnit 5, MockMvc, Testcontainers
- **Resilience**: Resilience4j
- **Cache**: Redis (optional, noted in docs)

## Official References

```
Spring
- REST Tutorial:         https://spring.io/guides/tutorials/rest/
- Boot Reference:        https://docs.spring.io/spring-boot/docs/current/reference/html/
- Data JPA:              https://docs.spring.io/spring-data/jpa/reference/
- Validation:            https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html
- Security Architecture: https://spring.io/guides/topicals/spring-security-architecture

HTTP / Security
- MDN HTTP Overview:     https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- OWASP REST Security:  https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html
- OWASP SQL Injection:   https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- OWASP CSRF:           https://cheatserieseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html

Database
- PostgreSQL Docs:       https://www.postgresql.org/docs/

API Documentation
- OpenAPI Spec:          https://spec.openapis.org/oas/latest.html
- GOV.UK API Guidance:   https://www.gov.uk/guidance/how-to-document-apis
```

## Java Guides Companion

This collection complements the deeper `java-guides/` repository:

| Topic | API Guide | Java Guide Reference |
|-------|-----------|---------------------|
| Normalization | api-guides/01-database/normalization | java-guides/database-engineering/* |
| API Design | api-guides/04-api-design/* | java-guides/architecture/api-design-principles.md |
| Security | api-guides/05-security/* | java-guides/spring-security/* |
| Resilience | api-guides/07-advanced/* | java-guides/resilience/* |
| Caching | api-guides/07-advanced/caching | java-guides/scalability/cache-aside-pattern.md |
| Async/Messaging | api-guides/07-advanced/async-and-events | java-guides/messaging/outbox-pattern.md |

## Progress Checklist

Mark each as you complete:

- [ ] 01-Database (4 documents)
- [ ] 02-HTTP-and-REST (3 documents)
- [ ] 03-Spring-Boot-Basics (3 documents)
- [ ] 04-API-Design (5 documents)
- [ ] 05-Security (4 documents)
- [ ] 06-Testing (3 documents)
- [ ] 07-Advanced (5 documents)
- [ ] Quick-Reference Summary
