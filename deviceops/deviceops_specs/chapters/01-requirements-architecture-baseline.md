# DeviceOps chapter 01 — Requirements and architecture baseline

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
None; new repo is allowed.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How would you reliably accept a diagnostic request when a device is offline for six hours and the backend restarts?

## Guided implementation sequence
1. Clarify actors, scope, guarantees and expiry/cancellation semantics; distinguish request acceptance from completion.
2. Estimate steady and burst load, storage and bottlenecks; document workload assumptions and what is not yet measured.
3. Propose a modular monolith and target service boundaries, ownership and communication; draw context and sequence diagrams.
4. Initialize a Git repository, project state, ADR and evidence folders; agree on a local application development and direct AWS IoT Core integration from Chapter 04, subject to spending approval.

## Mandatory exit acceptance checks
- **01-AC01:** Business requirements include device registration, connectivity, diagnostics, offline requests, upload, artifact validation, telemetry, authorized telemetry-triggered workflows, recovery, audit and access control; scope exclusions, synthetic-data policy, one active job per device and rejection of deactivation during active jobs are written.
- **01-AC02:** Capacity calculations for connectivity, diagnostics, artifacts and telemetry (including retention and automated workflow volume) show units and assumptions; targets clearly labeled unvalidated.
- **01-AC03:** Module and service ownership, AWS IoT Core, SQS, Kinesis, Timestream, trust boundaries, durable workflow owner and offline delivery strategy documented; diagrams agree with text.
- **01-AC04:** ADR-001 compares monolith vs microservices; ADR-002 documents AWS IoT Core, ADR-003 SQS versus Kinesis, and ADR-004 Timestream for InfluxDB; unresolved choices listed, not silently assumed.
- **01-AC05:** Repo contains README, project/STATE.md, project/adr/, project/evidence/, docs/ and an initial commit.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Why not start with microservices?
- What guarantees does HTTP 202 imply?
- Where should pending state live?
- How do you estimate capacity?

## Exit deliverables
Chapter tutorial in `docs/chapters/01.md`, relevant code/tests/contracts/ADRs, `project/evidence/01.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 02 (only after PASS).
