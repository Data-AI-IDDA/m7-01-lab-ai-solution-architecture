# JUSTIFICATION — Real-Time Fraud Scoring

## Serving Pattern: Online (Synchronous)

The scenario mandates a decision **before the user sees payment confirmation**, with a p95 latency budget of **80 ms end-to-end**. This rules out batch and streaming patterns immediately:

- **Batch** is eliminated because scores are pre-computed on a schedule — a transaction submitted one second after the last batch run would receive a stale score or no score at all.
- **Streaming** (event-driven, async) is eliminated because the payment app needs a *synchronous response* on the critical path. Async pipelines like Flink or Spark Structured Streaming introduce fan-out complexity and make it difficult to guarantee sub-100 ms tail latency.

**Online synchronous inference** is the only pattern that satisfies "score this transaction *right now* before I confirm it." The Fraud Scoring Service receives the transaction payload, fetches enriched features from a low-latency Feature Store, calls the Model Server, and returns a decision — all within the 80 ms window.

The offline layer (Kafka → Feature Pipeline → Training) still exists but is decoupled from the hot path. It refreshes features asynchronously and retrains the model on a cadence, without blocking any live transaction.

---

## Where Inference Runs: Cloud

Inference runs entirely in the **cloud** (e.g., AWS us-east-1 or GCP us-central1), co-located with the Feature Store and Score Log. Reasons:

- The fraud model requires **account history and device fingerprint** — multi-gigabyte lookup tables that cannot reasonably live at the edge.
- The payment app backend (not the mobile client) calls the scoring service, so the hop is datacenter-to-datacenter, not mobile-to-cloud. Network RTT is well under 10 ms within the same region.
- A cloud deployment allows **horizontal auto-scaling** during the 300 tx/s peak without the operational overhead of managing edge nodes.

An edge pre-filter (lightweight rule engine on the app server) is a valid *future* optimization for obvious fraud signals (e.g., impossible geography), but it is out of scope for v1.

---

## Latency, Throughput, and Cost Targets

| Dimension | Target | Priority |
|-----------|--------|----------|
| **Latency** | p95 ≤ 80 ms end-to-end | **Optimize** — hard SLA, user is staring at the screen |
| **Throughput** | ≥ 300 tx/s peak, ≥ 1,000 tx/s headroom | **Optimize** — must not drop transactions |
| **Cost** | GPU inference budget capped; use CPU-optimized instances unless latency demands GPU | **Budget constraint** |

The **latency budget breakdown** allocates roughly: 5 ms API gateway + auth, 10 ms Feature Store lookup (Redis p99), 30 ms model inference, 10 ms Decision Engine + response serialization = ~55 ms, leaving 25 ms buffer for GC pauses and network jitter.

Cost is managed by: (a) quantizing the model to INT8 to fit on CPU inference nodes, (b) using spot/preemptible instances for offline training, and (c) tiering the Feature Store — hot features in Redis, cold history in DynamoDB with a read-through cache.

---

## Fallback When the Model Is Unavailable or Wrong

**Model unavailable (serving outage):** The Decision Engine falls back to a **rules-based scorer** — a static decision tree (velocity checks, blocklist lookups, impossible-geography) that runs in < 5 ms with no external calls. This degrades precision (more false positives / negatives) but keeps the payment flow alive. SLA target for fallback: < 30 seconds of full degradation before auto-recovery or PagerDuty escalation.

**Model wrong (high false positive rate):** The Score Log captures every decision alongside eventual ground-truth labels (chargebacks, manual reviews). The Monitoring Service computes precision/recall on a 24-hour rolling window. If precision drops below threshold, an alert fires and the team can roll back to the previous model version via the Model Registry with a single CLI command — no redeployment required.

**Step-up auth as a safety valve:** The three-action design (block / allow / step-up-auth) means borderline scores trigger an SMS/biometric challenge rather than a hard block. This reduces user friction from false positives while still protecting against fraud — a deliberate product decision that makes the model's error surface more forgiving.
