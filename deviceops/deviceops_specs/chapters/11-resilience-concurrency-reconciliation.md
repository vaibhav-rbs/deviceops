# DeviceOps chapter 11 — Resilience, concurrency and reconciliation

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
10: end-to-end workflow with local application, AWS IoT Core and validation worker; 09 state/expiry policy.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
What happens if a file exists but the workflow update fails, or a dependency becomes slow?

## Guided implementation sequence
1. Add bounded retry/backoff/jitter, timeouts and DLQ/redrive policy; classify recoverable errors.
2. Implement circuit breaker/bulkhead only on a justified dependency and compare behavior with timeout alone.
3. Implement reconciliation for orphaned files, expired worker leases and stale workflows; use fencing to reject stale worker results using safe grace periods and idempotent actions; avoid deleting active uploads.
4. Test concurrent state transitions, resource limits and safe cache-aside only if justified; document recovery runbook.

## Mandatory exit acceptance checks
- **11-AC01:** Failure lab covers slow dependency, poison message, worker interruption, stale state and orphaned artifact.
- **11-AC02:** Retries bounded; DLQ inspected/redrive controlled; no retry storm in controlled experiment.
- **11-AC03:** Reconciliation supports dry-run or safe test namespace, respects in-flight work, and is repeatable.
- **11-AC04:** Concurrent transitions preserve valid state; expired lease recovery and stale worker fencing tested; caching implemented and tested if justified or explicitly deferred with ADR.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Retry vs circuit breaker?
- How do retries amplify load?
- What is reconciliation vs compensation?
- Cache invalidation and optimistic locking?

## Exit deliverables
Chapter tutorial in `docs/chapters/11.md`, relevant code/tests/contracts/ADRs, `project/evidence/11.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 12 (only after PASS).
