## Task 3

# ADR 0001: Score All Accounts in One Weekly Batch Rather Than Per-Event

## Context

The churn model must produce a ranked list of 120,000 accounts for a sales team that works the list across a full business week. A decision is needed on whether scores should be computed once per week on a fixed schedule, recomputed daily, or triggered in near-real-time whenever a significant product-usage event occurs for a given account.

## Decision

We will run a single batch scoring job every Sunday night, targeting completion by 05:00 UTC Monday. The job loads the champion model from the registry, scores all 120,000 accounts in one Spark pass, and writes the full ranked list to the Score Store atomically. The list is treated as immutable for the week; the only exception is an out-of-cycle run manually triggered by an on-call engineer or automatically triggered by a model drift alert. Consumers always read from the Score Store — they never call a live inference endpoint.

## Alternatives rejected

- **Daily refresh (cron at 02:00 UTC every day):** Running the full pipeline seven times per week increases compute cost by 7x with no identified downstream consumer for intra-week score changes. More importantly, it creates a workflow problem: if a sales rep starts an outreach sequence on Monday for a tier-1 account and a Tuesday run re-ranks that account out of the top tier, the rep has no signal to stop or adjust. A frequently refreshed list that nobody has a workflow for is noise, not information. This option should only be revisited if a concrete intra-week consumer — such as a same-day alert or a product-triggered intervention — is designed and shipped.

- **Event-driven scoring (re-score an account within minutes of a significant usage signal):** This would produce the freshest possible scores and would enable genuinely reactive outreach. However, it requires a streaming feature pipeline (Kafka, Flink, or equivalent), an always-on online inference endpoint, and a hot feature store capable of serving low-latency lookups. The operational complexity is roughly three times the batch design, and the cost model shifts from a fixed weekly compute budget to a variable always-on infrastructure cost. Given that sales outreach sequences run over three to five business days, a score that is hours old rather than days old does not change a rep's action. The investment is not justified by the current use case.

## Consequences

- The sales team receives a single, stable ranked list each Monday. Outreach sequences can be planned for the week without the list shifting underneath active work. Sequence tooling (HubSpot) and CRM views (Salesforce) can be designed around a weekly snapshot contract rather than a live feed.
- Compute cost is predictable and minimal: one right-sized Spark cluster running for approximately 90 minutes per week, auto-terminated on completion. There is no always-on serving infrastructure to pay for or to page about at 03:00.
- A high-value account that cancels a key integration, reduces seat count, or stops using core features on a Wednesday will not see its churn score update until the following Monday. If the sales team eventually wants same-day alerts for accounts in active decline, this architecture cannot provide them without significant rework — a weekly batch pipeline does not have a natural path to sub-day freshness.

## Revisit if

- The sales organisation defines a concrete intervention — for example, a CSM alert that must fire within 24 hours of a high-severity churn signal — that proves business value through a pilot; at that point the streaming alternative moves from over-engineering to the right engineering.

---
