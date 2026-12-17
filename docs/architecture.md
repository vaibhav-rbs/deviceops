# Architecture baseline — 01-AC03
Proposed target architecture; staged implementation per master. ADR-001–004 govern decisions.

## Context and trust boundaries
```mermaid
flowchart LR
  E[Authorized engineer] -->|HTTPS REST| B
  D[Go synthetic device] <-->|MQTT TLS X.509| I[AWS IoT Core]
  subgraph App["Application trust boundary"]
    B[FastAPI modular monolith]
    P[(PostgreSQL)]
    W[Python validation worker]
    C[Condition consumer]
    H[Historical consumer]
    B --> P
    W -->|Authorized result contract| B
    C -->|Authorized workflow API| B
  end
  subgraph AWS["Managed AWS resource boundary"]
    I
    S[(S3)]
    Q[SQS validation queue]
    K[Kinesis]
    T[(Timestream for InfluxDB target)]
    I -->|IoT Rules| K
    S -->|Object notification via justified topology| Q
  end
  B <-->|Authorized MQTT client| I
  B -->|Restricted upload/download authorization| E
  D -->|Restricted direct upload| S
  E -->|Authorized download| S
  Q --> W
  W -->|Read artifact| S
  K --> C
  K --> H
  H --> T
```
Engineer/device are separate untrusted actor boundaries; TLS and scoped credentials across interfaces. Backend issues upload authorization to device through authorized workflow contract (shown in sequence below). Worker and consumers have separate least-privilege identities; diagram groups application components logically, not a shared deployment mandate. Local application and PostgreSQL initially; real IoT Core from 04; cloud resources only after spending approval. S3/SQS emulator allowed for local artifact lab; no local MQTT broker.

## Ownership
| Owner | Authoritative data / responsibility |
|---|---|
| Registry/lifecycle module | Device identity, registration and activation; observed presence is not lifecycle authority |
| Diagnostics module | Job state/history, command IDs, idempotency, cancellation/expiry, durable dispatch and reconciliation |
| Artifact module | Artifact metadata, association, validation outcome and restricted access |
| Authorization/audit modules | Actor permissions and business audit records |
| PostgreSQL | Durable business data; module-owned tables and explicit in-process contracts |
| IoT Core | Authenticated connectivity and MQTT routing, not authoritative job state |
| Go simulator | Synthetic device behavior, local command deduplication within documented durability scope |
| S3 | Artifact bytes; no shared ACID transaction with PostgreSQL |
| SQS/validation worker | At-least-once validation work; worker reports via authorized contract, no direct writes to backend-owned tables |
| Kinesis | Retained telemetry stream, independent consumer checkpoints |
| Historical consumer / Timestream for InfluxDB | Historical measurements; target subject to validation |
| Condition consumer | Evaluate conditions and request authorized workflows; no direct business DB writes |

Shared PostgreSQL supports atomic cross-module invariants through explicit module contracts: lock device row consistently for schedule/deactivate, re-read conditions, enforce partial unique active-job constraint. No Redis initially. Outbox/inbox for reliable business events introduced in 08; not a claim of implementation. REST business APIs, MQTT device contracts, limited gRPC comparison in 05. Extract services only with demonstrated need.

## Offline diagnostic sequence
```mermaid
sequenceDiagram
  participant E as Engineer
  participant B as FastAPI diagnostics
  participant P as PostgreSQL
  participant I as AWS IoT Core
  participant D as Go device
  participant S as S3
  participant Q as SQS
  participant W as Validator
  E->>B: Authorized schedule + idempotency key
  B->>P: Lock device, check activation/active job, persist job and history
  P-->>B: Commit
  B-->>E: 202 + job ID/status URL
  Note over B,D: Device offline; backend may restart
  D->>I: Authenticate and reconnect
  I->>B: Authorized reconnect/readiness observation
  B->>P: Query and claim eligible durable pending command
  B->>I: Stable command ID + expiry
  I->>D: MQTT command
  D->>D: Check expiry and deduplicate
  D->>I: Business acknowledgement
  I->>B: Forward acknowledgement
  B->>P: Persist legal transition
  B->>I: Restricted upload authorization
  I->>D: Upload authorization
  D->>S: Direct artifact upload
  S->>Q: Object notification via justified topology
  Q->>W: Deliver validation work
  W->>S: Read and validate
  W->>B: Idempotent fenced validation result
  B->>P: Commit metadata and legal job outcome
  B-->>W: Durable result confirmed
  W->>Q: Acknowledge work
  E->>B: Query status and authorized download
  B-->>E: Validated artifact access
  E->>S: Download
```
Reconnect is a delivery trigger, not a guarantee; retry/reconcile pending claims even if observation is lost. MQTT transport ACK differs from business ACK. Duplicate delivery may repeat physical work unless device dedup is durable; do not claim exactly-once. Pending commands survive backend restart in PostgreSQL, not solely broker sessions. Cancel/complete race resolved by legal state transitions; possibly delivered work cannot be marked cancelled merely because a request was sent. Expiry enforced at device as well as dispatch. Worker lease/fencing rejects stale results; queue acknowledgement after durable outcome. Exact schemas, state matrix, notification routing and recovery timing deferred to relevant chapters.

## Telemetry workflow
```mermaid
sequenceDiagram
  participant D as Device
  participant I as IoT Core
  participant K as Kinesis
  participant H as Historical consumer
  participant T as Time-series target
  participant C as Condition consumer
  participant B as Backend
  D->>I: Synthetic measurement
  I->>K: IoT Rule
  par Independent storage
    K->>H: Read from own checkpoint
    H->>T: Retry-safe write
    H->>H: Checkpoint after durable effect
  and Independent condition evaluation
    K->>C: Read from own checkpoint
    C->>B: Authorized idempotent request if condition qualifies
    B-->>C: Durable outcome or business rejection
    C->>C: Checkpoint after safe outcome
  end
```
Replay and late-event handling must not create duplicate logical jobs. Rate safeguards and business invariants apply even for automated requests. Storage and rules failure/recovery independently tested in 17/18. No cloud feasibility or measured throughput claimed.
