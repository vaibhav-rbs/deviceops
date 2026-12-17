# DeviceOps chapter 04 — Go concurrency and AWS IoT Core device simulator

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
03: stable registry identity/API, database ownership and local compose; explicit cloud spending approval and documented cost, security and cleanup plan before provisioning.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How should a simulator manage thousands of MQTT connections without races or leaked goroutines?

## Guided implementation sequence
1. Learn Go interfaces, errors, contexts, goroutines, channels and mutexes through a simulator.
2. Build Go simulator against AWS IoT Core using MQTT/TLS and per-device X.509 identities; define topic authorization, heartbeat, disconnect, duplicate client ID and reconnect behavior. No local broker.
3. Use bounded queues, deadlines, cancellation and graceful shutdown; test denied cross-device topics and invalid credentials; keep secrets outside Git.
4. Measure a small workload; test races and connection cleanup.

## Mandatory exit acceptance checks
- **04-AC01:** Go unit/integration tests and go test -race pass for exercised packages.
- **04-AC02:** Simulator reconnects and backend observes presence via managed connectivity; heartbeat expiry and duplicate connection policy tested.
- **04-AC03:** Bounded queue/backpressure behavior and graceful shutdown demonstrated; no leaked connection resources in test.
- **04-AC04:** Document MQTT contract; verify TLS, certificate authentication and topic authorization with real AWS evidence; record cost and cleanup. Without approval or real integration evidence the gate is BLOCKED.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Goroutines vs threads?
- Channels vs mutexes?
- Why context cancellation?
- How do MQTT QoS, sessions and HTTP polling differ?

## Exit deliverables
Chapter tutorial in `docs/chapters/04.md`, relevant code/tests/contracts/ADRs, `project/evidence/04.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 05 (only after PASS).
