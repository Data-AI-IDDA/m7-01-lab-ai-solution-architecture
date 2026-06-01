# ADR 0001: Use streaming enrichment + Online Feature Store for real-time scoring

## Context
We must score ~300 transactions/sec with p95 latency ≤ 80 ms and require recent account history and device fingerprint during inference. This forces a low-latency path for feature retrieval and enrichment.

## Decision
We will implement a streaming enrichment pipeline that writes/upserts features into an Online Feature Store (low-latency key-value store) and serve inference from an online predictor that performs feature lookups synchronously. The Online Feature Store is the canonical low-latency store for serving features to the predictor.

## Alternatives rejected
- Precompute all features in batch and serve from a read-only store: rejected because batch cannot guarantee up-to-the-second device fingerprints and recent behavior required for fraud signals.
- Edge-only inference with local caches: rejected because cross-account joins, global device intelligence, and legal audit trails require centralized data and control.

## Consequences
- Commits us to operational complexity: maintain stream processing, low-latency feature store, and strong consistency guarantees for critical keys.
- Higher infra cost on the critical path (hot caches, pre-warmed inference instances) to meet p95 latency.
- Allows fast feedback loop: online metrics and drift can trigger retraining quickly since production features reflect live behavior.

## Revisit if
- Transaction volume falls by an order of magnitude or latency tolerance relaxes (e.g., p95 > 500 ms), making batch or hybrid approaches affordable.
