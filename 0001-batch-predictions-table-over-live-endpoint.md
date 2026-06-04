# ADR 0001: Serve pre-computed batch scores via predictions table, not a live model endpoint

## Context
The churn system must deliver scores for ~120,000 accounts to a CRM dashboard and outreach playbook engine every Monday. We must decide whether the online read path calls a live model at request time or reads from a pre-computed predictions table written by a weekly batch job.

## Decision
We pre-compute all scores in a single weekly batch job (Sunday night) and write results to a predictions table in the data warehouse. The CRM dashboard and playbook engine read from that table via SQL or a thin API wrapper. No model is loaded or called at request time.

## Alternatives rejected

- **Live online inference endpoint (REST API per account lookup):** Adds a persistent, always-on serving layer with p99 SLA requirements, autoscaling, and model versioning complexity — none of which buys anything, because the score business consumers act on doesn't change between Monday and Friday. Cost and operational burden with no latency benefit to the user.
- **Daily batch refresh:** Doubles weekly compute cost. The sales team was not asked for daily cadence; outreach sequences launched Monday don't need a Tuesday re-score mid-flight. Revisit if the product team defines a concrete daily-refresh use case.
- **Streaming / micro-batch on CRM events:** Technically interesting but misaligned. The scenario's consumers plan a week of work from a ranked list — they are not reacting to individual account events in real time. Streaming infrastructure (Kafka, Flink) would be over-engineered for this access pattern.

## Consequences

- **Good:** No persistent serving endpoint to operate or scale. Scoring cost is a predictable weekly line item. CRM reads are fast (indexed SQL on a small table). Rollback is trivial — promote the previous week's predictions table.
- **Bad:** Scores are stale by definition. An account that triggers a strong churn signal on Wednesday won't appear in the ranked list until the following Monday. If the business later needs intra-week responsiveness, this architecture requires a new serving path.
- **Commits us to:** Rigorous Sunday-night job monitoring. A failed batch run with no fallback means the sales team starts Monday with no list.

## Revisit if
The product team defines a concrete intra-week trigger — e.g., "if an account cancels a seat mid-week, re-score immediately" — that requires a latency budget under 5 minutes.
