# DeviceOps requirements — v1.1
Design baseline, not implemented behavior. Actors: authorized support engineer, authenticated synthetic device, backend, validation worker and authorized telemetry-rule consumer.

| ID | Requirement |
|---|---|
| FR01 | Engineer manually registers unique device identity and retrieves/lists registered devices. |
| FR02 | Engineer activates/deactivates registered devices; activation independent of connectivity. |
| FR03 | Reject deactivation while any active diagnostic job exists, including cancellation awaiting confirmation. |
| FR04 | Authenticate device connections with AWS IoT Core MQTT/TLS, device certificates and scoped topics; identity alone is not authentication. |
| FR05 | Observe heartbeats, disconnects and reconnects; stale observations are not proof of availability; unknown after loss of observation until refreshed. No permanent retention of every heartbeat. |
| FR06 | Authorized engineer schedules diagnostics for activated devices, including offline devices; reject inactive devices. |
| FR07 | Persist accepted job and history before HTTP 202; return stable job ID and status resource. |
| FR08 | Enforce at most one active job per device using database constraint and transactional serialization with lifecycle changes. |
| FR09 | API retries with same caller-scoped idempotency key and payload return same logical request; conflicting payload rejected. |
| FR10 | Pending commands survive backend restart and are delivered on reconnect using durable backend state, stable command IDs and device acknowledgement. |
| FR11 | Device reports progress and results only for its own jobs; duplicate and out-of-order messages cannot corrupt legal state. |
| FR12 | Engineer queries status/history and requests cancellation; cancellation of possibly delivered work requires confirmed outcome, not merely receipt of request. |
| FR13 | Support expiry, delivery retry and recovery; expired commands must not initiate new work; distinguish delivery timeout, execution timeout and overall lifetime. |
| FR14 | Device uploads synthetic artifact directly to S3 with restricted short-lived request-specific authorization. |
| FR15 | Backend owns artifact metadata, expected integrity and association; object notification triggers asynchronous validation via justified SQS topology. |
| FR16 | Worker validates integrity, association, supported format and size bounds; duplicate events produce one logical outcome. |
| FR17 | Job completes successfully only after validation; authorized engineer downloads validated artifact for external interpretation. |
| FR18 | Recover from worker crashes, stale leases, missing/orphaned objects and interrupted workflow updates; reject stale worker results using fencing. |
| FR19 | Devices publish synthetic CPU, memory and temperature measurements via IoT Core to Kinesis. |
| FR20 | Independent consumers support historical telemetry storage and condition evaluation; handle replay, duplicates and late events. |
| FR21 | Authorized condition consumer requests diagnostics via backend contract, subject to activation, one-active-job, authorization, idempotency and rate safeguards. |
| FR22 | Enforce least privilege for engineer, device and worker; device accesses only own resources; audit actor/action/resource/outcome and state changes without secrets. |

## Non-functional requirements
- NFR01: target 5,000 connected devices, 30-second heartbeat; 20,000 stretch; reconnect backoff with jitter and bounded resource use.
- NFR02: target ~100 engineer requests/day, artifacts 1–100 MB; automated workload modeled separately.
- NFR03: target P95 business API latency <300 ms under documented workload; 99.9% aspirational availability, not measured.
- NFR04: durable acceptance, atomic business invariants, bounded retries, idempotent logical effects, recovery and explicit failure evidence; no exactly-once physical execution promise.
- NFR05: explicit module ownership, versioned contracts, least privilege, TLS, secret management, synthetic data, observability, reproducible tests and documentation.
- NFR06: local application/PostgreSQL development; real AWS IoT integration from 04; spending approval, estimates, alerts and cleanup before provisioning.
- NFR07: CLI/OpenAPI and MkDocs portfolio; claims trace to evidence.

## Scope and deferred decisions
No custom gateway, local MQTT broker, automatic registration, automated interpretation, permanent heartbeat history, Java, Kubernetes, Kafka, full PKI, real medical devices, patient data or clinical workflows. No proprietary employer material.
Cancellation: never-delivered jobs may terminate locally only with proof of no possible execution; possibly delivered jobs retain active status until confirmed outcome or a safe protocol-defined terminal transition. Completion may win a race. Exact state matrix, expiry defaults/maxima and timeout values deferred to 06/09. MQTT topic/QoS/session details deferred to 04/09; exact S3 notification topology to 10; tenant/auth implementation to 12; telemetry policy to 17/18. These are design requirements, not implemented guarantees.
