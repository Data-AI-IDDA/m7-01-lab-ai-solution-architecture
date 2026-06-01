# JUSTIFICATION — Real-time Fraud Scoring (Scenario A)

Serving pattern: Online streaming + low-latency online inference

Chosen pattern and why:
The scenario requires scoring every transaction before the user sees confirmation ("before the user sees confirmation") and specifies ~300 transactions/second peak with a p95 latency budget of 80 ms. These constraints demand an online, streaming serving pattern: transaction events must be ingested, enriched with recent account history and device fingerprint, and scored synchronously within the user-visible request path. A pure batch pattern would not meet the latency requirement; a cloud-only batch-precompute approach cannot guarantee up-to-the-second device fingerprints or recent behavioral signals.

Where inference runs:
Inference runs in the cloud (regionally close to the API ingress). Cloud-hosted online predictors (autoscaled GPU/CPU instances or serverless inference endpoints) are chosen because they provide horizontal scalability to handle bursty peaks (300 TPS p95) and simplify model deployment and observability. Edge inference is unsuitable because account history and device fingerprint require access to centralized stores and cross-session joins.

Targets (optimize two, budget one):
- Optimize: latency (primary) — p95 ≤ 80 ms end-to-end for user-facing transactions.
- Optimize: accuracy / false positives tradeoff (secondary) — minimize false accepts given legal and financial exposure.
- Budget: cost — accept higher infra cost for low-latency critical path, cap monthly infra spend for inference to a pre-agreed budget.

Operational choices to meet targets:
- Online Feature Store for low-latency feature lookup (memcached / Redis-backed store with strong consistency for latest account features).
- Stream enrichment (Kafka + enrichment service) to compute session/device-derived features quickly and populate the Online Feature Store.
- Autoscaling inference cluster with pre-warmed instances, request queuing, and tight timeouts to maintain p95 budget.

Fallback and safety:
If the model is unavailable or returns an error, fall back to a deterministic rule-based policy that errs on the side of safety (e.g., conservative step-up authentication or temporary block for high-risk patterns). For degraded connectivity to the Online Feature Store, the predictor will use a reduced feature set (graceful degradation) and increase conservative thresholds. All fallbacks are logged and surfaced to monitoring to measure the business impact.

Why this balances trade-offs:
The design prioritizes latency and accuracy at the cost of operational complexity and some additional infrastructure cost. Given that decisions have direct financial and legal impact (payments), safety and low latency outweigh minimal cost savings from purely batch approaches.
