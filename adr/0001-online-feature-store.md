# ADR 0001: Use an Online Feature Store for Real-Time Fraud Scoring

## Context

Fraud predictions depend on fresh transactional behavior, account history, and device intelligence. The scoring service must return a decision within 80 ms p95 latency.

## Decision

We will use an online feature store synchronized from offline feature pipelines. The fraud scoring service will retrieve low-latency precomputed features directly from the online store during inference rather than computing features dynamically per request.

## Alternatives rejected

* Compute features directly from transactional databases during inference

  * Rejected because query latency and join complexity would violate the 80 ms budget.

* Batch-only feature generation

  * Rejected because fraud signals become stale within minutes and reduce detection quality.

* Fully stateless model inference

  * Rejected because the model requires behavioral context and historical transaction patterns.

## Consequences

* Enables low-latency inference with fresh behavioral features.
* Adds operational complexity due to synchronization between offline and online stores.
* Requires monitoring for feature consistency and training-serving skew.

## Revisit if

The business latency budget increases significantly or fraud detection no longer depends on near-real-time behavioral signals. 