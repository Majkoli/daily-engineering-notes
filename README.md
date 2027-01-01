# Daily Engineering Notes & Architecture Log

A curated daily log of backend engineering deep-dives, **Java 21**, **Spring Boot 3**, **PostgreSQL**, concurrency patterns, and distributed systems architecture notes by **Michael Bechaalani**.

---

## Recent Notes

| Date | Topic | Category |
| :--- | :--- | :--- |
| **2027-01-01** | [Token Bucket vs. Sliding Window Rate Limiting at the API Edge](notes/2027-01-01-rate-limiting-token-bucket.md) | Security & APIs |
| **2026-12-31** | [Fast Integration Testing with Singleton Testcontainers in Spring Boot](notes/2026-12-31-testcontainers-reusable-singletons.md) | Testing & Quality |
| **2026-12-30** | [Preventing Lock-Ordering Deadlocks in Multi-Row PostgreSQL Updates](notes/2026-12-30-optimistic-vs-pessimistic-deadlocks.md) | Database & Concurrency |
| **2026-12-29** | [Standardized API Error Responses with RFC 9457 Problem Details in Spring Boot 3](notes/2026-12-29-problem-details-rfc-9457.md) | API Design |
| **2026-12-28** | [Distributed Request Tracing with SLF4J MDC and Correlation IDs](notes/2026-12-28-mdc-correlation-ids-observability.md) | Observability & Operations |
| **2026-12-27** | [Zero-Dropped-Request Graceful Shutdown in Spring Boot and Kubernetes](notes/2026-12-27-graceful-shutdown-spring-boot.md) | Cloud Native & Operations |
| **2026-12-26** | [PostgreSQL Partial Indexes for Hot-State Queries](notes/2026-12-26-postgres-partial-indexes.md) | Database Engineering |
| **2026-12-25** | [Exhaustive Domain State Modeling with Java Sealed Interfaces and Pattern Matching](notes/2026-12-25-sealed-interfaces-domain-modeling.md) | Java 21 & Architecture |
| **2026-12-24** | [Structured Concurrency in Java 21: Scoped Task Lifecycles and Cancellation](notes/2026-12-24-structured-concurrency-java-21.md) | Java 21 & Concurrency |
| **2026-12-23** | [HikariCP Connection Pool Sizing: Why Smaller Pools Outperform Larger Ones](notes/2026-12-23-hikaricp-connection-pool-sizing.md) | Database & Performance |
| **2026-12-22** | [Circuit Breaker State Machine: Closed, Open, and Half-Open Tuning](notes/2026-12-22-circuit-breaker-state-transitions.md) | Resilience & Fault Tolerance |
| **2026-12-21** | [Immutable DTOs with Java Records and Jakarta Bean Validation](notes/2026-12-21-java-records-and-bean-validation.md) | Java 21 & API Design |
| **2026-12-20** | [High-Throughput Job Queues in PostgreSQL Using FOR UPDATE SKIP LOCKED](notes/2026-12-20-postgresql-skip-locked-work-queues.md) | Database & Concurrency |
| **2026-12-19** | [SHA-256 Request Fingerprinting for Strict Idempotency Guarantees](notes/2026-12-19-idempotency-key-fingerprinting.md) | API Design |
| **2026-12-18** | [Spring @Transactional Self-Invocation and Propagation Pitfalls](notes/2026-12-18-spring-transaction-propagation-pitfalls.md) | Spring Boot Internals |
| **2026-12-17** | [Zero-Downtime PostgreSQL Schema Migrations with Flyway](notes/2026-12-17-flyway-zero-downtime-migrations.md) | Database Engineering |
| **2026-12-16** | [Constant-Time HMAC-SHA256 Signature Verification for Webhooks](notes/2026-12-16-hmac-sha256-constant-time-verification.md) | Security & APIs |
| **2026-12-15** | [Exponential Backoff with Full Jitter for Upstream API Resilience](notes/2026-12-15-exponential-backoff-full-jitter.md) | Resilience & Fault Tolerance |
| **2026-12-14** | [The Transactional Outbox Pattern for Reliable Event Publishing](notes/2026-12-14-transactional-outbox-pattern.md) | Distributed Systems |
| **2026-12-13** | [Java 21 Virtual Threads: Avoiding Carrier Thread Pinning with ReentrantLock](notes/2026-12-13-java-21-virtual-threads-pinning.md) | Java 21 & Concurrency |
| **2026-12-12** | [Injecting java.time.Clock for 100% Deterministic Time-Based Tests](notes/2026-12-12-clock-injection-deterministic-tests.md) | Testing & Quality |
| **2026-12-11** | [Migrating from RestTemplate to Spring 6 Synchronous RestClient](notes/2026-12-11-restclient-spring-boot-32.md) | Spring Boot Internals |
| **2026-12-10** | [Generational ZGC in Java 21 for Sub-Millisecond Pause Times](notes/2026-12-10-jvm-zgc-generational-low-latency.md) | Java 21 & Performance |
| **2026-12-09** | [Idempotent Kafka Consumers: Handling Duplicate Delivery After Rebalances](notes/2026-12-09-kafka-consumer-idempotency.md) | Distributed Systems |
| **2026-12-08** | [Immutable Double-Entry Ledger Design for Financial Systems](notes/2026-12-08-double-entry-ledger-immutability.md) | Fintech & Architecture |
| **2026-12-07** | [Token Bucket vs. Sliding Window Rate Limiting at the API Edge](notes/2026-12-07-rate-limiting-token-bucket.md) | Security & APIs |
| **2026-12-06** | [Fast Integration Testing with Singleton Testcontainers in Spring Boot](notes/2026-12-06-testcontainers-reusable-singletons.md) | Testing & Quality |
| **2026-12-05** | [Preventing Lock-Ordering Deadlocks in Multi-Row PostgreSQL Updates](notes/2026-12-05-optimistic-vs-pessimistic-deadlocks.md) | Database & Concurrency |
| **2026-12-04** | [Standardized API Error Responses with RFC 9457 Problem Details in Spring Boot 3](notes/2026-12-04-problem-details-rfc-9457.md) | API Design |
| **2026-12-03** | [Distributed Request Tracing with SLF4J MDC and Correlation IDs](notes/2026-12-03-mdc-correlation-ids-observability.md) | Observability & Operations |
| **2026-12-02** | [Zero-Dropped-Request Graceful Shutdown in Spring Boot and Kubernetes](notes/2026-12-02-graceful-shutdown-spring-boot.md) | Cloud Native & Operations |
| **2026-12-01** | [PostgreSQL Partial Indexes for Hot-State Queries](notes/2026-12-01-postgres-partial-indexes.md) | Database Engineering |
| **2026-11-30** | [Exhaustive Domain State Modeling with Java Sealed Interfaces and Pattern Matching](notes/2026-11-30-sealed-interfaces-domain-modeling.md) | Java 21 & Architecture |
| **2026-11-29** | [Structured Concurrency in Java 21: Scoped Task Lifecycles and Cancellation](notes/2026-11-29-structured-concurrency-java-21.md) | Java 21 & Concurrency |
| **2026-11-28** | [HikariCP Connection Pool Sizing: Why Smaller Pools Outperform Larger Ones](notes/2026-11-28-hikaricp-connection-pool-sizing.md) | Database & Performance |
| **2026-11-27** | [Circuit Breaker State Machine: Closed, Open, and Half-Open Tuning](notes/2026-11-27-circuit-breaker-state-transitions.md) | Resilience & Fault Tolerance |
| **2026-11-26** | [Immutable DTOs with Java Records and Jakarta Bean Validation](notes/2026-11-26-java-records-and-bean-validation.md) | Java 21 & API Design |
| **2026-11-25** | [High-Throughput Job Queues in PostgreSQL Using FOR UPDATE SKIP LOCKED](notes/2026-11-25-postgresql-skip-locked-work-queues.md) | Database & Concurrency |
| **2026-11-24** | [SHA-256 Request Fingerprinting for Strict Idempotency Guarantees](notes/2026-11-24-idempotency-key-fingerprinting.md) | API Design |
| **2026-11-23** | [Spring @Transactional Self-Invocation and Propagation Pitfalls](notes/2026-11-23-spring-transaction-propagation-pitfalls.md) | Spring Boot Internals |
| **2026-11-22** | [Zero-Downtime PostgreSQL Schema Migrations with Flyway](notes/2026-11-22-flyway-zero-downtime-migrations.md) | Database Engineering |
| **2026-11-21** | [Constant-Time HMAC-SHA256 Signature Verification for Webhooks](notes/2026-11-21-hmac-sha256-constant-time-verification.md) | Security & APIs |
| **2026-11-20** | [Exponential Backoff with Full Jitter for Upstream API Resilience](notes/2026-11-20-exponential-backoff-full-jitter.md) | Resilience & Fault Tolerance |
| **2026-11-19** | [The Transactional Outbox Pattern for Reliable Event Publishing](notes/2026-11-19-transactional-outbox-pattern.md) | Distributed Systems |
| **2026-11-18** | [Java 21 Virtual Threads: Avoiding Carrier Thread Pinning with ReentrantLock](notes/2026-11-18-java-21-virtual-threads-pinning.md) | Java 21 & Concurrency |
| **2026-11-17** | [Injecting java.time.Clock for 100% Deterministic Time-Based Tests](notes/2026-11-17-clock-injection-deterministic-tests.md) | Testing & Quality |
| **2026-11-16** | [Migrating from RestTemplate to Spring 6 Synchronous RestClient](notes/2026-11-16-restclient-spring-boot-32.md) | Spring Boot Internals |
| **2026-11-15** | [Generational ZGC in Java 21 for Sub-Millisecond Pause Times](notes/2026-11-15-jvm-zgc-generational-low-latency.md) | Java 21 & Performance |
| **2026-11-14** | [Idempotent Kafka Consumers: Handling Duplicate Delivery After Rebalances](notes/2026-11-14-kafka-consumer-idempotency.md) | Distributed Systems |
| **2026-11-13** | [Immutable Double-Entry Ledger Design for Financial Systems](notes/2026-11-13-double-entry-ledger-immutability.md) | Fintech & Architecture |
| **2026-11-12** | [Token Bucket vs. Sliding Window Rate Limiting at the API Edge](notes/2026-11-12-rate-limiting-token-bucket.md) | Security & APIs |
| **2026-11-11** | [Idempotent Kafka Consumers: Handling Duplicate Delivery After Rebalances](notes/2026-11-11-kafka-consumer-idempotency.md) | Distributed Systems |
| **2026-11-10** | [Immutable Double-Entry Ledger Design for Financial Systems](notes/2026-11-10-double-entry-ledger-immutability.md) | Fintech & Architecture |
| **2026-11-09** | [Token Bucket vs. Sliding Window Rate Limiting at the API Edge](notes/2026-11-09-rate-limiting-token-bucket.md) | Security & APIs |
| **2026-11-08** | [Fast Integration Testing with Singleton Testcontainers in Spring Boot](notes/2026-11-08-testcontainers-reusable-singletons.md) | Testing & Quality |
| **2026-11-07** | [Preventing Lock-Ordering Deadlocks in Multi-Row PostgreSQL Updates](notes/2026-11-07-optimistic-vs-pessimistic-deadlocks.md) | Database & Concurrency |
| **2026-11-06** | [Standardized API Error Responses with RFC 9457 Problem Details in Spring Boot 3](notes/2026-11-06-problem-details-rfc-9457.md) | API Design |
| **2026-11-05** | [Distributed Request Tracing with SLF4J MDC and Correlation IDs](notes/2026-11-05-mdc-correlation-ids-observability.md) | Observability & Operations |
| **2026-11-04** | [Zero-Dropped-Request Graceful Shutdown in Spring Boot and Kubernetes](notes/2026-11-04-graceful-shutdown-spring-boot.md) | Cloud Native & Operations |
| **2026-11-03** | [PostgreSQL Partial Indexes for Hot-State Queries](notes/2026-11-03-postgres-partial-indexes.md) | Database Engineering |
| **2026-11-02** | [Exhaustive Domain State Modeling with Java Sealed Interfaces and Pattern Matching](notes/2026-11-02-sealed-interfaces-domain-modeling.md) | Java 21 & Architecture |
| **2026-11-01** | [Structured Concurrency in Java 21: Scoped Task Lifecycles and Cancellation](notes/2026-11-01-structured-concurrency-java-21.md) | Java 21 & Concurrency |
| **2026-10-31** | [HikariCP Connection Pool Sizing: Why Smaller Pools Outperform Larger Ones](notes/2026-10-31-hikaricp-connection-pool-sizing.md) | Database & Performance |
| **2026-10-30** | [Circuit Breaker State Machine: Closed, Open, and Half-Open Tuning](notes/2026-10-30-circuit-breaker-state-transitions.md) | Resilience & Fault Tolerance |
| **2026-10-29** | [Immutable DTOs with Java Records and Jakarta Bean Validation](notes/2026-10-29-java-records-and-bean-validation.md) | Java 21 & API Design |
| **2026-10-28** | [High-Throughput Job Queues in PostgreSQL Using FOR UPDATE SKIP LOCKED](notes/2026-10-28-postgresql-skip-locked-work-queues.md) | Database & Concurrency |
| **2026-10-27** | [SHA-256 Request Fingerprinting for Strict Idempotency Guarantees](notes/2026-10-27-idempotency-key-fingerprinting.md) | API Design |
| **2026-10-26** | [Spring @Transactional Self-Invocation and Propagation Pitfalls](notes/2026-10-26-spring-transaction-propagation-pitfalls.md) | Spring Boot Internals |
| **2026-10-25** | [Zero-Downtime PostgreSQL Schema Migrations with Flyway](notes/2026-10-25-flyway-zero-downtime-migrations.md) | Database Engineering |
| **2026-10-24** | [Java 21 Virtual Threads: Avoiding Carrier Thread Pinning with ReentrantLock](notes/2026-10-24-java-21-virtual-threads-pinning.md) | Java 21 & Concurrency |
| **2026-10-23** | [Injecting java.time.Clock for 100% Deterministic Time-Based Tests](notes/2026-10-23-clock-injection-deterministic-tests.md) | Testing & Quality |
| **2026-10-22** | [Migrating from RestTemplate to Spring 6 Synchronous RestClient](notes/2026-10-22-restclient-spring-boot-32.md) | Spring Boot Internals |
| **2026-10-21** | [Generational ZGC in Java 21 for Sub-Millisecond Pause Times](notes/2026-10-21-jvm-zgc-generational-low-latency.md) | Java 21 & Performance |
| **2026-10-20** | [Constant-Time HMAC-SHA256 Signature Verification for Webhooks](notes/2026-10-20-hmac-sha256-constant-time-verification.md) | Security & APIs |
| **2026-10-19** | [Exponential Backoff with Full Jitter for Upstream API Resilience](notes/2026-10-19-exponential-backoff-full-jitter.md) | Resilience & Fault Tolerance |
| **2026-10-18** | [The Transactional Outbox Pattern for Reliable Event Publishing](notes/2026-10-18-transactional-outbox-pattern.md) | Distributed Systems |
| **2026-10-17** | [Idempotency Keys with SHA-256 Payload Fingerprinting in Distributed APIs](notes/2026-10-17-idempotency-key-sha256-fingerprinting.md) | API Design & Distributed Systems |
| **2026-10-16** | [PostgreSQL `SELECT ... FOR UPDATE` vs. Optimistic `@Version` Locking in High-Contention Workflows](notes/2026-10-16-postgresql-select-for-update-vs-optimistic-locking.md) | Database & Concurrency |

---

## Repository Structure

```text
daily-engineering-notes/
├── notes/                  # Daily engineering deep-dives (YYYY-MM-DD-topic.md)
├── scripts/                # Automation helpers for cloud fallback notes
└── .github/workflows/      # Cloud scheduled workflow (runs when workstation is offline)
```

## Topics Covered
- **Java 21 & JVM Internals**: Virtual threads, structured concurrency, records, sealed hierarchies, ZGC.
- **Spring Boot & Persistence**: Transaction boundaries, JPA locking strategies, outbox pattern, Flyway migrations.
- **Distributed Systems & Resiliency**: Idempotency keys, circuit breakers, exponential backoff with jitter, webhook verification.
