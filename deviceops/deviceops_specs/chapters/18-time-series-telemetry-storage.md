# DeviceOps chapter 18 — Time-series databases and telemetry storage

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
17: verified telemetry contracts, consumers and replay.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How would you model telemetry for fleet queries without overloading the business database?

## Guided implementation sequence
1. Validate Timestream for InfluxDB availability, version, pricing and suitability; obtain approval before provisioning; if unavailable or unsuitable, block pending approved scope amendment.
2. Design measurement schema, cardinality, retention and query patterns; connect storage consumer.
3. Test duplicate and late writes, replay, storage interruption and recovery.
4. Measure ingestion and representative queries; compare PostgreSQL and alternative time-series approaches qualitatively or experimentally.

## Mandatory exit acceptance checks
- **18-AC01:** Approved real target-store integration verified; schema and retention documented.
- **18-AC02:** Replay and failure tests validate documented duplicate/late-event semantics and recovery.
- **18-AC03:** Measured ingestion and query evidence with workload, cardinality, limitations and costs.
- **18-AC04:** PostgreSQL remains business authority; access controls and cleanup verified.

## Interview checkpoint
Ask one at a time; require learner reasoning before coaching.
- Time-series vs relational storage?
- Cardinality and indexing trade-offs?
- Retention vs downsampling?
- How recover from storage outage?

## Exit deliverables
Chapter tutorial in `docs/chapters/18.md`, relevant code/tests/contracts/ADRs, `project/evidence/18.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 19 (only after PASS).
