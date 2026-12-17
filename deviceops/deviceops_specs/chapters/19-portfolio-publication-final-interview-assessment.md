# DeviceOps chapter 19 — Portfolio publication and final interview assessment

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
All earlier gates PASS; no blocking regressions.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How would you explain DeviceOps in a 45-minute senior backend interview and prove the claims?

## Guided implementation sequence
1. Review architecture, ADRs, requirements traceability, tests, incidents and benchmark evidence; rerun final integration/security checks.
2. Build MkDocs site with chapters, diagrams, reproducible commands, trade-offs and actual results; redact sensitive data and infrastructure details.
3. Prepare demo using CLI/Swagger and a safe local application/test-double fallback (not a local MQTT broker); publish repository/site only after owner approval and review.
4. Run mock rounds: system design, Python/Go concurrency, distributed systems, AWS and troubleshooting; remediate weak concepts.

## Mandatory exit acceptance checks
- **19-AC01:** Final end-to-end and failure regression suite passes at identified commit; evidence links and scope limitations documented.
- **19-AC02:** Site builds cleanly and published URL/repo accessible after approval; no secrets, employer material, real device or patient data. If approval/access missing, chapter remains blocked for publication unless scope formally amended.
- **19-AC03:** Demo script includes happy path, offline/retry and one failure recovery; safe local application/test-double fallback and cloud cost policy documented.
- **19-AC04:** Interview review passes after learner explains design, alternatives and limitations; resume claims trace to actual evidence, no invented metrics.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Design DeviceOps from scratch in 30 minutes.
- Explain an incident and why the chosen pattern fixed it.
- What would you change for 10x scale?
- What would you simplify if this were a small team?

## Exit deliverables
Chapter tutorial in `docs/chapters/19.md`, relevant code/tests/contracts/ADRs, `project/evidence/19.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: END (only after PASS).
