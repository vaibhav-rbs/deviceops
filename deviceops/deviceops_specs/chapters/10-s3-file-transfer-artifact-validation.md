# DeviceOps chapter 10 — S3 file transfer and artifact validation

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
09: durable delivery/acknowledgement workflow; 08 reliable events.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How do you safely upload large files without proxying all bytes through FastAPI?

## Guided implementation sequence
1. Design request-specific short-lived upload authorization, object key, size/integrity expectations and upload completion verification.
2. Implement synthetic direct upload, S3-compatible local or approved sandbox storage, S3 object notification to a justified SQS topology and Python validation worker.
3. Validate content and checksum using explicit checksum semantics (not assuming ETag is MD5); enforce size/processing bounds and safe parsing.
4. Make validation/result publication retry-safe using deterministic keys or durable dedup/outbox where appropriate; correlate results to workflow.

## Mandatory exit acceptance checks
- **10-AC01:** Valid upload reaches COMPLETED with verified artifact and validation outcome; authorized engineer download tested; invalid checksum/oversize rejected and recorded.
- **10-AC02:** Expired or wrong-device/request upload authorization is rejected or cannot attach to a different workflow; public bucket access disabled in intended environment.
- **10-AC03:** Duplicate upload/validation events do not create duplicate logical results; worker crash before ACK recovers.
- **10-AC04:** Artifact metadata ownership documented; raw logs synthetic; local emulator limits distinguished from AWS verification.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Presigned URL vs proxy upload?
- Object storage vs filesystem?
- Multipart upload and integrity?
- How do you make external side effects retry-safe?

## Exit deliverables
Chapter tutorial in `docs/chapters/10.md`, relevant code/tests/contracts/ADRs, `project/evidence/10.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 11 (only after PASS).
