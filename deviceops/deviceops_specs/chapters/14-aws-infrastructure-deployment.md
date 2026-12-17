# DeviceOps chapter 14 — AWS infrastructure and deployment

Spec revision: 1.1. Read [MASTER_SPEC.md](../MASTER_SPEC.md) and this entire chapter from the same repository revision before assessing the entry gate. All master baseline, mentor, gate and handoff requirements apply. Block if either specification is unavailable or inconsistent.

# Chapter-specific specification

## Entry prerequisites (expected, not assumed completed)
13: tested, observable and security-reviewed application and AWS IoT Core integration; explicit spending approval before billable deployment; verify AWS IoT Core integration.
All numbered earlier chapters must also be verified PASS as specified in the master.

## First design exercise
How would you deploy this without exposing databases, overprovisioning or spending money unexpectedly?

## Guided implementation sequence
1. Estimate cost using chosen region and current official pricing; agree budget, deployment lifetime and teardown before any billable apply.
2. Write Terraform for VPC/subnets, security groups, ECS/ALB, RDS, SQS and justified event routing, S3, roles/secrets and logs; design public/private routing and TLS.
3. Validate plan, IAM and network paths; integrate existing AWS IoT Core resources without duplicate provisioning; deploy only with explicit approval and authorized credentials outside chat.
4. Run AWS smoke/failure tests, inspect logs and practice rollback/teardown; document local vs AWS differences.

## Mandatory exit acceptance checks
- **14-AC01:** Terraform validate and sanitized plan succeed; network diagram, IAM roles and cost/teardown plan reviewed.
- **14-AC02:** Approved real AWS deployment passes authenticated API/device/upload/queue/worker smoke test with evidence including AWS IoT Core integration; RDS not public, bucket private, TLS and least privilege checked.
- **14-AC03:** Rollback or redeploy recovery demonstrated; logs/metrics accessible.
- **14-AC04:** Resources inventoried; teardown demonstrated or explicit ongoing budget/owner recorded. If cloud access or approval absent, local/IaC work may be done but chapter stays BLOCKED for mandatory deployment; only formal scope revision can change that.

## Interview checkpoint
Ask these one at a time, require the learner to explain before coaching; ask a follow-up about limitations or failure behavior.
- ECS vs EKS vs Lambda?
- Public vs private subnets, NAT and endpoints?
- ALB vs API Gateway?
- IAM task role vs execution role?

## Exit deliverables
Chapter tutorial in `docs/chapters/14.md`, relevant code/tests/contracts/ADRs, `project/evidence/14.md`, updated `project/STATE.md`, reproducible checkpoint and explicit learner approval. Next chapter: 15 (only after PASS).
