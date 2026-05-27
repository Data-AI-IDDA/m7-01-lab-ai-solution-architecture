# Architecture — Real-Time Fraud Scoring (Scenario A)

## Serving Boundary

| Layer | Type |
|-------|------|
| Feature enrichment + model inference | **Online** (sync, per-request) |
| Model training + feature pipeline | **Offline** (scheduled) |
| Score logging + drift monitoring | **Async / near-real-time** |

---

## Diagram

```mermaid
flowchart TD
    subgraph Online["🟢 Online Path (p95 < 80 ms)"]
        A[Payment App] -->|REST: tx payload| B[API Gateway / Load Balancer]
        B -->|tx payload| C[Fraud Scoring Service]
        C -->|account_id, device_id| D[Feature Store\nRedis / DynamoDB]
        D -->|enriched features| C
        C -->|feature vector| E[Model Server\nTorchServe / TF Serving]
        E -->|risk score 0–1| C
        C -->|block / allow / step-up| F[Decision Engine]
        F -->|action + score| A
    end

    subgraph Offline["🔵 Offline Path (scheduled)"]
        G[Event Stream\nKafka] -->|raw tx events| H[Feature Pipeline\nSpark / Flink]
        H -->|batch write| D
        H -->|training dataset| I[Model Training\nSageMaker / Vertex AI]
        I -->|versioned model artifact| J[Model Registry\nMLflow]
        J -->|deploy new version| E
    end

    subgraph Monitoring["🟡 Monitoring & Feedback"]
        C -->|score + features + label| K[Score Log\nS3 / BigQuery]
        K -->|drift signal| L[Monitoring Service\nEvidentlyAI]
        L -->|retrain trigger| I
        F -->|confirmed fraud labels| K
    end
```

---

## Component Glossary

| Component | Role |
|-----------|------|
| **API Gateway** | TLS termination, auth, rate limiting |
| **Fraud Scoring Service** | Orchestrates feature fetch + model call; owns 80 ms budget |
| **Feature Store** | Low-latency key-value lookup for account history & device fingerprint |
| **Model Server** | Serves versioned fraud model; horizontal scaling |
| **Decision Engine** | Applies business rules on top of raw score (thresholds, step-up logic) |
| **Event Stream** | Durable log of all transactions; decouples online from offline |
| **Feature Pipeline** | Computes aggregate features (7d spend, velocity, device risk) |
| **Model Training** | Periodic retraining on labeled data |
| **Model Registry** | Versioned artifact store; gates production promotion |
| **Score Log** | Append-only store of every score + eventual ground-truth label |
| **Monitoring Service** | Detects score drift, feature drift; triggers retraining |
```
