# Architecture — Real-time fraud scoring (Scenario A)

## Serving boundary legend
- **Online** — synchronous, p95 < 80 ms
- **Offline** — batch training pipeline  
- **Batch monitoring** — feedback loop to retraining

```mermaid
flowchart TD

  subgraph ONLINE["ONLINE SERVING — p95 < 80ms"]
    GW["API Gateway\nreceives txn request"]
    RE["Rule Engine\nfast pre-filter"]
    FS["Feature Store\nacct history · device fp"]
    TDB["Transaction DB\nraw txn log"]
    SC["Fraud Scoring Service\nmodel inference"]
    PE["Payment Engine\nallow / block"]
    SA["Step-up Auth\nOTP · biometric"]
    RQ["Review Queue\nanalyst fallback"]
  end

  subgraph OFFLINE["OFFLINE TRAINING"]
    TP["Training Pipeline\nlabeled txn data"]
    MR["Model Registry\nversioned artifacts"]
  end

  subgraph MONITOR["BATCH MONITORING + FEEDBACK LOOP"]
    MON["Monitoring\ndrift · FPR · FNR"]
    LC["Label Collection\nchargebacks · disputes"]
  end

  GW -->|request| RE
  GW -->|batch write| TDB
  RE -->|event| SC
  FS -->|feature vector| SC
  SC -->|allow| PE
  SC -->|step-up| SA
  SC -->|block + flag| RQ

  TDB -.->|labeled batch| TP
  TP -->|artifact + schema| MR
  MR -->|model load| SC

  TDB -.->|scores + events| MON
  MON -.->|drift alert| LC
  LC -.->|retrain signal| TP
```

