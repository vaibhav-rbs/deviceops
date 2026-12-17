# DeviceOps chapter 15 — Scalability and extensibility experiments

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
14: verified AWS deployment and budget policy; 13 observability; 09 durable commands.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How do multiple backend instances coordinate durable commands while AWS IoT Core owns device connections?

## Guided implementation sequence
1. Define benchmark methodology and safe workload; start small, measure baseline, ramp toward 5,000 and record hardware/runtime settings and failures.
2. Implement multi-backend delivery with durable claims, fencing, observed presence and MQTT routing through AWS IoT Core; test duplicate dispatch and stale claims.
3. Compare small equivalent Python and Go equivalent MQTT client workloads under matched constraints; measure throughput, p95/p99, CPU and memory, or document resource limits.
4. Add independent audit/event consumer without modifying producer business code; test compatible schema change and independent deployment.

## Mandatory exit acceptance checks
- **15-AC01:** Load report includes workload, measured results, bottlenecks and limitations; 5,000 target result explicitly pass/fail/not-tested (not mandatory to achieve if limits documented); 20,000 optional.
- **15-AC02:** Two backend instances tested: correct device delivery, disconnect/reconnect, stale ownership, crash recovery and no lost accepted request in defined test.
- **15-AC03:** Python/Go comparable benchmark with actual evidence and caveats; no unsupported superiority claim.
- **15-AC04:** New consumer receives intended events via dedicated queue, producer business code unchanged, compatibility test passes.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- How to route MQTT commands and coordinate backend instances at scale?
- Backpressure vs autoscaling?
- CAP and consistency trade-offs?
- How do you justify choosing Go over Python?

## Exit deliverables
Chapter tutorial in `docs/chapters/15.md`, relevant code/tests/contracts/ADRs, `project/evidence/15.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 16 (only after PASS).
