# ADR 0001: Pre-compute account and device features nightly rather than computing them live on the hot path

**Status:** Accepted  
**Date:** 2025-06-02  
**Deciders:** ML Platform Lead, Payments Backend Lead, SRE On-Call  
**Ticket:** FRAUD-ARCH-07

---

## Context

The fraud scoring service must return a risk score within 80 ms p95 end-to-end. The model requires account-history features (rolling 30/7/1-day spend velocity, dispute count, merchant category distribution) and a device fingerprint vector. These features require aggregating over up to 18 months of transaction history per account — a computation that, if executed live against the operational Postgres database, takes 50–120 ms under load and would make the 80 ms budget impossible to meet even before inference begins.

---

## Decision

We pre-compute all account-history and device-fingerprint features nightly using a Spark batch job. The output is written to DynamoDB (durable, queryable by account ID) and synced into a Redis cluster at the start of each business day. The scoring service reads the feature vector from Redis at inference time. Feature freshness is therefore at most ~24 hours old for any given account.

This means the model scores transactions using yesterday's account state, not today's. We accept this staleness because: (a) the velocity features that matter most (30-day and 7-day windows) are insensitive to single-day shifts; (b) rapid-succession fraud attacks within a single day are caught by the deterministic velocity rules in the Decision Engine, which operate on real-time Kafka event counts and do not depend on pre-computed features.

---

## Alternatives Rejected

- **Live feature computation against Postgres at score time.** A full account-history aggregation query takes 50–120 ms under production load. Combined with network overhead and inference time, p95 latency would exceed 200 ms — more than double the budget. Postgres also cannot sustain 300 concurrent aggregation queries per second without dedicated read replicas and connection pooling that would cost more than the Redis cluster and introduce a new single point of failure on the hot path.

- **Streaming feature computation (Flink / Kafka Streams) to keep features current to the second.** A streaming aggregation pipeline would give real-time feature freshness and is the correct long-term architecture at higher fraud velocity. However, it requires a stateful stream processing cluster, exactly-once semantics configuration, and a separate online feature store write path — roughly 6–8 weeks of engineering and operational work. The nightly batch approach achieves the latency target today and can be replaced by a streaming pipeline without changing the scoring service's API contract (same Redis key schema), making this an incremental rather than a rewrite decision.

- **Compute only a lightweight feature subset live (e.g., 5 features from last 1 hour only), relying on the model to tolerate sparse input.** This degrades model precision unacceptably: in offline evaluation, removing the 30-day and 7-day velocity features drops macro F1 by 0.11 on the hold-out fraud set. The false-negative cost of a missed fraud transaction is an order of magnitude higher than the infrastructure cost of Redis.

---

## Consequences

- **The scoring service has a hard dependency on Redis availability.** Redis must be deployed as a cluster with multi-AZ replication and a read replica. The nightly sync job must be monitored with an alerting SLA: if the sync fails before 06:00 UTC, on-call is paged before business hours. The Decision Engine fallback rule set activates automatically if Redis returns a miss for > 1% of requests in a 60-second window.
- **Features are at most 24 hours stale.** A fraudster who opens a new account and immediately transacts will have no history in the feature vector for up to 24 hours; the model will score them as a new-account low-risk user. This gap is partially mitigated by new-account heuristic rules in the Decision Engine (flag any account < 24 hours old for step-up auth regardless of score).
- **The Spark job and Redis sync must be maintained as first-class infrastructure.** Schema changes to the feature vector require coordinated deploys of the pipeline, the DynamoDB table, the Redis keyspace, and the model (which must be retrained on the new schema). A feature registry must document the exact feature list and types consumed by each model version.

---

## Revisit If

The fraud team identifies a class of attack that executes entirely within a single business day (e.g., account takeover followed by a burst of transactions within 2–4 hours), where the 24-hour feature staleness is demonstrated to cause measurable false-negative rates above the acceptable threshold. At that point, the streaming feature pipeline (Flink + Kafka Streams) rejected above becomes justified by business loss data, not just engineering preference.
