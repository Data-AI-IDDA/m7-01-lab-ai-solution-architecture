## Task 2

# Justification — Weekly Churn Predictions (Scenario B)

## Serving pattern chosen: Batch

The scenario contains three constraints that, read together, make batch the only serving pattern worth defending.

First, the business cadence is weekly by definition. The sales team wants a ranked list delivered every Monday morning; they work that list throughout the week and the score does not need to change until the following Monday. There is no user or system waiting at a screen for a real-time response. A serving pattern whose entire value proposition is low response latency solves a problem this scenario does not have.

Second, the scoring population is fixed and large. Every week the same 120,000 accounts must be scored. An online endpoint called account-by-account would spend most of its time on network round-trips and cold-start overhead; a single Spark job loads the champion model once, runs vectorised inference across all 120k rows in a single pass, and writes the result set to Postgres in one transaction. The batch approach is not just cheaper — it is architecturally simpler and easier to test.

Third, both downstream consumers are pull-based readers of a pre-computed result. The CRM dashboard queries a ranked list; the outreach playbook system checks whether a score exceeds a threshold. Neither requires freshness measured in seconds or minutes. Both require the list to be *complete and correct* by Monday morning. That is a pipeline SLA, not a latency SLA, and batch pipelines are the right tool for pipeline SLAs.

A streaming pattern (Kafka + Flink + online feature store) would reduce the time between a signal and a score update from days to seconds. That capability has real value in scenarios where a human or automated system can act within that window — fraud detection, real-time personalisation, live monitoring. Here the downstream action is a sales rep sending a personalised email sequence that takes three to five business days to complete. A Tuesday score refresh that arrives after the rep has already begun outreach creates confusion, not advantage. Streaming solves a freshness problem that does not exist in this workflow.

## Where inference runs: Cloud

Inference runs entirely on cloud batch compute — a Spark cluster on a managed platform such as Databricks or EMR. The input data (CRM history, product usage telemetry, contract metadata) lives in a cloud data warehouse. Moving that data to an edge node or a local server would reverse the natural data gravity of the system and introduce unnecessary transfer costs and security surface. Training and batch inference share the same Spark configuration, which means there is one cluster type to right-size, one IAM policy to maintain, and one failure mode to monitor.

## Targets: what we optimise and what we budget

**Optimise for pipeline reliability and throughput. Accept compute cost as a fixed weekly budget.**

| Target | Value | Reasoning |
|---|---|---|
| Pipeline SLA | All 120k scores written by 05:00 UTC Monday | Sales team begins review at 08:00 local time; 3-hour buffer absorbs one full retry |
| Batch throughput | 120,000 accounts scored in under 90 minutes | Right-sized Spark cluster; leaves the retry window intact |
| Compute cost | One cluster, one run per week, auto-terminated on completion | No always-on model server; cost scales with data volume, not with traffic |

Latency in the request-response sense is not a target. The only latency that matters is total pipeline wall-clock time, and that is governed entirely by the 05:00 UTC SLA.

## Fallback when the model is unavailable or wrong

**Hard failure (pipeline does not complete):** The Score Store retains the previous week's scores indefinitely. The API adds a `score_generated_at` timestamp to every response so CRM users can see they are looking at week-old data. An automated alert pages the on-call engineer. The sales team proceeds with the prior list rather than receiving no list — a degraded experience, but not a broken one.

**Silent degradation (pipeline completes but model quality has dropped):** Evidently AI computes feature drift and output score distribution drift on every batch run. If the Population Stability Index on the output score column exceeds 0.2, a drift alert fires and the pipeline scheduler queues an out-of-cycle retrain job using the most recent ground-truth labels collected by the Outcome Collector. A new model is promoted to champion only if it beats the current champion on a held-out validation slice. This prevents a degraded model from silently persisting week after week without anyone noticing.

---
