% Architecture — Real-time Fraud Scoring (Scenario A)

```mermaid
flowchart LR
  subgraph ClientLayer[Client]
    A[Mobile / Web Client]
  end

  subgraph OnlineServing[Online Serving Boundary]
    direction TB
    API[API Gateway / Ingress]
    K[Ingestion (Kafka / Kinesis)]
    SE[Stream Enrichment Service]
    OFS[Online Feature Store]
    MS[Model Serving (Online Predictor)]
    DS[Decisioning Service]
    Actions[Downstream Actions\n(Block / Allow / Step-up Auth)]
  end

  subgraph Offline[Offline / Batch]
    DL[Data Lake (raw events, transaction logs)]
    BF[Batch Feature Processor]
    TP[Training Pipeline]
    MR[Model Registry]
    MV[Validation & Canary]
  end

  subgraph Observability[Monitoring & Feedback]
    M[Monitoring / Metrics / Logging]
    Alert[Alerting / Ops]
    Retrain[Retraining Trigger]
  end

  A -->|transaction request| API
  API -->|produce event / request| K
  K -->|event stream| SE
  SE -->|online features (entity-key -> features)| OFS
  API -->|feature lookup (entity-key)| OFS
  API -->|inference request (features)| MS
  MS -->|score| DS
  DS -->|action decision| Actions

  DL -->|daily/weekly export| BF
  BF -->|feature batches| MR
  BF -->|training features| TP
  TP -->|trained model| MR
  MR -->|deploy model| MV
  MV -->|promote model| MS

  MS -->|predictions, latency, errors| M
  OFS -->|feature drift, missing feature metrics| M
  M -->|alerts / anomalies| Alert
  Alert -->|if drift/low perf| Retrain
  Retrain -->|start training workflow| TP

  click API "" "Ingress handles auth, rate-limit, and fan-out"

  classDef boundary stroke:#333,stroke-width:2px;
  class OnlineServing boundary

  %% Notes: serving boundary is OnlineServing subgraph
```

Notes:
- Serving boundary: everything inside `Online Serving Boundary` is latency-sensitive (p95 ≤ 80 ms). Online Feature Store and Model Serving are in the critical path.
- Feedback loop: Monitoring detects drift/quality regressions → Alerts → Retraining Trigger → Training Pipeline → Model Registry → Validation → Promotion to serving.
