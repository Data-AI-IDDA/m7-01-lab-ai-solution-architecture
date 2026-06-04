# JUSTIFICATION — Weekly Churn Predictions (Scenario B)

## Serving pattern: Batch

The scenario explicitly states the score "only needs to refresh weekly" and that the deliverable is a ranked list delivered "every Monday morning." There is no real-time trigger — the downstream consumers are a CRM dashboard (a human reads it) and outreach playbooks (asynchronous sequences). Online inference would add infrastructure cost and operational complexity for zero business benefit: a salesperson acting on a Monday score at 2 PM Wednesday does not need the score to have been computed at 2 PM Wednesday.

The account volume (~120,000) is well within a single Spark or DuckDB batch job completing in under an hour on modest hardware. That timeline comfortably fits a Sunday-night window before Monday morning consumption.

**Pattern chosen: weekly batch scoring, offline feature pipeline, read-only online path.**

## Where inference runs: cloud batch

Inference runs in a managed cloud batch environment (e.g., AWS Batch, Databricks Jobs, or a scheduled Spark cluster). There is no edge component. Reasons:

- The model consumes account history and usage signals that live in the data warehouse — a cloud-side join. Sending 120k accounts' worth of feature data to an edge is pointless.
- The batch window (Sunday night) removes any latency pressure. Cold-start time for a cluster is acceptable.
- A managed batch runner gives autoscaling, logging, and cost-per-run visibility without running a persistent serving endpoint.

## Latency, throughput, and cost targets

| Target | Value | Priority |
|---|---|---|
| Scoring job wall-clock time | ≤ 2 hours (Sunday night window) | **Optimize** |
| CRM read latency (p95) | ≤ 500 ms (simple SQL read against predictions table) | **Optimize** |
| Scoring compute cost | ≤ budget ceiling per week | Named constraint |

Throughput (120k accounts/week) is not the binding constraint — it falls naturally within any reasonable Spark or pandas+sklearn pipeline. Cost is the budget: we are not optimizing for the cheapest possible run, but we name it as the ceiling that rules out, e.g., running daily without business justification.

## Fallback strategy

**Model unavailable (scoring job fails):** Serve last week's scores with a staleness flag visible in the CRM dashboard. Sales team continues outreach based on week-old data — still better than nothing, and churn risk doesn't change overnight. An alert fires to the ML team immediately.

**Model wrong (score quality degrades):** The monitoring service tracks Population Stability Index (PSI) against the training distribution weekly. If PSI exceeds threshold, the model is flagged and a retrain is triggered before next Monday's job. Outreach playbooks include a human review step for the top-decile accounts precisely because automated actions have downstream cost (sales effort, potential churn of false positives).

**Score threshold miscalibrated:** The predictions table exposes raw probability scores, not just a binary flag. CRM users and playbook rules consume the score directly — threshold tuning is a config change, not a model redeploy.
