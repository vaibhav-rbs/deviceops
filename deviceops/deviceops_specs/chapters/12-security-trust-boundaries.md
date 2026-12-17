# DeviceOps chapter 12 — Security and trust boundaries

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
11: complete resilient workflow with local application and managed connectivity; earlier prototype auth limitations recorded.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How can a support engineer, a device and a worker be granted only the permissions each needs?

## Guided implementation sequence
1. Threat model actors, tenant/device boundaries and data flows; keep all data synthetic.
2. Implement server/user auth with validated issuer/audience/expiry and role/tenant checks; device credential lifecycle, revocation and authorization beyond Chapter 04 baseline.
3. Use TLS for externally exposed paths, secret injection, least privilege IAM policy design and restricted S3 upload rights.
4. Test cross-tenant/device denial, invalid tokens, replay/expiry behavior and log redaction; discuss mTLS vs token auth without building a full PKI.

## Mandatory exit acceptance checks
- **12-AC01:** Authentication and authorization tests include unauthorized and cross-device/tenant cases; accepted access paths documented.
- **12-AC02:** TLS/secret strategy and IAM policy draft reviewed; no plaintext secrets committed or logged.
- **12-AC03:** Upload authorization scoped to intended request/device; unsafe defaults from local prototypes removed before public exposure.
- **12-AC04:** Threat model, security limitations and non-compliance disclaimer recorded; verify existing IoT policies and device isolation now; remaining deployment IAM verification deferred to 14.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- Authentication vs authorization?
- OAuth/OIDC vs JWT?
- mTLS vs TLS?
- How to enforce least privilege and prevent IDOR?

## Exit deliverables
Chapter tutorial in `docs/chapters/12.md`, relevant code/tests/contracts/ADRs, `project/evidence/12.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 13 (only after PASS).
