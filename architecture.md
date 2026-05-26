# Architecture — Real-Time Fraud Scoring (Scenario A)

## Diagram

```mermaid
flowchart TD
    subgraph Ingestion
        A([Payment Event\nKafka topic]) -->|transaction JSON| B[Enrichment Service]
    end

    subgraph Feature Layer
        C[(Account History\nRedis — low-latency)] 
        D[(Device Fingerprint\nRedis — low-latency)]
        B -->|account_id lookup| C
        B -->|device_id lookup| D
        C -->|account features| E[Feature Vector]
        D -->|device features| E
        B --> E
    end

    subgraph Serving
        E -->|enriched feature vector| F[Fraud Scoring Service\nONNX Runtime]
        F -->|fraud_score + latency log| G[Decision Engine]
    end

    subgraph Downstream Actions
        G -->|score < 0.3 → allow| H[Payment Authorised]
        G -->|0.3–0.7 → step-up| I[Step-Up Auth]
        G -->|score > 0.7 → block| J[Transaction Blocked]
    end

    subgraph Observability
        F -->|prediction log: score, features, latency| K[Prediction Store\nS3 + Parquet]
        K -->|label joins, drift signals| L[Monitoring Service]
        L -->|p95 latency alert\ndrift signal| M{Retrain Trigger}
    end

    subgraph ML Lifecycle
        N[(Training Dataset\nDVC-versioned)] -->|dataset_hash| O[Training Job\nGit SHA pinned]
        O -->|run_id + metrics| P[Experiment Tracker\nMLflow]
        P -->|model artifact + lineage| Q[(Model Registry\nMLflow Registry)]
        Q -->|Staging → Production promotion| F
        M -->|new dataset version| N
    end

    style F fill:#1565C0,color:#fff
    style Q fill:#2E7D32,color:#fff
    style L fill:#E65100,color:#fff
```

## Serving Boundary

| Zone | Components |
|---|---|
| **Online (≤80 ms path)** | Kafka consumer → Enrichment → Redis lookups → Scoring Service → Decision Engine |
| **Offline / Async** | Prediction Store → Monitoring → Retrain Trigger → Training Job |
| **Batch (weekly)** | Label join job that writes ground-truth outcomes back to training dataset |

## Feedback Loop

1. Every scored transaction is logged to **Prediction Store** (S3/Parquet).  
2. Payment outcomes (chargebacks, manual reviews) arrive within 48–72 h and are joined to predictions.  
3. **Monitoring Service** computes: feature drift (PSI), score distribution shift, precision/recall on confirmed labels.  
4. If drift exceeds threshold **or** weekly cadence triggers, a new **dataset version** is cut and a training job is launched automatically.  
5. Resulting model enters **Staging**; promotion to **Production** requires manual approval by ML Lead.
```
