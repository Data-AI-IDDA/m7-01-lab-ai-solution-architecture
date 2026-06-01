## Scenario B: Churn Prediction Architecture

```mermaid
graph TD
    %% Data Phase
    DB[(SaaS Production DB)] -->|Weekly Extract| INGEST[Ingestion Pipeline]
    INGEST -->|Compute Features| FS[(Feature Store)]

    %% Training & Registry (Offline)
    TRAIN[Retraining Job] -->|Log Trained Model| REG[Model Registry]
    
    %% Serving Phase (Batch)
    FS -->|Fetch Live Features| BATCH[Batch Inference Engine]
    REG -->|Pull Active Model Version| BATCH
    
    %% Downstream Delivery
    BATCH -->|Write 120k Churn Scores| WAREHOUSE[(Data Warehouse / Prediction Table)]
    WAREHOUSE -->|Sync Every Monday 6AM| CRM[Sales CRM Dashboard]
    
    %% Monitoring Loop
    CRM -->|Actual Churn Outcomes| MON[Monitoring & Drift Service]
    MON -->|Retrain Trigger Signal| TRAIN

    style BATCH fill:#f9f,stroke:#333,stroke-width:2px
    style CRM fill:#bbf,stroke:#333,stroke-width:2px