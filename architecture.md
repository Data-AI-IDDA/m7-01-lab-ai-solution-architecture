# Architecture — Scenario B: Weekly Churn Predictions

## System Diagram

```mermaid
flowchart LR

    subgraph src["Sources"]
        direction TB
        PROD[(Product DB\nPostgres CDC)]
        BILL[(Billing / CRM\nSalesforce export)]
    end

    subgraph offline["Offline — Training  ·  ad-hoc + on drift alert"]
        direction TB
        DW[(Data Warehouse\nSnowflake)]
        FP["Feature Pipeline\ndbt — weekly scheduled"]
        FS[(Feature Store\nS3 Parquet — offline tables)]
        TR["Training Pipeline\nAirflow + XGBoost + SHAP"]
        MR["Model Registry\nMLflow"]
    end

    subgraph batch["Batch Serving  ·  Monday 02:00 UTC"]
        direction TB
        BS["Batch Scorer\nSpark on EMR — transient cluster"]
        PS[(Prediction Store\nPostgres)]
    end

    subgraph cons["Downstream Consumers  ·  read-only"]
        direction TB
        DASH["CRM Dashboard\nSalesforce Lightning"]
        OP["Outreach Playbooks\nOutreach.io"]
    end

    subgraph mon["Monitoring & Feedback Loop"]
        direction TB
        DM["Drift Monitor\nEvidently AI"]
        RT["Retrain Trigger\nAirflow sensor"]
    end

    PROD  -->|"CDC events via Debezium"| DW
    BILL  -->|"contract snapshots"| DW
    DW    -->|"raw → curated tables"| FP
    FP    -->|"feature writes — Parquet"| FS
    FS    -->|"training dataset + label join"| TR
    TR    -->|"versioned model + eval metrics"| MR

    MR    -->|"load champion model"| BS
    FS    -->|"batch feature read — 120 k rows"| BS
    BS    -->|"scored list + rank"| PS

    PS    -->|"ranked list — REST poll"| DASH
    PS    -->|"webhook — tier = HIGH"| OP

    PS    -->|"prediction distribution"| DM
    FS    -->|"feature distribution"| DM
    DM    -->|"drift signal  PSI > 0.20"| RT
    RT    -->|"trigger retrain DAG"| TR
```

## Serving Boundaries

| Zone | What lives here | Refresh cadence |
|------|----------------|-----------------|
| Offline | DW, Feature Pipeline, Feature Store, Training, Registry | Weekly features; ad-hoc training |
| Batch serving | Scorer, Prediction Store | Monday 02:00 UTC — transient |
| Online consumers | CRM Dashboard, Outreach Platform | Read on demand (REST / webhook) |

## Component Glossary

| # | Component | Technology | Role |
|---|-----------|-----------|------|
| 1 | Product DB | Postgres / Debezium CDC | Source of raw product usage events |
| 2 | Billing / CRM | Salesforce weekly export | Contract value, renewal dates, seat counts |
| 3 | Data Warehouse | Snowflake | Curated account snapshots; join layer |
| 4 | Feature Pipeline | dbt (weekly scheduled run) | 40+ features; 28-day rolling aggregations |
| 5 | Feature Store | S3 Parquet (offline) | Versioned weekly snapshots; training & batch scoring |
| 6 | Training Pipeline | Airflow DAG + XGBoost + SHAP | Train on labelled churned accounts; SHAP for explainability |
| 7 | Model Registry | MLflow | Versioning; champion / challenger promotion; eval metrics |
| 8 | Batch Scorer | Spark on transient EMR | Scores 120 k accounts; ~45 min wall-clock; terminates |
| 9 | Prediction Store | Postgres | Latest risk score, rank, tier, `scored_at`, model version |
| 10 | CRM Dashboard | Salesforce Lightning REST | Sales team reads ranked list; staleness banner |
| 11 | Outreach Playbooks | Outreach.io webhook | Auto-enrol `tier = HIGH` accounts on Monday |
| 12 | Drift Monitor | Evidently AI | PSI on features (threshold 0.20); KS on prediction dist. |
| 13 | Retrain Trigger | Airflow sensor | Fires retrain DAG when drift detected |
