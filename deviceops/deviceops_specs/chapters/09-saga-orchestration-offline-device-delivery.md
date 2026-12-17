# DeviceOps chapter 09 — Saga orchestration and offline device delivery

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
08: verified outbox and dedup; 04 verified AWS IoT Core MQTT reconnect; 06 workflow state.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How does a diagnostic command survive six hours offline, backend crashes and a lost acknowledgement?

## Guided implementation sequence
1. Design durable pending commands with stable command IDs, expiry, retry and ownership; define claim/lease and acknowledgement semantics.
2. Use AWS IoT Core MQTT for delivery; backend queries/claims durable pending commands on reconnect through module contracts. Do not use SQS or MQTT sessions as authoritative per-device state.
3. Implement simulator deduplication across reconnect/restart as needed; make state transitions resilient to duplicates and reordering.
4. Model compensation and cancellation; define what cannot be undone and how late ACKs are handled.

## Mandatory exit acceptance checks
- **09-AC01:** Offline request survives service restart and dispatches after reconnect; expired request never initiates new work.
- **09-AC02:** Lost ACK and repeated command cause no duplicate logical operation within tested durability scope.
- **09-AC03:** Backend crash or expired claim recovers; stale ACK and cancel/complete race tested.
- **09-AC04:** Saga ownership, compensation and terminal state rules recorded; MQTT session and delivery limitations documented.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Orchestration vs choreography?
- What is compensation?
- How do leases and fencing help?
- Why not rely on broker retention for offline devices?

## Exit deliverables
Chapter tutorial in `docs/chapters/09.md`, relevant code/tests/contracts/ADRs, `project/evidence/09.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 10 (only after PASS).
