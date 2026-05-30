# Justification — Weekly Churn Prediction (Scenario B)

## Serving pattern: batch

The scenario states two concrete facts that determine the pattern before any design work begins: the ranked list is consumed "every Monday morning," and the underlying score "only needs to refresh weekly." There is no business consumer that reads a score between Monday and the following Monday. This eliminates online and streaming as candidates — both carry real costs (always-on infrastructure, low-latency feature serving, complex state management) that would buy nothing here, because the CRM dashboard and outreach playbooks are not waiting on a sub-second response. A cron-triggered batch job that runs once per week, scores all 120,000 accounts in a single pass, and writes results to a score store is the correct and sufficient pattern.

The batch choice also aligns with the feature engineering requirements. Meaningful churn signals — 30/60/90-day rolling activity windows, seat utilisation trends, support ticket velocity — are inherently retrospective aggregations over weeks of history. Computing these features on-demand for a streaming or online path would require either a complex real-time aggregation layer or pre-materialised rolling windows kept fresh continuously. In batch, a weekly Spark job computes all features in one pass over the source tables with no additional infrastructure.

## Where inference runs: cloud batch compute

Inference runs in cloud batch compute (e.g. a scheduled job on Spark or a simple Python process on a cloud VM). There is no edge case here: the model consumers are internal sales tools, not a mobile app or latency-sensitive user-facing surface. The model itself (a gradient-boosted tree over ~40 tabular features, scoring 120k rows) completes in under five minutes on a single medium-sized machine. Edge inference would add deployment complexity with no latency benefit.

## Latency, throughput, and cost targets

**Throughput target (optimise):** All 120,000 accounts scored and written to the score store before 08:00 Monday local time for the sales team. The batch window opens at 03:00 UTC Sunday night, giving a five-hour budget. At 120k accounts with ~40 features each, the scoring step is I/O-bound on feature reads, not compute-bound on inference. A single worker completes inference in under two minutes; the remaining window is consumed by feature extraction and score store writes.

**Cost target (optimise):** The job runs once per week. Provisioning a persistent serving endpoint (as online inference would require) for a consumer that reads scores once a week would be wasteful. Spot or preemptible instances for the batch job reduce compute cost by 60–80% versus on-demand, with no availability risk because the five-hour window tolerates a single retry.

**Latency (budget, not optimised):** End-to-end pipeline latency — from feature extraction start to scores available in CRM — must complete within the five-hour window. No tighter SLA exists. "Monday morning" is the SLA; sub-minute inference latency is irrelevant.

## Fallback when the model is unavailable or wrong

**Model unavailable (pipeline failure):** The score store retains the previous week's scores. The CRM dashboard continues to display last week's ranked list with a staleness banner. Outreach playbooks that trigger on score thresholds are paused until the current week's scores are written. A PagerDuty alert fires if the score store has not been updated by 07:00 Monday.

**Model wrong (silent degradation):** Monitoring compares the current week's predictions against the previous week's actuals (accounts that churned). If rolling AUC on the holdout set drops below 0.72 or the predicted score distribution shifts significantly (KS statistic > 0.05), a retrain is triggered automatically. Sales managers are notified of the anomaly. A rule-based fallback — rank accounts by trailing 30-day login decline — is available as a hard-coded alternative if the model is demoted from the registry.
