# Justification — Real-time fraud scoring (Scenario A)

## Serving pattern: streaming

I chose streaming over batch or online for reasons grounded in the scenario
itself. The scenario states the system must "score every transaction for fraud
risk before the user sees confirmation" at "~300 transactions/second at peak"
with a "p95 latency budget of 80 ms end-to-end." That single sentence kills
batch: you cannot pre-compute scores for transactions that have not happened
yet. It also steers away from a pure online request/response API because the
trigger is not a user clicking a button — it is a transaction event firing on
an event bus. The moment a payment is initiated, an event enters the pipeline,
gets enriched with live account history and device fingerprint from the feature
store, is scored by the model, and a decision (allow / block / step-up auth)
is pushed to the downstream payment engine — all before the confirmation screen
renders. That is streaming: event in, enriched prediction out, no polling.

A rule engine pre-filter sits upstream of the model. Transactions matching
known-bad patterns (blocklisted device, impossible velocity) are rejected in
under 5 ms without touching the model. This protects the 80 ms budget for
ambiguous cases that actually need scoring.

## Inference location: cloud

Inference runs in the cloud. The scenario requires "account history and device
fingerprint" as model inputs — both are server-side signals. Fetching them from
an on-device model would require a network round trip anyway, eliminating the
only advantage of edge deployment. The fraud model is also retrained on a
weekly cycle as new chargeback labels arrive; pushing firmware-style updates to
millions of devices on that cadence is operationally unrealistic. Finally, the
80 ms end-to-end budget is achievable in cloud if the scoring service and
feature store are co-located in the same region — feature lookup stays under
10 ms, leaving 70 ms for network transit and inference.

## Latency, throughput, and cost

| Knob | Decision | Reasoning |
|------|----------|-----------|
| **Latency** | Optimise — p95 ≤ 80 ms | User is staring at a payment screen; every millisecond over budget is a visible stall |
| **Throughput** | Optimise — ≥ 300 TPS, 2× burst headroom | Scenario states 300 TPS peak; headroom covers flash sales and holiday spikes |
| **Cost** | Budget | Accept warm GPU replicas and a low-latency feature store; cost per prediction is secondary to the two constraints above |

## Fallback when the model is unavailable or wrong

**Model unavailable (timeout or crash):** The rule engine decision stands. If
the rule engine also fails, the system fails open — the transaction receives a
soft allow and is flagged for asynchronous analyst review. A hard block on
infrastructure failure would reject legitimate payments, which is a worse
outcome than a brief window of elevated fraud risk during an outage.

**Model wrong — false negative (fraud passes through):** Chargeback and dispute
signals are collected by the Label Collection service and fed back into the
Training Pipeline on the weekly retraining cycle. Monitoring tracks
false-negative rate against a set threshold; a spike above that threshold
triggers an out-of-cycle retrain rather than waiting for the next scheduled
run.

**Model wrong — false positive (legitimate transaction blocked):** The
step-up auth action (OTP or biometric challenge) acts as a soft barrier. The
user is challenged rather than hard-blocked, recovering most false positives
without analyst involvement and without silently passing fraud. Transactions
that fail step-up are then routed to the human review queue.