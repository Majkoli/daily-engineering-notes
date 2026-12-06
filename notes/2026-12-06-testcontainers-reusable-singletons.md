# Fast Integration Testing with Singleton Testcontainers in Spring Boot

**Date:** 2026-12-06  
**Category:** Testing & Quality

---

## Overview

Spinning up a fresh PostgreSQL container per test class adds minutes to CI pipelines. Using a shared abstract base test with `@ServiceConnection` and a static container lifecycle runs the entire integration suite against one isolated container instance with Flyway migrations applied once.

## Key Checklist
- Verify behavior under concurrent load and failure injection.
- Keep transaction scopes minimal and observability metrics explicit.

---

## Production Implementation Notes

1. **Boundary Validation:** Enforce invariants at the API and persistence boundaries using explicit constraints rather than relying solely on caller discipline.
2. **Observability:** Emit structured logs with correlation IDs and Micrometer counters for both happy-path transitions and rejected/retried edge cases.
3. **Failure Recovery:** Ensure every state transition is either atomic or safely idempotent when re-executed by a background reconciler.
