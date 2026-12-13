# DeviceOps chapter prompt pack

This is a specification pack, not completed tutorial code. Each chapter includes the master baseline, a mandatory entry/exit gate, design exercise, implementation sequence, acceptance checks and interview questions. Start with 01. Use one new chat per chapter (or subtopic when a conversation grows too long). Copy the entire chapter markdown and supply the latest state and relevant evidence if the assistant cannot read your repository. The assistant must not treat previous planned work as complete.

## Setup
Keep this pack in your project repository (e.g. `learning/specs/`). Copy `templates/STATE.md` to `project/STATE.md`, create `project/adr/`, `project/evidence/`, and `docs/chapters/`. Use the templates as needed. On first use an empty repo is allowed; chapter 01 guides initialization. The repository and approved ADRs, not chats, are the project record. No chat automatically inherits repository access or guarantees durable state. Never paste credentials or proprietary material.

## Handoff workflow
1. Paste chapter prompt and state. Share only prerequisite evidence requested by the entry gate.
2. If blocked, remediate the prerequisite; do not advance. If ready, answer the first design exercise.
3. Implement and test one task at a time; save code, tests, ADRs and tutorial notes.
4. Review acceptance checks and interview checkpoint; explicitly approve only when adequate evidence exists.
5. Commit code/evidence; record that commit or tag in the state manifest and commit the manifest separately. Verify state/checkout alignment.
6. Open a fresh chat and paste the next chapter. Keep optional stretch tasks in backlog; update specs via approved ADR if mandatory scope changes.

A reported PASS is not independent certification. The mentor should distinguish inspected/run evidence from learner-supplied output. If evidence is inaccessible, the gate is UNVERIFIED and blocked until it can be supplied. Chapters 14 and 16 require approval/access for AWS deployment and publication; no automatic paid/public action. A documented scope revision is required to remove either requirement.

## Chapter index
01. Requirements and architecture baseline
02. Python and FastAPI API foundations
03. PostgreSQL, transactions and service boundaries
04. Go concurrency and WebSocket gateway
05. Cross-language APIs and contracts
06. Diagnostics API and durable state machine
07. Messaging and event contracts
08. Transactional outbox and consumer idempotency
09. Saga orchestration and offline device delivery
10. S3 file transfer and processing worker
11. Resilience, concurrency and reconciliation
12. Security and trust boundaries
13. Observability, testing and CI
14. AWS infrastructure and deployment
15. Scalability and extensibility experiments
16. Portfolio publication and final interview assessment

## Planning
The earlier 42-day target is provisional. These 16 milestones are evidence-gated rather than calendar-gated; combine or extend study sessions as needed, never mark a gate passed because the calendar says so. Cloud spend and actual benchmarks are unknown until measured. Keep algorithmic coding prep separate.
