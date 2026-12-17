# DeviceOps chapter 03 — PostgreSQL, transactions and service boundaries

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
02: registry API contract and green local tests; 01 ownership baseline.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How do you preserve device uniqueness when concurrent requests arrive and the process restarts?

## Guided implementation sequence
1. Choose schema, constraints, indexes, pagination and transaction boundaries.
2. Add PostgreSQL, SQLAlchemy and Alembic; use least-privilege credentials and registry-owned tables within the shared PostgreSQL database.
3. Make the local stack reproducible with Docker Compose; add migrations, health checks and integration tests.
4. Establish explicit registry module interfaces and logical ownership; document DB-per-service trade-offs without extracting a service. Reproduce row-lock contention, deadlock and bounded whole-transaction retry in isolated experiments.

## Mandatory exit acceptance checks
- **03-AC01:** Migration applies to an empty DB; documented upgrade path; restart preserves records.
- **03-AC02:** Concurrent duplicate registration test proves DB constraint enforcement; API error mapping is correct.
- **03-AC03:** Explain query plan for a representative indexed query and transaction isolation choice.
- **03-AC04:** Registry tests pass with real PostgreSQL; no cross-service DB access; reproducible local compose workflow.

- **03-AC05:** Reproducible row-lock contention, deadlock detection and bounded retry experiments record outcomes and consistent lock ordering mitigation.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- ACID vs isolation?
- Why does a unique constraint beat a pre-check?
- How does an index affect reads and writes?
- Why logical DB ownership?

## Exit deliverables
Chapter tutorial in `docs/chapters/03.md`, relevant code/tests/contracts/ADRs, `project/evidence/03.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 04 (only after PASS).
