# Architecture — Image Moderation (Scenario C)

## Serving Boundary Key

* **Online (synchronous, <600 ms p95):** Upload API → Pre-filter → Primary ML Model → Decision Router
* **Async (non-blocking, seconds):** Human Review Queue → Reviewer UI → Audit Logger
* **Offline (batch/scheduled):** Feature Store refresh, Model Registry, Retraining Pipeline, Monitoring Dashboard

\---

## Architecture Diagram

```mermaid
flowchart TD
    subgraph Online \["ONLINE — synchronous path (p95 ≤ 600 ms)"]
        A\[User / Client App] -->|HTTP POST image| B\[Upload API \& CDN Ingest]
        B -->|raw image bytes| C\[Rule-Based Pre-filter\\nhash blocklist · NSFW heuristics]
        C -->|clean image| D\[Primary ML Model\\nclassify: safe / prohibited / ambiguous]
        C -->|blocklist hit → block| H\[Decision Router]
        D -->|score + label| H\[Decision Router]
        H -->|safe → allow| A
        H -->|prohibited → block| A
    end

    subgraph Async \["ASYNC — human-in-the-loop path (seconds to minutes)"]
        H -->|ambiguous → enqueue| E\[Human Review Queue\\nPriority Queue - Redis Streams]
        E -->|task| F\[Reviewer UI\\nwith image + model score]
        F -->|final verdict| G\[Audit Logger\\nimmutable append-only store]
        G -->|decision signal| I\[Feedback Collector]
    end

    subgraph Offline \["OFFLINE — batch \& training path"]
        J\[Object Storage\\nraw images + metadata] -->|labeled samples| K\[Retraining Pipeline\\nscheduled weekly]
        I -->|reviewer labels| K
        K -->|new model artifact| L\[Model Registry\\nversioned + staged]
        L -->|promoted model| D
        G -->|aggregated metrics| M\[Monitoring Dashboard\\nerror rate · reviewer load · drift]
        M -->|alert on drift| K
    end

    B -->|store original| J
    D -->|inference log| M
    H -->|decision log| G
```

\---

## Component Descriptions

|Component|Role|
|-|-|
|**Upload API \& CDN Ingest**|Receives image uploads, enforces size/type limits, stores original to object storage, hands bytes to pre-filter|
|**Rule-Based Pre-filter**|Fast deterministic check (perceptual hash blocklist, metadata rules). Catches known-bad content in <5 ms with zero model cost|
|**Primary ML Model**|CNN/ViT classifier returning a confidence score and label (safe / prohibited / ambiguous)|
|**Decision Router**|Applies thresholds: score ≥ 0.95 prohibited → block; score ≤ 0.10 prohibited → allow; otherwise → human queue|
|**Human Review Queue**|Priority queue (Redis Streams) holding ambiguous cases; prioritised by upload recency and account risk tier|
|**Reviewer UI**|Web interface showing image, model confidence, account context; reviewer clicks Allow / Remove / Escalate|
|**Audit Logger**|Immutable, append-only record of every decision (automated and human) for legal defensibility|
|**Object Storage**|Stores raw images and metadata; source of truth for retraining datasets|
|**Feedback Collector**|Aggregates reviewer verdicts and links them to model predictions to build labelled training sets|
|**Retraining Pipeline**|Scheduled weekly job that fine-tunes the classifier on new labelled data and runs evaluation metrics|
|**Model Registry**|Versioned store of model artifacts; supports staged rollout (canary → full traffic)|
|**Monitoring Dashboard**|Tracks p95 latency, auto-block rate, reviewer queue depth, model drift signals|

\---

## Feedback Loop

`Reviewer UI → Audit Logger → Feedback Collector → Retraining Pipeline → Model Registry → Primary ML Model`

Reviewer verdicts on ambiguous cases become ground-truth labels. The retraining pipeline uses these labels weekly to improve the model. Monitoring watches for drift (e.g., rising ambiguous-rate) and can trigger an out-of-schedule retrain.

