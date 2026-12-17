# DeviceOps chapter 17 — Kinesis and telemetry-driven workflows

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
16: verified IoT messaging; 08 idempotency; 13 observability.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How can independent consumers replay telemetry without triggering duplicate diagnostic jobs?

## Guided implementation sequence
1. Define synthetic telemetry schema, rate, partition key, retention and cost; obtain spending approval.
2. Route IoT Rules to Kinesis; implement independent storage-facing and condition-evaluation consumers with checkpoints.
3. Handle duplicate, late and reordered events; invoke authorized backend workflow API with idempotency and rate safeguards.
4. Inject consumer crash, lag, replay and hot partition workload; measure recovery.

## Mandatory exit acceptance checks
- **17-AC01:** Real approved AWS IoT-to-Kinesis integration and independent consumers demonstrated.
- **17-AC02:** Replay/crash tests show checkpoint recovery and duplicate-safe business effects.
- **17-AC03:** Rule-triggered requests respect authorization, activation and one-active-job constraints; late-event policy tested.
- **17-AC04:** Measured ingestion, lag, partition behavior and costs documented; storage consumer contract ready for 18.

## Interview checkpoint
Ask one at a time; require learner reasoning before coaching.
- Streams vs queues?
- Partition keys and ordering?
- Checkpoint vs acknowledgement?
- How prevent replay-triggered side effects?

## Exit deliverables
Chapter tutorial in `docs/chapters/17.md`, relevant code/tests/contracts/ADRs, `project/evidence/17.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 18 (only after PASS).
