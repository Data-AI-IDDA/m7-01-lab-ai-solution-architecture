# JUSTIFICATION — Real-Time Fraud Scoring Architecture

## Scenario chosen: A — Real-Time Fraud Scoring (Payments App)

---

## 1. Serving Pattern: Online Inference with Offline Feature Pre-computation

**Pattern chosen: Online inference (synchronous REST) + nightly batch feature refresh.**

The scenario specifies two hard constraints that make this the only viable pattern:

- **p95 latency ≤ 80 ms end-to-end.** The user is staring at a payment confirmation screen. Any latency beyond 80 ms degrades perceived checkout speed and risks cart abandonment. This eliminates pure batch scoring (scores would be hours stale) and eliminates streaming-only approaches where feature join latency is unpredictable.
- **300 transactions/second at peak.** This is throughput a single well-sized ONNX Runtime instance can handle (~2,000 rps on a c5.2xlarge for a 50-feature gradient-boosted model), so we do not need a distributed inference cluster — four replicas behind a load balancer is sufficient headroom.

The pattern is **not** pure online feature computation. Account history (rolling 30-day spend velocity, past dispute count) and device fingerprint cannot be computed in real-time within the latency budget — a live Postgres query over 18 months of transactions would easily consume 50–100 ms alone. Instead, those features are pre-computed nightly by a Spark pipeline, written to DynamoDB, and synced into Redis. At score time, the Feature Server retrieves the feature vector from Redis in under 5 ms, keeping the hot path well within budget:

```
API Gateway (2 ms) + Redis lookup (5 ms) + ONNX inference (20 ms) + Decision Engine (2 ms) = ~29 ms p50
                                                                                              ~65 ms p95
```

The 15 ms of headroom above p95 absorbs network jitter and tail latency spikes.

---

## 2. Where Inference Runs: Cloud (AWS, same region as payments backend)

Inference runs in the **cloud, co-located with the payments API** — same AWS region (us-east-1), same VPC. Edge inference was considered and rejected (see ADR). Cloud inference gives us:

- Centralized model updates: swapping a model version in the registry propagates to all four scoring replicas without touching client devices.
- Access to the Feature Server (Redis): the full feature vector lives in a cloud-side cache; replicating it to edge nodes would require a nightly sync of potentially hundreds of gigabytes of account state.
- Compliance: the feature vector includes account history that is subject to PCI-DSS scoping; keeping it server-side is the safe default.

---

## 3. Latency, Throughput, and Cost Targets

| Metric | Target | Priority |
|---|---|---|
| **p95 end-to-end latency** | ≤ 80 ms | **Optimize** (hard requirement) |
| **Throughput at peak** | ≥ 300 rps | **Optimize** (must not drop requests) |
| **Training compute cost** | Weekly Spark job ≤ $200/run | Budget (not primary concern) |

We optimize latency and throughput. Training cost is a budget constraint, not a design driver — the model is retrained weekly at most, so even a 4-hour Spark job on a 20-node cluster is negligible on a monthly basis compared to serving infrastructure.

---

## 4. Fallback Strategy

The system has two failure modes and explicit fallbacks for each:

**Model unavailable (scoring service down or cold-starting):**
The Decision Engine falls back to a **deterministic rule set** — velocity rules maintained independently of the ML model (e.g., "block if > 5 transactions in 60 seconds from same device," "block if country mismatch with account history"). These rules run in the Decision Engine itself with no dependency on the scoring service. The fallback is degraded precision (more false positives) but zero false negatives of the "model offline → all transactions approve" variety.

**Model wrong (high false-positive rate detected in monitoring):**
If Evidently reports that precision on confirmed-fraud labels drops below 0.90 over a 7-day window, a Retrain Trigger fires an immediate out-of-cycle training job. In the interim, the Decision Engine's block threshold is raised automatically (from the default 0.5 to 0.7) via a feature flag, reducing false blocks at the cost of slightly higher fraud pass-through until a new model is promoted.

Both fallbacks are pre-configured and do not require an engineer to be paged at 3 AM to flip a switch.
