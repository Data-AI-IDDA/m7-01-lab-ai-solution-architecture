# ADR 0001: Use Kafka-based streaming inference rather than a synchronous REST API for fraud scoring

## Context

The fraud scoring system must make a block/allow/step-up decision on every payment transaction within 80 ms p95. Each decision requires joining the raw transaction with live account-velocity features and device fingerprint data held in Redis. The volume is ~300 TPS sustained, 500 TPS burst.

## Decision

Inference is triggered by consuming a Kafka topic rather than by a direct HTTP call from the payment service. The payment service publishes a `transaction.created` event and polls a decision store (Redis key, TTL 30 s) for the result. The scoring service consumes from Kafka, fetches features from Redis, scores with ONNX Runtime, and writes the decision back to Redis. End-to-end latency target is 80 ms p95; internal scoring budget is 40 ms, leaving 40 ms for Kafka delivery + Redis round-trips.

## Alternatives rejected

- **Synchronous REST (payment service calls scoring service directly):** Straightforward to implement, but couples the payment service's response time to the scoring service's availability. A GC pause or deploy restart in the scoring service immediately propagates to the payment confirmation screen. Back-pressure management requires circuit breakers and retries that are operationally more complex than a Kafka consumer group with lag monitoring.

- **Batch scoring (pre-score accounts, not transactions):** Eliminates per-transaction latency entirely but cannot score a novel transaction against real-time velocity features. A fraudster making their first transaction on a compromised account would not appear on any pre-scored list.

- **Online API with feature pre-fetch sidecar:** Viable, but adds a second network hop inside the request path and requires the payment service to manage the sidecar contract. Kafka naturally decouples the enrichment and scoring steps into separate, independently scalable services.

## Consequences

- The payment service cannot receive a synchronous fraud decision; it must poll Redis or subscribe to a `fraud.decision` topic. This adds ~5 ms of polling overhead and requires the payment service to handle the case where a decision has not yet arrived (default: allow with enhanced monitoring).
- Kafka becomes a hard dependency. Kafka outage means the scoring pipeline stops. Mitigation: the payment service falls back to the rules-based scorer if the Redis decision key is absent after 10 ms.
- Consumer group lag becomes the primary operational metric. An SLA breach (p95 > 80 ms) is most often diagnosed as consumer lag, not model latency. The team must instrument and alert on consumer lag, not just HTTP response time.
- Replay is free: any Kafka partition can be rewound to backfill missing predictions or re-score transactions with a new model version without touching the payment service.

## Revisit if

Re-evaluate this decision if the payment service migrates to a gRPC-first internal RPC framework with streaming support, making a direct bidirectional stream cheaper than the Kafka + Redis poll pattern, or if transaction volume drops below 50 TPS and the operational overhead of Kafka is no longer justified.
