# DeviceOps chapter 05 — Cross-language APIs and contracts

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
04: working Go MQTT simulator against AWS IoT Core with verified authentication and topic authorization; 03: registry API and DB ownership.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
Which interactions need synchronous responses, and how can Python and Go evolve independently?

## Guided implementation sequence
1. Define one real cross-service call (e.g. Go integration client checks registered identity via authorized registry API) with timeout/error mapping.
2. Build a small equivalent gRPC interface (e.g. presence lookup) to compare REST and gRPC without forcing both into the hot path.
3. Version OpenAPI/protobuf/MQTT schemas; add cross-language contract tests and compatible change test.
4. Decide chosen protocol per interaction in ADR; use service names/config rather than fixed addresses.

## Mandatory exit acceptance checks
- **05-AC01:** Python/Go integration tests cover successful call, unknown device and timeout/unavailable response.
- **05-AC02:** gRPC example runs with generated client/server contract; compare measured or explicitly qualitative trade-offs.
- **05-AC03:** Backward-compatible contract change tested; breaking change policy documented.
- **05-AC04:** No shared business models or DB credentials across services; local backend and Go client independently runnable.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- REST vs gRPC?
- What is contract testing?
- What are deadline propagation and service discovery?
- How do you evolve protobuf or JSON contracts?

## Exit deliverables
Chapter tutorial in `docs/chapters/05.md`, relevant code/tests/contracts/ADRs, `project/evidence/05.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 06 (only after PASS).
