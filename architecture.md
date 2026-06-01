# Weekly Churn Prediction — System Architecture (Scenario B)

~120,000 B2B accounts scored via **weekly batch scoring**. Ranked output lands in a churn score store; the **CRM dashboard** and **outreach playbooks** read that store Mon–Sun without calling the model.

```mermaid
flowchart TB
    subgraph OFFLINE["OFFLINE — training"]
        TP[Training Pipeline]
        MR[Model Registry]
    end

    subgraph BATCH["BATCH — weekly batch scoring (Sun → Mon 6 AM)"]
        SS[Source Systems<br/>CRM · Usage · Billing]
        ING[Batch Ingestion]
        DW[Data Warehouse]
        FT[Feature Table<br/>weekly materialization]
        BS[Weekly Batch Scoring Job]
    end

    subgraph SERVING["SERVING — read path (Mon–Sun)"]
        CS[Churn Score Store]
        CRM[CRM Dashboard]
        OP[Outreach Playbooks]
    end

    MON[Monitoring<br/>drift + score quality]
    BF[Business Feedback]

    SS -->|"CRM, usage, billing events"| ING
    ING -->|"validated rows"| DW
    DW -->|"historical tables"| FT
    FT -->|"training snapshot"| TP
    FT -->|"inference snapshot (point-in-time lookup)"| BS
    TP -->|"model artifact + eval metrics"| MR
    MR -->|"promoted model version"| BS
    BS -->|"ranked churn scores + risk tier"| CS
    BS -->|"score distributions, job metrics"| MON
    CS -->|"sorted account list"| CRM
    CS -->|"HIGH-tier account IDs"| OP
    CRM -->|"dispositions, tier overrides"| BF
    OP -->|"playbook saves, outcomes"| BF
    BF -->|"churn labels, feedback rows"| DW
    MON -->|"drift alert → retraining trigger"| TP
```

## Boundaries

| Zone | What runs here |
|------|----------------|
| **Offline** | Training pipeline, **model registry** |
| **Batch** | Ingestion → **data warehouse** → **feature table** → **weekly batch scoring** |
| **Serving** | Churn score store → **CRM dashboard**, **outreach playbooks** (no live inference) |
| **Cross-cutting** | **Monitoring** (drift, calibration); **business feedback** → warehouse labels |

Inference happens only in the batch zone. The CRM dashboard and outreach playbooks query precomputed scores from the churn score store.

## Data contracts

- **Feature table:** one row per `account_id`, materialized Sunday 23:59 UTC from the data warehouse. Batch scoring reads this table; no live feature joins at serve time.
- **Churn score store:** `{account_id, churn_score, risk_tier, model_version, scored_at}`. CRM dashboard sorts by `churn_score` desc. Outreach playbooks fire on `risk_tier = HIGH`.
- **Fallback:** if weekly batch scoring fails, serve the **fallback ranked list from the previous successful run** (prior `scored_at` partition). Do not publish an empty list.
