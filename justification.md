# Justification — Real-Time Fraud Scoring

This system uses an **online serving pattern with streaming ingestion** because the business requirement is real-time decision-making during payment confirmation. The scenario explicitly states a peak load of approximately 300 transactions per second and a p95 latency budget of 80 ms end-to-end. Since the user is actively waiting for confirmation, fraud inference must happen synchronously inside the payment request path.

Batch inference is not suitable because fraud risk depends on the current transaction context, recent account activity, and device fingerprint information. Scores generated hours earlier would be stale and ineffective against rapidly changing fraud behavior. A streaming architecture is also required because transaction events must continuously feed monitoring, feature freshness, and retraining workflows.

Inference runs in the cloud rather than on-device. Fraud models require access to centralized account history, shared device intelligence, and cross-user behavioral patterns that cannot reliably exist on mobile devices. Cloud inference also simplifies model deployment, rollback, governance, and monitoring. The architecture therefore uses a centralized low-latency model serving layer backed by an online feature store.

The system optimizes primarily for:

1. Latency
2. Accuracy

Cost is the constrained budget.

The latency target is p95 under 80 ms end-to-end. A practical allocation would be:

* API and routing: 10 ms
* Feature lookup: 20 ms
* Model inference: 20 ms
* Decision logic and response: 10 ms
* Buffer for network jitter: 20 ms

Throughput targets support 300 TPS peak with horizontal autoscaling for the scoring service and model server.

An online feature store is necessary because fraud detection depends on fresh transactional features such as:

* recent failed payments
* velocity checks
* account spending spikes
* device reputation

The feedback loop is critical. Prediction logs and confirmed fraud outcomes feed monitoring and drift detection systems. When model precision degrades or feature drift exceeds thresholds, retraining pipelines generate updated models and push them through the model registry before deployment.

Fallback behavior is essential because payment systems cannot simply stop operating if the model becomes unavailable. If the model server fails or exceeds timeout thresholds, the system falls back to a rules-based risk engine using deterministic heuristics such as:

* transaction amount thresholds
* geographic anomalies
* blacklisted devices
* velocity rules

If confidence is low or features are incomplete, the transaction is routed to “step-up authentication” rather than automatically blocked. This reduces false positives while maintaining fraud protection.

This design balances strict latency requirements with operational reliability and model governance while maintaining a clear retraining and monitoring lifecycle.
