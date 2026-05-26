# JUSTIFICATION — Real-Time Fraud Scoring (Scenario A)

## Serving Pattern: Streaming

I chose **streaming** (event-driven, sub-second inference) rather than online REST or batch.

The scenario specifies 300 transactions/second at peak and a p95 latency budget of 80 ms end-to-end. The user is staring at a payment confirmation screen — every millisecond of perceived delay erodes trust and conversion. A synchronous REST call would work for latency, but fraud scoring is not a request/response interaction initiated by the user: it is a side-effect triggered by a payment event. The natural model is an event bus (Kafka). The scoring service consumes each transaction event, enriches it with features from low-latency stores, scores it, and emits a decision — all within the 80 ms window. This also makes the system resilient: if the scoring service is slow, Kafka absorbs back-pressure without the upstream payment service timing out.

Batch is ruled out immediately: the scenario requires a decision *before* the user sees confirmation. A weekly or even hourly batch run produces a stale risk score, not a per-transaction decision.

An online REST API (synchronous HTTP) is viable but inferior here. Fraud scoring must join live enrichment signals (account velocity in the last 60 seconds, device fingerprint from the last 10 transactions). With a REST pattern, those joins happen inside the request and are harder to cache. With streaming, the enrichment service can pre-materialise a feature vector in Redis before the scoring call, decoupling enrichment latency from scoring latency.

## Inference Location: Cloud

Inference runs **in the cloud**, specifically in a managed container (e.g. ECS / GKE) co-located with the Redis feature stores.

Edge is not applicable here: there is no client device performing the inference. The payment app sends the event to a backend service; the decision is made server-side before the confirmation is returned to the app. Moving inference to the device would expose model weights to adversarial users (the exact people we are trying to detect fraud from) and would make feature enrichment (account history, velocity) impossible without a round-trip to a backend store anyway.

## Latency, Throughput, and Cost Targets

| Metric | Target | Priority |
|---|---|---|
| **Latency (p95)** | ≤ 80 ms end-to-end | **Optimize** |
| **Throughput** | ≥ 300 TPS sustained, ≥ 500 TPS burst | **Optimize** |
| **Cost** | ≤ $X/month (budget TBD by finance) | **Budget constraint** |

The two optimisation targets drive concrete choices: warm model replicas (no cold start), pre-materialised feature vectors in Redis, ONNX Runtime for fast inference. Cost is the budget: we accept that keeping 3–5 always-warm replicas is more expensive than spot/serverless inference, because cold starts would blow the 80 ms budget.

## Fallback When the Model Is Unavailable or Wrong

**Model unavailable (service crash, deployment in progress):**  
The Decision Engine falls back to a **rules-based scorer**: hard-coded velocity limits (e.g. > 5 transactions in 60 s → step-up auth), country-risk tiers, and amount thresholds. This produces higher false-positive rates but zero unreviewed transactions slip through. The Kafka consumer retries for up to 10 seconds before triggering fallback.

**Model wrong (high false-positive rate detected in monitoring):**  
The monitoring service tracks precision on confirmed fraud labels (T+48 h join). If precision drops below 0.70 for two consecutive hours, an alert pages the on-call ML engineer. The Decision Engine can be reconfigured to raise the block threshold (e.g. from 0.70 to 0.85) without a model redeployment, accepting more risk in exchange for fewer false blocks while a retrained model is prepared.

**Model produces unexpected output (NaN score, out-of-range value):**  
The Scoring Service validates every prediction. Any score outside [0, 1] or any response exceeding 60 ms internal budget triggers a fallback to the rules scorer for that single transaction and emits a structured error log.
