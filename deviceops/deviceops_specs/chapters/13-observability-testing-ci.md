# DeviceOps chapter 13 — Observability, testing and CI

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
12: security gate; 11 failure lab; prior tests available.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How would you diagnose a slow or stuck diagnostic request across Python, Go and asynchronous workers?

## Guided implementation sequence
1. Instrument correlated structured logs, metrics and OpenTelemetry traces across Python, Go and message boundaries.
2. Define health/readiness checks, SLIs/SLOs and queue/workflow alerts; distinguish observed metrics from targets.
3. Build CI with Python and Go tests, contract/integration tests, race check and container builds; document reproducibility.
4. Run a controlled incident and trace root cause; create runbook and evidence.

## Mandatory exit acceptance checks
- **13-AC01:** Trace/correlation IDs follow HTTP, MQTT/command and async event boundaries as supported; evidence shows one request end-to-end.
- **13-AC02:** Metrics expose latency/errors, queue backlog, stuck workflows and observed device connection count; no secrets/PII in telemetry.
- **13-AC03:** CI or equivalent reproducible local pipeline runs mandatory tests/builds successfully; status evidence recorded.
- **13-AC04:** Incident report includes symptoms, root cause, mitigation, prevention and limitations.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Logs vs metrics vs traces?
- SLI vs SLO vs SLA?
- Liveness vs readiness?
- How do contract tests differ from end-to-end tests?

## Exit deliverables
Chapter tutorial in `docs/chapters/13.md`, relevant code/tests/contracts/ADRs, `project/evidence/13.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 14 (only after PASS).
