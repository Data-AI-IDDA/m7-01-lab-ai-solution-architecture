# Architecture — Scenario B: Weekly Churn Predictions

```mermaid
flowchart TD
    subgraph Offline["Offline (Weekly Batch)"]
        RAW["Raw Data Warehouse\n(CRM events, usage logs,\nbilling history)"]
        FP["Feature Pipeline\n(dbt / Spark)\nbatch write"]
        FS["Feature Store\n(Offline — Parquet/S3)"]
        TR["Training Pipeline\n(weekly retrain trigger)"]
        REG["Model Registry\n(versioned artifacts +\npromotion gate)"]
    end

    subgraph Batch["Batch Serving (Sunday night)"]
        SCORE["Scoring Job\n(Spark / batch inference)\n~120k accounts"]
        OUT["Predictions Table\n(account_id, churn_score,\nrank, week_label)"]
    end

    subgraph Online["Online (Read Path — Mon–Fri)"]
        CRM["CRM Dashboard\n(sales team reads scores)"]
        PLAY["Outreach Playbook Engine\n(triggers sequences on score > threshold)"]
    end

    subgraph Monitor["Monitoring & Feedback"]
        MON["Monitoring Service\n(score distribution, PSI,\nlabel drift)"]
        ACT["Outcome Tracker\n(churned? renewed?\nrecorded in DWH)"]
    end

    RAW -->|"batch read (weekly)"| FP
    FP -->|"batch write (features)"| FS
    FS -->|"feature snapshot"| TR
    TR -->|"registers artifact"| REG
    REG -->|"promotes champion model"| SCORE
    FS -->|"feature snapshot"| SCORE
    SCORE -->|"writes predictions"| OUT
    OUT -->|"SQL / API read"| CRM
    OUT -->|"score event"| PLAY
    PLAY -->|"sales outcomes (won/lost)"| ACT
    ACT -->|"ground-truth labels"| RAW
    OUT -->|"score distribution"| MON
    MON -->|"drift alert → triggers retrain"| TR
```

## Serving Boundary

| Zone | What lives here |
|---|---|
| **Offline** | Feature engineering, training, model registry |
| **Batch** | Weekly scoring job — runs Sunday ~11 PM |
| **Online (read-only)** | CRM dashboard + playbook engine consume pre-computed scores |

No model is called at request time. The online path is a database read.
