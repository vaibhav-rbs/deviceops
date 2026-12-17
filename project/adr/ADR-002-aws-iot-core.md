# ADR-002: Managed device connectivity

Status: Accepted by learner; implementation and validation pending.

## Context
Need authenticated device connectivity and reconnect behavior.

## Decision
AWS IoT Core exclusively; Go MQTT/TLS simulator, X.509 and topic policies; direct AWS integration from 04, no local broker or custom gateway. PostgreSQL owns business lifecycle and durable jobs; observed presence is not proof. Spending approval before provisioning.

## Alternatives and consequences
Custom gateway offers control but adds connection operations; local broker aids offline integration but does not validate AWS policies. Use local unit test doubles; real integration mandatory. Cost, quotas and security require validation.
