# Serving Pattern Justification — Weekly B2B Churn Scoring

## Serving pattern: weekly batch scoring

We use **weekly batch scoring**, not online or streaming inference.

The scenario says the ranked list is delivered every Monday morning, reps work from it all week, and scores "only need to refresh weekly." That means we materialize one ranked export and serve it for seven days. The CRM dashboard filters and re-sorts the same snapshot on Wednesday; it does not need a new model call per page load.

For ~120,000 accounts, a single batch job on Sunday night is enough. Online inference would add a model endpoint, live feature lookup, and 24/7 infra cost with no business ask for sub-day freshness. Streaming fits event-triggered outreach; here, **outreach playbooks** run off the Monday ranked list from the churn score store.

**Runbook:** ingest into the **data warehouse** through Sunday → materialize **feature table** → **weekly batch scoring** pulls model version from the **model registry** → write scores by Monday 6 AM → CRM dashboard and playbooks read from churn score store until next run.

## Where inference runs

Inference runs in cloud batch compute (Spark or a scheduled container job), same region as the **data warehouse** and **feature table**.

All inputs—CRM records, product usage, billing—already live in the warehouse. Reps use a web CRM dashboard, not edge devices. Colocating the batch job with the feature table avoids moving ~120K rows cross-region. Training and scoring share the same cloud account; the **model registry** pins which artifact the batch job loads.

## Latency, throughput, and cost

| Dimension | Target | Role |
|-----------|--------|------|
| **Throughput** | All ~120,000 accounts scored within a 4-hour batch window | Optimize |
| **Cost** | ≤ $800/month inference (spot workers, 52 runs/year) | Optimize |
| **Latency** | Scores in churn score store by Monday 6 AM; CRM dashboard read p95 < 500 ms from cache | Budget |

We optimize throughput and cost: every account must appear on Monday's list, and we only run inference 52 times per year. Latency is the budget—the batch window can start Sunday 10 PM as long as the Monday deadline holds. CRM dashboard speed comes from reading precomputed scores, not from running the model on each request.

## Fallback when the model is unavailable or wrong

**Job failure / model unavailable:** Serve the **fallback ranked list from the previous successful run**—last week's partition in the churn score store, tagged with `model_version` and `scored_at`. Banner on the CRM dashboard: "Scores as of [date]—weekly refresh delayed." Page ML on-call. After two failed runs, add a rules overlay (payment failure, 30-day login gap, open escalation) as a manual-priority queue on top of the fallback list.

**Drift / bad predictions:** **Monitoring** tracks score distribution shift week-over-week and precision@100 on accounts that churned within 90 days. If precision@100 drops >15% vs. an 8-week baseline, freeze automated **outreach playbook** triggers for HIGH tier; CRM dashboard stays up for manual work. **Business feedback**—CRM dispositions, playbook saves, tier overrides—lands in the **data warehouse** as labeled rows. A sustained drift alert becomes a **retraining trigger** for the training pipeline.
