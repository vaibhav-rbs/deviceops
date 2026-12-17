# DeviceOps chapter 02 — Python and FastAPI API foundations

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
01: approved scope, ownership map, repository and baseline ADRs.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
What makes the device registration API safe and predictable under invalid or repeated requests?

## Guided implementation sequence
1. Design REST resources, validation, error responses, identifiers, pagination and API versioning.
2. Create the registry module within the modular monolith with in-memory storage as a learning prototype; add dependency injection and config.
3. Use async vs sync endpoint experiments; demonstrate blocking I/O effects under a controlled test.
4. Add pytest API tests and a local reproducible run command; record API contract.

## Mandatory exit acceptance checks
- **02-AC01:** OpenAPI contract and tested create/get/list behavior, invalid input and not-found behavior exist.
- **02-AC02:** Duplicate registration policy is documented and tested in the prototype.
- **02-AC03:** Controlled concurrency experiment compares blocking vs non-blocking paths; observed results recorded.
- **02-AC04:** No claim of durable registration yet; local startup and test commands reproduce results.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- What happens when blocking code runs in async def?
- How do workers, threads and the GIL interact?
- PUT vs POST vs PATCH?
- Why dependency injection?

## Exit deliverables
Chapter tutorial in `docs/chapters/02.md`, relevant code/tests/contracts/ADRs, `project/evidence/02.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 03 (only after PASS).
