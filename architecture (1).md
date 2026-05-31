## Task 1

```mermaid
flowchart TD
    %% ── DATA SOURCES ──────────────────────────────────────────────────────────
    DW[(Data Warehouse)]

    %% ── OFFLINE: training ────────────────────────────────────────────────────
    subgraph OFFLINE["OFFLINE — runs on-demand / post-drift"]
        FE["Feature Engineering\nSpark job"]
        TR["Model Training\nXGBoost"]
        MR["Model Registry\nMLflow"]
    end

    %% ── BATCH: weekly scoring ────────────────────────────────────────────────
    subgraph BATCH["BATCH — every Sunday 02:00 UTC"]
        FS["Feature Store\nSnowflake views"]
        INF["Batch Inference\nSpark + champion model"]
        SS[(Score Store\nPostgres)]
    end

    %% ── ONLINE: read-only consumers ──────────────────────────────────────────
    subgraph ONLINE["ONLINE — read-only after scores land"]
        API["Score API\nFastAPI"]
        CRM["CRM Dashboard\nSalesforce"]
        PB["Outreach Playbooks\nHubSpot"]
    end

    %% ── MONITORING & FEEDBACK ────────────────────────────────────────────────
    subgraph MONITOR["MONITORING & FEEDBACK"]
        MON["Model Monitor\nEvidently AI"]
        OW["Outcome Collector\nchurn / renewal events"]
    end

    %% ── EDGES ────────────────────────────────────────────────────────────────
    DW -->|"raw CRM + product usage"| FE
    FE -->|"feature matrix"| TR
    TR -->|"versioned artifact"| MR

    DW -->|"refreshed account features"| FS
    MR -->|"load champion model"| INF
    FS -->|"120k account feature rows"| INF
    INF -->|"churn score + rank"| SS

    SS -->|"ranked list"| API
    API -->|"GET /accounts/at-risk"| CRM
    API -->|"risk threshold crossed"| PB

    SS -->|"score distributions"| MON
    OW -->|"ground-truth labels"| MON
    MON -->|"labelled data + drift alert"| DW
```

| Layer | What runs here | Trigger |
|---|---|---|
| **Offline** | Feature engineering, model training, registry promotion | Weekly schedule or drift alert from Monitor |
| **Batch** | Score all 120k accounts in a single Spark pass | Sunday 02:00 UTC cron; completes before 05:00 UTC |
| **Online** | Read-only Score API; CRM and playbooks pull pre-computed results | On-demand by consumers after batch lands |

The feedback loop runs from the Score Store and Outcome Collector into the Model Monitor, which writes drift-flagged data and fresh ground-truth labels back to the Data Warehouse. The next training run (scheduled or triggered) picks them up automatically.

