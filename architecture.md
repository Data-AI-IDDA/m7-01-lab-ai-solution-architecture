```mermaid
graph LR

    subgraph Data
        DB[(SaaS Database)]
    end

    subgraph Training
        CLEAN[Data Cleaning]
        TRAIN[Model Training]
        REG[(Model Registry)]
    end

    DB -->|Customer data| CLEAN
    CLEAN -->|Prepared data| TRAIN
    TRAIN -->|Best model| REG

    subgraph Batch_Scoring
        SCHEDULER[Weekly Scheduler]
        SCORE[Batch Prediction Service]
    end

    SCHEDULER -->|Runs every Monday| SCORE
    DB -->|Latest customer data| SCORE
    REG -->|Production model| SCORE

    subgraph Output
        CRM[(CRM Database)]
        DASH[Sales Dashboard]
    end

    SCORE -->|Churn predictions| CRM
    CRM -->|Ranked customer list| DASH

    subgraph Feedback
        MONITOR[Monitoring & Feedback]
    end

    CRM -->|Real churn results| MONITOR
    MONITOR -->|Retraining data| TRAIN