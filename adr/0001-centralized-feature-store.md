# ADR 0001: Centralized Feature Store for Low-Latency Lookups

## Context
The fraud detection system requires real-time access to user account history and device fingerprinting to perform risk assessment. Fetching this data from an OLTP database during the 80 ms latency window is not feasible due to potential lock contention and query overhead.

## Decision
We will use a dedicated, in-memory **Feature Store (Redis)** to serve as a low-latency cache for pre-computed and real-time updated features. The inference service will query this store synchronously before passing the enriched payload to the model.

## Alternatives rejected
* **Direct Database Queries:** Rejected because it risks violating the 80 ms p95 latency budget due to database performance variance.
* **On-device Feature Extraction:** Rejected because it would require syncing large volumes of sensitive account history data to client devices, complicating security and state management.

## Consequences
* **Good:** Meets the sub-80 ms latency requirement by providing O(1) feature retrieval.
* **Bad:** Introduces "training-serving skew" risk where features in the offline training pipeline must perfectly match those calculated for the online feature store.
* **Bad:** Adds infrastructure management overhead for maintaining a synchronized cache.

## Revisit if
* A significant increase in feature dimensionality makes the memory footprint of the Redis store cost-prohibitive.
