# Real-Time Fraud Scoring Architecture

```mermaid
flowchart LR

subgraph Client
A[Mobile App]
end

subgraph Online Serving
B[API Gateway]
C[Fraud Scoring Service]
D[Online Feature Store]
E[Device Fingerprint Service]
F[Model Server]
G[Decision Engine]
end

subgraph Data Platform
H[(Transaction DB)]
I[(Event Stream / Kafka)]
J[(Data Lake)]
K[Feature Pipeline]
L[(Offline Feature Store)]
M[Training Pipeline]
N[Model Registry]
O[Monitoring & Drift Detection]
end

subgraph Actions
P[Allow]
Q[Step-up Authentication]
R[Block Transaction]
end

A -->|payment request| B
B -->|scoring request| C

C -->|feature lookup| D
C -->|device lookup| E
C -->|inference request| F

F -->|risk score| G

G -->|low risk| P
G -->|medium risk| Q
G -->|high risk| R

C -->|transaction event| I
I -->|stream write| J

H -->|historical transactions| K
J -->|raw events| K

K -->|batch feature generation| L
K -->|online feature sync| D

L -->|training dataset| M
M -->|trained model artifact| N

N -->|deploy approved model| F

F -->|prediction logs| O
I -->|ground-truth outcomes| O

O -->|drift / performance signal| M
```
