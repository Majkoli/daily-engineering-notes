# Preventing Lock-Ordering Deadlocks in Multi-Row PostgreSQL Updates

**Date:** 2026-12-05  
**Category:** Database & Concurrency

---

## Overview

When concurrent transactions lock multiple accounts or ledger rows in different orders, PostgreSQL detects a cycle and aborts one transaction with SQLSTATE `40P01`. Sorting entity IDs deterministically (e.g., ascending UUID order) before acquiring row locks eliminates circular wait conditions completely.

## Key Checklist
- Verify behavior under concurrent load and failure injection.
- Keep transaction scopes minimal and observability metrics explicit.

---

## Production Implementation Notes

1. **Boundary Validation:** Enforce invariants at the API and persistence boundaries using explicit constraints rather than relying solely on caller discipline.
2. **Observability:** Emit structured logs with correlation IDs and Micrometer counters for both happy-path transitions and rejected/retried edge cases.
3. **Failure Recovery:** Ensure every state transition is either atomic or safely idempotent when re-executed by a background reconciler.
