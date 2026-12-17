# DeviceOps chapter 16 — Advanced AWS IoT Core

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
14: verified IoT integration; 15 scalability evidence; 12 security.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
Which device state belongs in a shadow and which must remain in PostgreSQL?

## Guided implementation sequence
1. Compare MQTT QoS, persistent sessions, shadows and IoT Jobs against business ownership; document choices.
2. Exercise lifecycle events, rules routing and reconnect behavior in approved AWS sandbox; verify quotas and cost.
3. Test duplicate/out-of-order observations, stale shadow state, credential revocation and offline recovery.

## Mandatory exit acceptance checks
- **16-AC01:** Real AWS evidence verifies selected advanced IoT capabilities and documented limitations.
- **16-AC02:** Failure tests preserve authoritative PostgreSQL lifecycle and diagnostic invariants.
- **16-AC03:** Topic authorization, credential lifecycle, quotas, costs and cleanup verified.

## Interview checkpoint
Ask one at a time; require learner reasoning before coaching.
- QoS vs business acknowledgement?
- Shadow vs authoritative state?
- How do IoT Jobs compare with backend orchestration?

## Exit deliverables
Chapter tutorial in `docs/chapters/16.md`, relevant code/tests/contracts/ADRs, `project/evidence/16.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 17 (only after PASS).
