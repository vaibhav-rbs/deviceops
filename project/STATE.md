# DeviceOps project state

Spec revision: 1.1
Active chapter: 01 — Requirements and architecture baseline
Chapter status: IN_PROGRESS
Current checkout: obtain with `git rev-parse HEAD`; remote main inspected at 8a167f9bca01c29e00620f14cfb0ee186652139f5153ebb79052cef669defa05 before initialization.
Specification checkpoint: `8a167f9bca01c29e00620f14cfb0ee186652139f5153ebb79052cef669defa05` ([audit](evidence/spec-v1.1-audit.md)).

| Chapter | Status | Exit evidence/code commit | Evidence path | Approval |
|---|---|---|---|---|
| 01 | IN_PROGRESS | — | project/evidence/01.md | Pending |
| 02 | NOT_STARTED | — | project/evidence/02.md (planned) | Pending |
| 03 | NOT_STARTED | — | project/evidence/03.md (planned) | Pending |
| 04 | NOT_STARTED | — | project/evidence/04.md (planned) | Pending |
| 05 | NOT_STARTED | — | project/evidence/05.md (planned) | Pending |
| 06 | NOT_STARTED | — | project/evidence/06.md (planned) | Pending |
| 07 | NOT_STARTED | — | project/evidence/07.md (planned) | Pending |
| 08 | NOT_STARTED | — | project/evidence/08.md (planned) | Pending |
| 09 | NOT_STARTED | — | project/evidence/09.md (planned) | Pending |
| 10 | NOT_STARTED | — | project/evidence/10.md (planned) | Pending |
| 11 | NOT_STARTED | — | project/evidence/11.md (planned) | Pending |
| 12 | NOT_STARTED | — | project/evidence/12.md (planned) | Pending |
| 13 | NOT_STARTED | — | project/evidence/13.md (planned) | Pending |
| 14 | NOT_STARTED | — | project/evidence/14.md (planned) | Pending |
| 15 | NOT_STARTED | — | project/evidence/15.md (planned) | Pending |
| 16 | NOT_STARTED | — | project/evidence/16.md (planned) | Pending |
| 17 | NOT_STARTED | — | project/evidence/17.md (planned) | Pending |
| 18 | NOT_STARTED | — | project/evidence/18.md (planned) | Pending |
| 19 | NOT_STARTED | — | project/evidence/19.md (planned) | Pending |

## Current decisions and contracts
- ADR-001 modular monolith; ADR-002 AWS IoT Core; ADR-003 SQS/Kinesis; ADR-004 Timestream for InfluxDB subject to validation.
- No implemented API/event/schema versions, application code, tests or cloud resources verified.
- Deferred design choices: expiry/cancellation details, telemetry workload and retention, MQTT contracts, S3 notification topology, target store feasibility.

## Latest handoff
- Entry: READY; chapter 01 permits initial repository, no earlier gates. Master and chapter inspected at same revision; specification audit completed.
- Evidence: [Chapter 01](evidence/01.md); assistant-inspected repository, prior design discussion is not implementation evidence.
- 01-AC01–03: PASS for design documentation; remote files inspected at `33abd45308aea5e8048a1e3858c1820830a049e7cac3c473b8c73f16c354ff48`; capacity estimates independently checked arithmetically, diagrams source reviewed (not rendered).
- 01-AC04: PASS; all four ADRs inspected at `e99b78511fa23bc80b0b0960b23799b5bb77799348dd14c13b023423289eb840`; open choices indexed in project/adr/README.md.
- 01-AC05: PASS; remote tree inspected at `019a490a16b93bc24dd39ca8d9fc0aa4bc3583fc395f21ff9c27cd2235ac97a8`, all required paths present; existing Git history verified.
- Interview: modular monolith discussion completed; formal checkpoint evidence and remaining questions pending.
- Next permitted work: complete interview assessment and obtain explicit chapter exit approval. No advancement to 02; learner exit approval pending.
