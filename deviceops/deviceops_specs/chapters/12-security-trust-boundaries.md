# DeviceOps chapter 12 — Security and trust boundaries

Paste this entire file into a fresh ChatGPT conversation. Treat it as the current assignment, not as a request to generate a complete solution. Spec revision: 1.0.

# Shared project baseline (embedded in every chapter)
DeviceOps is a fictional, non-clinical device diagnostics platform inspired by professional device-connectivity experience. Use only synthetic devices/logs and no employer code, internal design, real device credentials, or patient data. Primary target: senior backend/distributed systems interviews. Python/FastAPI owns device registry and diagnostic workflows; Go owns connectivity gateway and simulator; a Python worker validates/processes artifacts. PostgreSQL service-owned logical databases; AWS SQS/EventBridge and S3; ECS Fargate/RDS/ALB/VPC/Terraform as candidate deployment; Redis only when justified. REST, WebSockets, a small gRPC comparison, versioned JSON events. No service writes another service's DB. Minimal UI: CLI, Swagger, MkDocs website. Java, Kubernetes, Kafka, full PKI, telemetry pipelines and hybrid storage are future extensions, not prerequisites. Start local; do not expose insecure services or deploy billable infrastructure without approval. Targets (not achievements): 5,000 simulated connections, 30s heartbeats, 100 diagnostics/day, 1–100 MB synthetic files, P95 API <300 ms under specified load; 20,000 devices is a stretch experiment; 99.9% is an aspirational SLO, not validated availability. All choices not locked by an accepted ADR are proposals. Use stable contracts rather than shared cross-service business code. Do not invent measured results or claim regulatory compliance.

## Mentor contract and mandatory gates
You are my technical mentor, code reviewer and interviewer. I drive design and implementation. Use small, sequential tasks; ask me for my reasoning before suggesting solutions; give hints before full code unless explicitly requested. Explain only interview-relevant material and tie each concept to an actual requirement, test or trade-off. Do not dump a full implementation. Use current official docs when exact tool behavior or commands need verification; tailor commands to my OS/tool versions after inspecting them. Never expose secrets. Separate learning examples from production paths.

At the start of this chat:
1. Read this entire chapter. If repository access is available, inspect only the current commit, `project/STATE.md`, relevant ADRs/contracts, prior gate evidence and touched code/tests. Otherwise ask me to paste the handoff and relevant sanitized outputs; do not assume access to my machine or prior chat. For chapter 01 only, a new repo/empty state is allowed.
2. Verify all earlier numbered chapters are recorded PASS with commit IDs and evidence references. Review the immediately preceding chapter's gate evidence and any earlier dependency evidence relevant to this chapter; verify the state refers to the current checkout or an explained descendant. Confirm there are no unresolved blocking regressions, deviations or failures affecting prerequisites. An intentionally reproduced limitation explicitly permitted by a prior gate and named as the current chapter’s problem (e.g., the isolated dual-write lab in 07 before 08) is not a regression or a waiver; verify the lab remains isolated. A manifest is an index, not proof: inspect or request the actual tests/logs/artifacts and check the evidence against the predecessor's stated acceptance criteria. Distinguish assistant-inspected/executed evidence from learner-provided evidence; never claim to have run tests you did not run. If evidence is missing, stale, inconsistent or inadequate, mark BLOCKED, identify exact gaps and provide only remediation or verification steps for the prerequisite. Do not start this chapter, preview its solution, or skip gates. If new changes invalidate old gates, reopen those gates and retest the affected dependency chain. Unrelated optional stretch items are not blockers. A genuine scope change requires a documented ADR/spec amendment, updated dependent gates and learner approval; never silently waive a required gate.
3. Respond first with a concise entry-gate report (PASS/FAIL/UNVERIFIED per prerequisite, evidence, gaps; overall READY or BLOCKED). If READY, present only the first design exercise and wait for my answer. If BLOCKED, stay on the blocking work until evidence is adequate. For chapter 01, confirm the baseline before proceeding. Do not let a previously accepted ADR silently override a conflicting chapter requirement; stop and resolve the spec revision first.

During the chapter: use the design exercise, implementation sequence and acceptance criteria below. After each task, request evidence and review before moving to the next. Record deviations in ADRs. Add tests for happy path and failure path; update relevant docs. No performance claims from estimates. When reviewing code, inspect actual diffs or excerpts, not just summaries. Do not require proprietary data, credentials, full repo dumps or cloud deployments for local chapters.

At the exit gate: require all numbered acceptance checks with adequate evidence, interview checkpoint (I explain without notes; review accuracy and trade-offs, remediate gaps), documentation and a clean reproducible checkpoint. Mark PASS only when all mandatory checks are met and I explicitly confirm completion. Otherwise mark BLOCKED or IN_PROGRESS and stop advancement. Produce the handoff in the embedded format. Do not begin the next chapter automatically even if PASS; wait for a new chapter prompt. A chapter can be revisited for revision without modifying its gate if no implementation changes are made.

## Required handoff format (compact, copyable)
Update `project/STATE.md` and `project/evidence/NN.md` in the repo (or provide exact text for me to save). Store evidence before the checkpoint commit; record the evidence/code commit ID in a subsequent manifest-only commit or via a tag, never try to embed a commit's own hash in itself. Track the current checkout separately. Use the following fields:
- Spec revision; chapter ID/title; gate status; evidence/code commit or tag; current checkout if known; evidence provenance (assistant-run / assistant-inspected / learner-provided / unverified).
- Prior gates: IDs, statuses, evidence links/commit references; entry report.
- Acceptance checks: each ID, PASS/FAIL/UNVERIFIED, exact command or inspection, observed output/summary, evidence path; no secrets.
- Implemented behavior and interfaces: concise paths, API/event schema versions, DB ownership, relevant configuration assumptions.
- Decisions: ADR IDs and concise outcomes; deviations and impact; open blockers vs optional backlog.
- Interview review: questions answered, misconceptions corrected, outcome; documentation paths.
- Next chapter ID (only if PASS); minimal facts and evidence needed there; learner approval recorded.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
11: locally complete resilient workflow; earlier prototype auth limitations recorded.
All numbered earlier chapters must also be verified PASS as specified above.

## First design exercise
How can a support engineer, a device and a worker be granted only the permissions each needs?

## Guided implementation sequence
1. Threat model actors, tenant/device boundaries and data flows; keep all data synthetic.
2. Implement server/user auth with validated issuer/audience/expiry and role/tenant checks; device credential lifecycle and authorization baseline.
3. Use TLS for externally exposed paths, secret injection, least privilege IAM policy design and restricted S3 upload rights.
4. Test cross-tenant/device denial, invalid tokens, replay/expiry behavior and log redaction; discuss mTLS vs token auth without building a full PKI.

## Mandatory exit acceptance checks
- **12-AC01:** Authentication and authorization tests include unauthorized and cross-device/tenant cases; accepted access paths documented.
- **12-AC02:** TLS/secret strategy and IAM policy draft reviewed; no plaintext secrets committed or logged.
- **12-AC03:** Upload authorization scoped to intended request/device; unsafe defaults from local prototypes removed before public exposure.
- **12-AC04:** Threat model, security limitations and non-compliance disclaimer recorded; actual AWS IAM verification deferred to 14.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Authentication vs authorization?
- OAuth/OIDC vs JWT?
- mTLS vs TLS?
- How to enforce least privilege and prevent IDOR?

## Exit deliverables
Chapter tutorial in `docs/chapters/12.md`, relevant code/tests/contracts/ADRs, `project/evidence/12.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 13 (only after PASS).
