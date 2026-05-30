# Architecture — Weekly Churn Prediction (Scenario B)

```mermaid
flowchart TD
    subgraph OFFLINE["offline / batch"]
        direction TB
        CRM["CRM / product DB\nraw account events"]
        FP["Feature pipeline\nweekly Spark job"]
        FS["Feature store\nversioned snapshots"]
        CRM -- "SQL extract" --> FP
        FP -- "batch write" --> FS
    end

    subgraph TRAINING["training  (weekly + on drift trigger)"]
        direction LR
        TR["Trainer\nXGBoost / sklearn"]
        MR["Model registry\nversioned artifacts"]
        TR -- "model artifact" --> MR
    end

    subgraph SERVING["── serving boundary (batch inference) ──"]
        BS["Batch scorer\nMonday 03:00 UTC cron"]
    end

    subgraph CONSUMERS["downstream consumers"]
        SS["Score store\nPostgres / warehouse"]
        CRM_DASH["CRM dashboard\nsales team view"]
        OP["Outreach playbooks\nemail / call sequences"]
        MON["Monitoring\nscore drift, AUC"]
    end

    FS -- "training set" --> TR
    MR -- "load model" --> BS
    FS -- "feature snapshot" --> BS
    BS -- "ranked list (120k rows)" --> SS
    SS --> CRM_DASH
    SS --> OP
    SS --> MON

    MON -. "retrain trigger (drift detected)" .-> TR
```

## Component glossary

| Component | Role |
|---|---|
| CRM / product DB | Source of truth — login events, support tickets, billing changes, seat counts |
| Feature pipeline | Weekly Spark job; computes ~40 account-level features (30/60/90-day rolling windows) |
| Feature store | Versioned snapshots; decouples training from serving; enables point-in-time-correct labels |
| Trainer | Fits gradient-boosted model on labelled churn history; outputs calibrated probabilities |
| Model registry | Stores model artifact + metadata (AUC, feature importance, train date); gates promotion |
| Batch scorer | Applies current champion model to Monday feature snapshot; writes ranked output |
| Score store | Append-only table; holds current week + 52-week history for trend queries |
| CRM dashboard | Sales team reads ranked list; no SLA tighter than "available by 08:00 Monday" |
| Outreach playbooks | Triggered by score ≥ threshold; orchestrated by Salesforce / HubSpot automation |
| Monitoring | Compares score distribution week-over-week; alerts on AUC degradation vs holdout |

## Serving boundary

- **Online (none)** — no synchronous inference path exists; every consumer reads the score store
- **Batch** — the scorer is the only inference process; runs once per week, offline
- **Offline** — training, feature engineering, monitoring all run outside the serving path

## Feedback loop

Monitoring compares the current week's predicted churn probabilities against the **previous week's** actuals (accounts that cancelled). When rolling AUC drops below 0.72 or the score distribution shifts by > 0.05 KS statistic, it fires a retrain trigger. The Trainer re-runs on the latest labelled window; the new model is promoted in the registry only after passing an offline holdout gate (AUC ≥ 0.74, calibration error < 0.03).
