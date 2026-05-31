# ADR 0001: Score accounts weekly in batch, not daily or in real-time

## Context
120,000 B2B accounts must be scored for churn risk to produce a ranked list for
the sales team. The sole downstream consumer reads one list per week; outreach
playbooks launch on Monday. The question is how frequently to run the scoring
pipeline and whether to invest in always-on online serving infrastructure.

## Decision
Run a single batch scoring job every Monday at **02:00 UTC** via an Airflow DAG.
The job loads the champion XGBoost model from MLflow, reads the latest feature
snapshot from the offline Feature Store (S3 Parquet), scores all 120 k accounts
in parallel via Spark on a transient EMR cluster, and writes results to the
Prediction Store (Postgres) by **04:00 UTC** — well before the 09:00 standup.
The cluster terminates after the job completes; there is no always-on inference
infrastructure.

## Alternatives rejected

- **Daily scoring:** Doubles annual Spark/EMR cost (~$8 k/year extra) with no
  business benefit. The CRM dashboard is visited primarily on Monday mornings;
  a Thursday rescore sits unread until the following standup. Churn is a lagging
  signal — meaningful risk change requires days of behavioural shift, not hours.
  Re-evaluate if the sales team adopts a daily pipeline review meeting.

- **Real-time online serving (model server + Feast + Redis):** ~$3 k/month in
  standing infrastructure (EKS, low-latency feature store, cache warming).
  Churn risk factors — usage trend over 28 days, seat shrinkage, support
  escalation patterns — do not change second-to-second. The latency investment
  buys nothing the business can act on before Monday.

- **Event-triggered partial rescores (per P1 ticket or NPS response):**
  Produces inconsistent rank ordering mid-week — account A rescores after a P1
  ticket while account B's stale score remains, corrupting the list's
  comparability for the sales team. Requires a separate low-latency serving path
  for a minority of accounts; operational complexity is high relative to the
  benefit.

## Consequences

- ✅ Simple, cheap, observable: one Airflow DAG, ~$10/week compute cost, no
  standing infrastructure to operate or monitor
- ✅ Scores are always fresh at the exact moment they are consumed (Monday 09:00)
- ✅ Batch job is trivially retriable, backfillable, and auditable (full job log
  per run, versioned feature snapshot, pinned model version)
- ❌ Maximum 6-day lag: an account that enters free-fall mid-week will not appear
  on the danger list until the following Monday — potentially missing a
  time-sensitive intervention
- ❌ A P1 support escalation or NPS detractor submitted on Thursday will not
  shift that account's risk rank before the sales team next acts on the list

## Revisit if
The business introduces an intra-week trigger use-case — for example,
*"re-score immediately when an account files a P1 ticket or submits NPS < 6"*
— at which point a targeted, event-triggered rescore on a subset of accounts
(not a full weekly replacement) becomes worth the added serving complexity and
the inconsistent-ranking problem must be explicitly addressed.
