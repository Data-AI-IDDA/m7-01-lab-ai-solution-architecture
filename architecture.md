# Architecture: Real-Time Fraud Scoring

```mermaid
graph TD
    subgraph Online_Serving_Boundary
        API[Fraud API Gateway]
        Service[Inference Service]
        Store[Feature Store (Redis)]
        Registry[Model Registry]
    end

    subgraph Offline_Training_Pipeline
        DB[Transaction DB]
        ETL[Feature Engineering/Batch]
        Train[Model Training]
    end

    subgraph Monitoring_Feedback
        Monitor[Monitoring Service]
        Labeling[Human/System Labeling]
    end

    User[User/Transaction] --> API
    API --> Service
    Service -->|Look up| Store
    Service -->|Predict| Registry
    Service -->|Response| User
    
    DB --> ETL
    ETL -->|Update| Store
    Train -->|Deploy| Registry
    
    Service -->|Metrics/Logs| Monitor
    Monitor --> Labeling
    Labeling -->|Retrain Signal| Train
```
