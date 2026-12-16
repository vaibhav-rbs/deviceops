# DeviceOps master specification — revision 1.1

## Shared project baseline

### Project objective

DeviceOps is a fictional, non-clinical distributed device management, diagnostics and telemetry platform.

The primary objective is to develop and demonstrate senior backend engineering, distributed systems, cloud architecture and system design skills through incremental implementation, reproducible experiments and technical documentation.

Use only synthetic devices, logs and telemetry. Do not use employer code, proprietary architecture, real device credentials or patient data.

### Application architecture

- Python and FastAPI implement the business backend, initially as a modular monolith.
- Business modules include device registry, device lifecycle, diagnostics, artifact management, authorization and auditing.
- Go implements the concurrent device simulator.
- AWS IoT Core is the target managed device connectivity infrastructure.
- A custom device connectivity gateway is excluded from the implementation scope.
- Python workers perform asynchronous diagnostic artifact validation.
- Telemetry consumers persist measurements and evaluate conditions that may initiate business workflows.

Maintain explicit module and service boundaries. Extract independently deployable services only when justified by demonstrated requirements.

### Communication architecture

- REST for business APIs.
- MQTT over TLS for device communication.
- A limited gRPC comparison for cross-language communication learning.
- Versioned JSON contracts for asynchronous messages and telemetry events.
- Amazon SQS for asynchronous work processing.
- Amazon Kinesis Data Streams for continuous telemetry, independent consumers and event replay.
- Amazon EventBridge or SNS only where justified by documented requirements.

### Data ownership and persistence

- PostgreSQL is the authoritative store for device registration, activation, diagnostic jobs, artifact metadata and business audit records.
- Amazon Timestream for InfluxDB is the target historical telemetry database, subject to availability, cost and technical validation.
- Amazon S3 stores diagnostic artifacts.
- Kinesis retains telemetry events according to configured stream retention policies.

Maintain explicit logical data ownership within the modular monolith and across independently deployed components.

No service may directly modify another service's owned database. Cross-component workflows must use documented contracts.

### Device lifecycle and connectivity

Authorized engineers register, activate and deactivate devices.

Device activation is independent of observed connectivity.

AWS IoT Core provides managed connectivity, MQTT messaging and device authentication mechanisms.

The business backend retains ownership of device lifecycle and diagnostic workflow state.

Connectivity observations must not be treated as permanent proof of device availability. Historical retention of every heartbeat is not required.

### Diagnostic workflows

Support durable diagnostic requests for activated devices, including devices that are temporarily offline.

Persist accepted diagnostic requests before acknowledging successful acceptance.

Enforce at most one active diagnostic job per device, including jobs awaiting cancellation confirmation.

Reject device deactivation while an active diagnostic job exists.

Support durable job delivery, acknowledgements, cancellation, expiry, retries, recovery and reconciliation.

Detailed state transitions, timeout policies and idempotency contracts must be established in the relevant chapters.

### Diagnostic artifact management

Devices upload synthetic diagnostic artifacts directly to object storage using appropriately restricted, short-lived authorization.

Artifact metadata and validation outcomes are maintained by the business backend.

Asynchronous workers validate artifact integrity, association with diagnostic jobs and supported formats.

Diagnostic jobs reach successful completion only after required artifact validation succeeds.

Authorized engineers download validated artifacts and perform diagnostic interpretation using external tools.

Automated diagnostic interpretation and clinical analysis are outside the current scope.

### Telemetry and event-driven workflows

Devices publish synthetic operational measurements such as CPU utilization, memory utilization and temperature.

Continuous telemetry is routed through AWS IoT Core and Kinesis.

Independent consumers support historical telemetry storage and condition evaluation.

Authorized telemetry rules may request business workflow initiation through the backend's public contracts.

Telemetry consumers must not bypass device lifecycle rules, diagnostic concurrency constraints or business authorization.

Define event schemas, partitioning, retention, checkpointing, duplicate handling, late-event policies and workflow initiation safeguards in the relevant chapters.

### Security and deployment

Use authenticated communication, least-privilege authorization and explicit trust boundaries.

Evaluate X.509 device certificates and AWS IoT policies for managed device connectivity.

ECS Fargate, RDS, ALB, VPC and Terraform remain candidate infrastructure technologies.

Redis is introduced only when justified by demonstrated requirements.

Start local using appropriate development dependencies, including a local MQTT broker where necessary.

Local MQTT testing does not establish AWS IoT Core compatibility or cloud security guarantees. Validate managed service behavior separately.

Do not expose insecure services or provision chargeable cloud infrastructure without explicit learner approval.

### Capacity and performance targets

The following are design targets, not verified achievements:

- 5,000 simulated connected devices.
- Heartbeat interval of 30 seconds.
- Approximately 100 engineer-initiated diagnostic requests per day.
- Synthetic diagnostic artifacts ranging from 1 MB to 100 MB.
- P95 business API latency below 300 ms under a documented workload.
- 20,000 simulated devices as a stretch experiment.
- 99.9% availability as an aspirational SLO.

Telemetry frequency, payload size, retention, automated workflow volume and ingestion performance targets must be established through documented capacity planning.

All performance and scalability claims require reproducible evidence.

### Scope exclusions

The following are outside the current implementation scope unless explicitly approved through a specification amendment:

- Custom device connectivity gateway.
- Automatic device registration.
- Automated diagnostic interpretation.
- Permanent retention of every heartbeat.
- Java-based services.
- Kubernetes.
- Apache Kafka.
- Self-managed full PKI infrastructure.
- Real medical devices, patient data and clinical workflows.

### Documentation and engineering evidence

Use a minimal CLI, Swagger/OpenAPI and a MkDocs documentation website.

Maintain architecture decision records, versioned communication contracts, automated tests, failure experiments, performance evidence and reproducible Git checkpoints.

All choices not locked by an accepted ADR remain proposals.

Do not invent measured results, claim unsupported production readiness or claim regulatory compliance.
