# DeviceOps chapter 06 — Diagnostics API and durable state machine

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
05: verified cross-language contract; 03: registry persistence and compose.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How should a long-running diagnostics operation behave when the device is offline or the client retries?

## Guided implementation sequence
1. Create diagnostics module and its owned tables/migrations in shared PostgreSQL; design 202 + status URL and history endpoints.
2. Define legal state transitions, terminal states, cancellation/expiry policy, operation IDs, versions and concurrency strategy.
3. Validate device reference through a module contract; serialize scheduling and deactivation on the device row, enforce one active job including cancellation requested with a DB constraint, and persist request and history atomically.
4. Add API idempotency keys scoped to caller, payload fingerprint and conflict policy; test concurrent submissions.

## Mandatory exit acceptance checks
- **06-AC01:** Accepted request is durable before 202; restart recovery and status/history tests pass.
- **06-AC02:** State transition matrix includes out-of-order/invalid transitions, cancellation and expiry race policy.
- **06-AC03:** Same idempotency key and payload returns same logical request; different payload conflict; concurrent duplicates tested.
- **06-AC04:** No cross-module unauthorized writes; concurrent scheduling/deactivation and one-active-job invariants tested, including rejection of scheduling for inactive devices and deactivation during active jobs; no claim of asynchronous delivery yet.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- When use 202?
- Idempotency key vs resource ID?
- Optimistic vs pessimistic locking?
- State machine vs event sourcing?

## Exit deliverables
Chapter tutorial in `docs/chapters/06.md`, relevant code/tests/contracts/ADRs, `project/evidence/06.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 07 (only after PASS).
