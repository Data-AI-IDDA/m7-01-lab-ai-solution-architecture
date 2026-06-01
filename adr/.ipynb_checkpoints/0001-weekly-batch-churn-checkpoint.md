# ADR 0001: Use Weekly Batch Scoring for SaaS Churn Predictions

## Context
The B2B SaaS sales team requires a ranked list of accounts at risk of churning to populate their CRM dashboard. The team explicitly reviews and acts on this list every Monday morning, and the business workflow does not require real-time, minute-by-minute updates to the underlying churn risk during the week.

## Decision
We will implement a weekly batch inference pipeline that runs every Sunday night. It will process all 120,000 active accounts in bulk, write the scores directly to the data warehouse prediction table, and sync them to the CRM by Monday at 6:00 AM. 

## Alternatives Rejected
* **Online Request/Response API:** Rejected because there is no live, real-time end-user application waiting on immediate scores. Keeping an online API active 24/7 would require dedicated, warm server infrastructure, wasting a significant amount of compute budget on idle time.
* **Daily Batch Execution:** Rejected because the sales team only builds their outreach playbooks on a weekly cycle. Running the pipeline daily would multiply cloud data processing costs by 7x without adding any practical business value.

## Consequences
* **Good:** Drastically lowers infrastructure costs by leveraging ephemeral, cheap cloud compute that shuts down immediately after the batch job completes.
* **Good:** Simple architecture to monitor, test, and debug since execution happens in an isolated window once a week.
* **Bad:** Churn scores will remain static throughout the week. If an account exhibits high-risk behavior on a Tuesday, the system will not reflect that risk until the following Monday.

## Revisit If
We will reopen this decision if the sales or product teams implement a live, in-app real-time retention feature (such as automated in-app discount popups triggered instantly when a user clicks 'Cancel Subscription').