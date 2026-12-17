# ADR-003: Work queues and telemetry streams

Status: Accepted by learner; implementation and validation pending.

## Context
Artifact validation and continuous telemetry have different consumption semantics.

## Decision
SQS for validation work; IoT Rules to Kinesis for telemetry with independent storage and condition consumers. Rules invoke authorized backend contracts with idempotency and business invariants. SNS/EventBridge only when justified; exact S3 notification topology deferred.

## Alternatives and consequences
Queues suit competing workers; streams support independent replay and partition ordering with retention/checkpoint complexity. No permanent heartbeat retention; validate costs, duplicates and replay.
