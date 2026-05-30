# ADR 0001: Score all accounts weekly, not daily

## Context

The sales team consumes a ranked churn list every Monday morning and works from it throughout the week. No downstream system (CRM dashboard, outreach playbooks) reads or acts on a refreshed score between Monday and the following Monday. Feature engineering requires 30/60/90-day rolling aggregations over raw event data, making each full scoring run non-trivial in compute and query cost.

## Decision

We will run the batch scorer once per week on a Monday 03:00 UTC cron schedule. The score store will hold the current week's output plus 52 weeks of history. No intra-week refresh will be implemented unless a downstream consumer with an explicit SLA requires it.

## Alternatives rejected

- **Daily scoring:** Doubles or triples annual compute cost with no identified business consumer. The sales team's outreach cycle operates on a weekly cadence; a Monday score is not stale by Tuesday. Rejected until a daily consumer is named.
- **Event-triggered scoring (score an account when a significant event occurs):** Requires an always-on feature serving layer and real-time event ingestion pipeline. Significantly higher operational complexity. Rejected because the business impact of a same-day score vs. a Monday score is unproven and the infrastructure cost is disproportionate.
- **Real-time online scoring:** Appropriate only if a user-facing surface needs a score within milliseconds of a request. No such surface exists in this scenario. Rejected.

## Consequences

- **Positive:** Simple, low-cost, reliable. A single cron job with a five-hour window is easy to monitor, retry, and reason about. Spot instances can be used, reducing compute cost by ~70%.
- **Positive:** Feature engineering can use simple batch SQL over the warehouse; no streaming aggregation layer required.
- **Negative:** Accounts that churn mid-week between Monday scores are invisible to the system until the following Monday. The maximum scoring lag is six days.
- **Negative:** A high-profile customer showing sudden churn signals on Wednesday will not surface in the dashboard until the following Monday unless a manual re-score is triggered by the sales team.

## Revisit if

A downstream team identifies a concrete business case — with quantified revenue impact — for acting on a churn signal within 24 hours rather than waiting until Monday.
