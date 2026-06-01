# Architecture — Real-Time Fraud Scoring (Scenario A)

```mermaid
flowchart TD
    subgraph CLIENT["Client Layer"]
        APP["📱 Payments App\n(iOS / Android / Web)"]
    end

    subgraph ONLINE["── Online Path (p95 < 80 ms) ──"]
        GW["API Gateway\n+ Auth / Rate-limit\n→ request: txn_payload"]
        FS_ONLINE["Feature Server\n(Redis Cluster)\nPre-computed account\n+ device features\n← feature_vector (< 5 ms)"]
        SCORE["Fraud Scoring Service\n(ONNX Runtime, 4 replicas)\n← feature_vector\n→ risk_score + reason_codes"]
        DECISION["Decision Engine\n(rule layer + threshold)\n→ allow | block | step-up"]
    end

    subgraph DOWNSTREAM["Downstream Consumers"]
        TXN_SVC["Transaction Service\n← allow / block / step-up"]
        STEPUP["Step-Up Auth Service\n← step-up signal"]
        ALERT["Fraud Ops Dashboard\n← block events (Kafka)"]
    end

    subgraph OFFLINE["── Offline / Batch (async) ──"]
        RAW_STORE["Event Store\n(S3 + Kafka topic:\ntxn_events_raw)"]
        FEATURE_PIPE["Feature Pipeline\n(Spark, nightly)\n← txn_events_raw\n→ account_history, device_fingerprint"]
        FEATURE_STORE["Offline Feature Store\n(DynamoDB, batch write)\n← feature_vectors"]
        TRAINING["Training Job\n(weekly, CI-triggered)\n← labeled_dataset\n→ model.onnx + run_id"]
        LABEL_SVC["Label Service\n(dispute resolutions T+30d)\n→ labeled_dataset"]
        REGISTRY["Model Registry\n(MLflow)\n← model.onnx, metrics, git_sha\n→ staging | production | archived"]
    end

    subgraph MONITORING["── Monitoring ──"]
        MON["Monitoring Service\n(Evidently + Prometheus)\n← prediction_logs\n← ground_truth_labels\n→ drift_report, latency_p95"]
        RETRAIN_TRIGGER["Retrain Trigger\n(webhook)\n← drift_report: PSI > 0.2\n→ new training job"]
    end

    %% Online path
    APP -->|"POST /v1/score\ntxn_payload"| GW
    GW -->|"enriched_request"| FS_ONLINE
    FS_ONLINE -->|"feature_vector"| SCORE
    SCORE -->|"risk_score [0,1]\n+ reason_codes"| DECISION
    DECISION -->|"allow / block / step-up"| TXN_SVC
    DECISION -->|"step-up signal"| STEPUP
    DECISION -->|"block_event (async Kafka)"| ALERT

    %% Event capture
    GW -->|"txn_event (async, Kafka)"| RAW_STORE

    %% Offline feature pipeline
    RAW_STORE -->|"batch read (nightly)"| FEATURE_PIPE
    FEATURE_PIPE -->|"batch write: account_history\ndevice_fingerprint"| FEATURE_STORE
    FEATURE_STORE -->|"Redis sync (nightly)"| FS_ONLINE

    %% Training loop
    RAW_STORE -->|"txn_events"| LABEL_SVC
    LABEL_SVC -->|"labeled_dataset\n(fraud=1/0)"| TRAINING
    TRAINING -->|"model.onnx + metrics.json\n+ git_sha + dataset_hash"| REGISTRY
    REGISTRY -->|"promote to production\n(manual approval)"| SCORE

    %% Monitoring loopback
    SCORE -->|"prediction_logs\n(risk_score, txn_id, timestamp)"| MON
    LABEL_SVC -->|"ground_truth_labels\n(T+30d)"| MON
    MON -->|"drift_report.json\nlatency_p95 SLA alert"| RETRAIN_TRIGGER
    RETRAIN_TRIGGER -->|"trigger new training job"| TRAINING

    %% Styling
    style CLIENT fill:#e3f2fd,stroke:#1565C0
    style ONLINE fill:#e8f5e9,stroke:#2E7D32
    style OFFLINE fill:#fff8e1,stroke:#F57F17
    style DOWNSTREAM fill:#f3e5f5,stroke:#6A1B9A
    style MONITORING fill:#fce4ec,stroke:#AD1457
```

## Component Glossary

| Component | Role | Latency budget |
|---|---|---|
| API Gateway | Auth, rate-limit, request validation, async Kafka publish | < 2 ms |
| Feature Server (Redis) | Sub-millisecond lookup of pre-computed account + device features | < 5 ms |
| Fraud Scoring Service | ONNX Runtime inference, 4 replicas behind load balancer | < 20 ms |
| Decision Engine | Threshold rules (configurable, no redeploy), produces allow/block/step-up | < 2 ms |
| Event Store (Kafka + S3) | Durable log of all transactions; source of truth for retraining | async |
| Feature Pipeline (Spark) | Nightly batch — computes rolling windows, device fingerprints | nightly |
| Offline Feature Store (DynamoDB) | Persistent store synced to Redis nightly | batch |
| Label Service | Joins dispute outcomes (T+30d) to transactions to produce training labels | async |
| Training Job | Weekly retraining; outputs ONNX model + lineage metadata | weekly |
| Model Registry (MLflow) | Tracks versions, gates promotion Staging → Production | offline |
| Monitoring (Evidently) | PSI on feature distributions, MAE/recall on labeled outcomes | continuous |
| Retrain Trigger | Fires webhook when PSI > 0.2 or precision < 0.90 | event-driven |

## Serving Boundary

```
◄─── OFFLINE (async) ────────────────┤ ONLINE (synchronous, p95 < 80 ms) ──►

  Kafka → S3 → Spark → DynamoDB → Redis → Scoring Service → Decision Engine
                                    ↑ nightly sync ↑
```

- **Online path** (the hot path): API Gateway → Feature Server → Scoring Service → Decision Engine. Everything here is in-memory or cached.
- **Offline path**: Feature computation and model training happen asynchronously and never touch the hot path latency.
- **Monitoring feedback loop**: prediction logs → label join → drift report → retrain trigger → new training job → registry → model swap.
