# ADR-001: Modular monolith

Status: Accepted by learner; implementation and validation pending.

## Context
Need durable business invariants and incremental learning.

## Decision
Python/FastAPI modular monolith; registry, lifecycle, diagnostics, artifacts, authorization and audit with logical PostgreSQL ownership and explicit module contracts. Serialize cross-module invariants in transactions; no Redis initially.

## Alternatives and consequences
Independent microservices offer deployment, scaling and failure isolation but add network and consistency complexity. Shared deployment/scaling/failure domain accepted; extract only with evidence.
