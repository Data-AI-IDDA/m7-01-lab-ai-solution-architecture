# ADR 0001: Serve Live Features from a Low-Latency Key-Value Store, Not a Pre-Scored Snapshot

## Context

The fraud model requires account history (e.g., 7-day spend velocity, dispute count) and a device fingerprint at inference time. These features must reflect the state of the account *at the moment of the transaction*, not from a stale batch run hours earlier. A design choice must be made between fetching live features on every request versus pre-computing and caching a full risk snapshot per account.

## Decision

At inference time, the Fraud Scoring Service performs a **synchronous point-lookup** against a low-latency Feature Store (Redis) keyed by `account_id` and `device_id`. Features are written to the store continuously by the offline Feature Pipeline (Kafka → Flink), with a target staleness of < 5 minutes for velocity features. The model server receives a fresh feature vector on every call. The 10 ms Redis p99 latency is budgeted explicitly within the 80 ms end-to-end SLA.

## Alternatives Rejected

- **Pre-scored account snapshot (batch, written to DB before transaction):** A nightly or hourly job pre-computes a risk score per account and stores it. The scoring service simply reads the cached score. Rejected because a fraudster who drains an account in a burst of transactions would not be caught until the next batch run — potentially hours later. The scenario explicitly requires detecting fraud *per transaction*, not *per account per day*.

- **Embedding features directly in the transaction payload (client-supplied):** The payment app enriches the request with device fingerprint and account stats before sending to the scoring service. Rejected because client-supplied features are trivially spoofable and create a trust boundary violation; all feature computation must happen server-side.

- **Real-time feature computation inside the scoring service (no feature store):** Each request recomputes all aggregates on the fly by querying the transaction database. Rejected because a 7-day spend aggregation over a hot OLTP database adds 50–200 ms per call, blowing the 80 ms budget and creating a fan-out thundering-herd risk at 300 tx/s peak.

## Consequences

- **Commits to operating Redis (or equivalent) as a production-critical, low-latency dependency.** A Redis outage must trigger the rules-based fallback immediately; the Feature Store is now on the p0 incident runbook.
- **Feature freshness is bounded, not guaranteed real-time.** A transaction that occurs within the < 5 minute feature lag window may be scored on slightly stale velocity data — an accepted precision trade-off.
- **Enables fast model iteration.** Because features are decoupled from the model, new model versions can be A/B tested without changing the feature pipeline, and vice versa.

## Revisit If

If the business requires sub-second feature freshness (e.g., detecting card-testing attacks that fire 10+ transactions per second on a single account), the Feature Pipeline should be upgraded from micro-batch Flink to a fully streaming architecture with direct Redis writes, and the staleness SLA tightened from 5 minutes to < 10 seconds.
