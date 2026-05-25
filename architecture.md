flowchart LR

A[User Upload Image] --> B[API Gateway]
B --> C[Auth + Rate Limiter]
C --> D[Image Preprocessing Service]

D --> E[ONNX Inference Service]

E --> F[Decision Engine]

F -->|Safe| G[Publish Content Service]
F -->|Unsafe| H[Block Content Service]
F -->|Uncertain| I[Human Review Queue]

G --> J[Content Storage]
H --> J
I --> K[Moderation Dashboard]

E --> L[Logging Service]
L --> M[Monitoring + Metrics]
M --> N[Model Drift Detection]
N --> O[Retraining Pipeline]
O --> E