# DeviceOps chapter 07 — Messaging and event contracts

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
06: durable diagnostic request/state and API idempotency; 05 contracts.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How do command queues differ from domain event fan-out, and what happens when delivery repeats?

## Guided implementation sequence
1. Introduce SQS queues and justified SNS or EventBridge fan-out via a local emulator or approved sandbox; separate commands from facts; contrast Kinesis streams without implementing telemetry yet.
2. Define event ID, request ID, correlation/causation and schema/version; use dedicated queues for independent consumers.
3. Build a test consumer; exercise acknowledgement, visibility timeout, duplicate and reordered delivery.
4. Demonstrate the DB/broker dual-write gap in a deliberately isolated failure lab; do not make it a reliable production path.

## Mandatory exit acceptance checks
- **07-AC01:** Versioned event contracts and queue topology documented and exercised by Python/Go-compatible consumers.
- **07-AC02:** Tests or recorded lab show redelivery and ordering limitations; no exactly-once claims.
- **07-AC03:** Two independent subscriptions each receive the intended event; competing consumers share work within one queue.
- **07-AC04:** Dual-write failure reproduced and explicitly marked unresolved until 08; normal diagnostic acceptance remains durable, dispatch not guaranteed yet.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Queue vs pub/sub?
- SQS standard vs FIFO?
- At-least-once vs exactly-once effects?
- What is visibility timeout?

## Exit deliverables
Chapter tutorial in `docs/chapters/07.md`, relevant code/tests/contracts/ADRs, `project/evidence/07.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 08 (only after PASS).
