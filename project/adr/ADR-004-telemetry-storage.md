# ADR-004: Historical telemetry storage

Status: Accepted by learner; implementation and validation pending.

## Context
Business state and time-series measurements have different access patterns.

## Decision
PostgreSQL for business state, S3 for artifacts, Kinesis for retained events, Timestream for InfluxDB target for historical telemetry subject to availability, cost and technical validation.

## Alternatives and consequences
PostgreSQL alone simplifies operations but may mix workloads; dedicated time-series store adds cost and operational complexity. No performance or availability claim; validate in 18; scope amendment if target unsuitable.
