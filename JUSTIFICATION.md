# JUSTIFICATION.md — Scenario B: Weekly Churn Predictions

## Serving Pattern: Weekly Batch

I chose **weekly batch serving**. The scenario draws three explicit constraints
that make this the only defensible choice:

> *"the underlying score only needs to refresh weekly"*
> *"delivered every Monday morning"*
> *"the team will revisit the list throughout the week"*

The business consumer — a sales team — acts on one ranked list per week.
Online serving (a REST model endpoint scoring accounts on demand) would require
an always-on model server, a low-latency feature store (Feast + Redis), and cache
warming — adding roughly $3,000/month in infrastructure for zero user-visible
benefit. The sales team does not need a risk score that updates between Monday
and Friday; they need a reliable, accurate list every Monday at 09:00.

Streaming (Kafka + Flink real-time feature joins) solves a freshness problem
that does not exist in this scenario. Churn is a lagging signal: meaningful
risk changes emerge from weeks of declining usage, shrinking seat utilisation,
and accumulating support tickets — not from sub-second event streams.

## Where Inference Runs: Cloud (AWS EMR Spark — Transient)

This is a backend batch job with no human-facing latency requirement. The
feature matrix (120 k rows × ~100 columns ≈ 48 MB dense) and model (XGBoost,
~50 MB) fit comfortably on a single `m5.2xlarge` EMR cluster. The cluster
provisions at 02:00 UTC, completes scoring in ~45 minutes, writes results to
Postgres, and **terminates** — there is no standing compute cost.

Running cloud-side gives direct access to Snowflake (feature source) and S3
(feature store) without cross-environment data sync overhead. Edge deployment
adds a data-sync problem and provides no latency benefit for a batch job.

## Latency, Throughput, and Cost Targets

| Dimension | Target | Role |
|-----------|--------|------|
| Job wall-clock time | < 2 hours (complete by 04:00 UTC) | **Budget** — must clear before 09:00 standup |
| Compute cost per run | < $12/week (< $625/year) | **Optimize** — transient cluster, right-sized |
| Churn miss rate (false negatives) | < 15% | **Optimize** — missed save = lost ARR |
| Score freshness | Weekly | *Accepted constraint* — set by the business, not optimised |

I am optimising for **cost** and **recall**. Freshness is not a variable —
it is fixed by the business requirement. The 2-hour job window is the budget
constraint: it is hard-coded by the business rhythm (Monday standup at 09:00
UTC), not by model latency.

A false negative (missing a churning account) costs more than a false positive
(flagging a healthy account for outreach). The outreach team would rather call
an unnecessary account than miss a $48k ARR renewal.

## Fallback Strategy

**Scoring job failure (after 3 Airflow retries):**
Serve last week's scores from the Prediction Store. Every row carries a
`scored_at` timestamp; the CRM dashboard shows a `⚠ Scores may be outdated`
banner when `score_age_days > 8`. Outreach playbooks are configured to hold
new enrolments until fresh scores land. A PagerDuty alert fires to the
ML team's on-call rotation.

**Champion model degraded (AUC < 0.68 on latest evaluation):**
Promote the challenger model from MLflow if one exists. If no challenger is
available, serve the degraded model's scores with `model_confidence: LOW`
flagged in every API response; the CRM renders a secondary warning on the
risk tier badge. The ML team is alerted for same-day triage.

**Feature pipeline misses its SLA:**
The scoring job detects missing feature partitions at read time and aborts
cleanly with a non-zero exit code. Airflow alerts on-call. Last week's scores
remain live in the Prediction Store. This is preferable to scoring with stale
or null-imputed features and silently producing bad risk ranks.

**Prediction Store unreachable:**
The CRM falls back to a static CSV written to S3 alongside every scoring run
(`s3://ml-outputs/churn/latest.csv`). This path is polled by the dashboard
as a secondary data source.
