# DeviceOps chapter 08 — Transactional outbox and consumer idempotency

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
07: event topology/contracts and intentionally reproduced dual-write failure; 06 durable diagnostics.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How can a service atomically accept work and eventually publish its event without a distributed transaction?

## Guided implementation sequence
1. Persist domain mutation and outbox row in one transaction; implement a relay with safe claims/retry.
2. Add consumer deduplication with transactional inbox or unique constraints; acknowledge after durable effects.
3. Inject crashes before publish and after publish before marking sent; test duplicates and relay concurrency.
4. Define retention, retry visibility and monitoring; document trade-offs vs CDC.

## Mandatory exit acceptance checks
- **08-AC01:** Crash after domain commit before publish recovers through relay; no lost accepted event in test.
- **08-AC02:** Crash after broker publish before sent marker can duplicate delivery; consumer applies one logical DB effect.
- **08-AC03:** Concurrent relays and consumers do not corrupt state; failed publish remains retryable.
- **08-AC04:** Evidence includes tests, event IDs and DB state; known 07 gap resolved for intended path.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Why not DB commit then publish?
- Does outbox guarantee exactly once?
- Polling vs CDC?
- How to deduplicate external effects?

## Exit deliverables
Chapter tutorial in `docs/chapters/08.md`, relevant code/tests/contracts/ADRs, `project/evidence/08.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 09 (only after PASS).
