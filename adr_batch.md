# ADR 0001: Use Weekly Batch Scoring for Churn Predictions

## Context

The sales team needs a ranked list of accounts at risk of churn every Monday morning. The churn score only needs to refresh weekly, so there is no real-time prediction requirement.

## Decision

We will use a weekly batch scoring pipeline. The system will collect customer data, prepare features, load the production model from the model registry, and generate churn predictions for all accounts once per week. The results will be written to the CRM database and shown in the sales dashboard.

## Alternatives rejected

- **Online API**: Rejected because no user is waiting for an instant churn prediction.
- **Streaming pipeline**: Rejected because churn prediction is not triggered by live events.
- **Daily batch scoring**: Rejected because the business only needs updated scores once per week.

## Consequences

- The system is cheaper and easier to operate than an always-running online service.
- Sales teams can use one stable ranked list throughout the week.
- Scores may become stale if customer behavior changes strongly during the week.

## Revisit if

- Sales teams need daily or real-time churn scores in the future.