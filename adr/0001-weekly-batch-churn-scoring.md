# ADR 0001: Weekly batch scoring for churn ranks

## Context

Sales needs a ranked churn list for ~120,000 accounts every Monday morning, consumed by the CRM dashboard and outreach playbooks all week. The scenario caps score freshness at weekly—we must pick inference cadence and serving shape.

## Decision

Run **weekly batch scoring** every Sunday night: read a point-in-time **feature table** from the **data warehouse**, load the promoted model from the **model registry**, write ranked scores to the churn score store by Monday 6 AM. CRM dashboard and outreach playbooks read precomputed scores for seven days. No online inference in v1. On failure, serve the **fallback ranked list from the previous successful run**.

## Alternatives rejected

- **Daily batch scoring** — ~6.2M vs. ~624K inference rows/year. Reps revisit the same Monday list all week; daily re-ranks add pipeline ops and compute with no stated consumer.
- **Online inference API** — Needs always-on feature lookup and a model endpoint. CRM dashboard only needs fast reads of stored scores, not live `predict()` calls on 120K accounts.
- **Streaming on usage events** — Fits same-day rescue, but outreach playbooks here trigger from the weekly ranked list, not per-event. Adds a second serving path and harder fallback for no gain on the Monday deliverable.

## Consequences

- **Good:** One cron, one SLA, low cost (52 batch runs), stable ranks mid-week, clear `model_version` per account for audit.
- **Bad:** A Wednesday cancellation stays at last Monday's rank until the next weekly batch scoring run. CS may push for faster refresh; we handle urgent cases via rules overlay, not model re-run.
- **Ops:** Feature table must be reproducible at batch cutoff. Churn score store must keep the last good partition for fallback. **Monitoring** drift feeds a **retraining trigger**; **business feedback** rows in the warehouse become training labels.

## Revisit if

Product ships event-triggered outreach playbooks (e.g., call within 1 hour of usage drop) and accepts the infra cost—or an A/B test shows daily batch scoring materially improves save rate.
