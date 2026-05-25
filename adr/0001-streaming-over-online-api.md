# ADR 0001: Use streaming over online request/response API for fraud scoring

## Context
The payments app must score every transaction before the user sees confirmation,
at 300 TPS peak with a p95 latency budget of 80 ms end-to-end. Scoring requires
joining the live transaction with server-side signals — account history and
device fingerprint — that are not available at the point of initiation without
an explicit enrichment step.

## Decision
We serve fraud scores via a streaming pipeline (Kafka/Kinesis) rather than a
synchronous online API. Each transaction fires an event onto the bus; an
enrichment service joins it with live feature lookups from the feature store;
the enriched event is scored by the Fraud Scoring Service; and a decision is
pushed to the Payment Engine — all within the 80 ms budget. This pattern
matches the natural shape of the system: the trigger is always an event, never
a direct user request, and the enrichment joins are cleaner to express as
stream operations than as synchronous multi-call API chains.

## Alternatives rejected

- **Pure online request/response API.** The Payment Engine would call a fraud
  API synchronously, which would then call the feature store and model in
  sequence. This is simpler to operate but turns enrichment into a synchronous
  chain of blocking calls, burning 20–30 ms on feature lookups alone and
  leaving little headroom for inference within the 80 ms budget. It also
  couples the payment flow directly to fraud service availability — a fraud
  API timeout blocks the entire transaction.

- **Batch pre-scoring.** Computing fraud scores on a schedule and caching them
  for lookup at transaction time is the cheapest option per prediction, but it
  is fundamentally incompatible with the scenario: transactions are
  unpredictable and scores computed hours earlier do not reflect the account
  state at the moment of payment. Stale scores on a live payment flow are a
  fraud risk, not a mitigation.

## Consequences

- **Positive:** Enrichment joins happen naturally in the stream; the payment
  flow is decoupled from fraud service latency via the event bus, so a brief
  scoring delay does not block the user synchronously.
- **Positive:** The event bus provides a built-in replay path — historical
  transactions can be replayed through a new model version for offline
  evaluation before promotion.
- **Negative:** Streaming infrastructure (Kafka/Kinesis, consumer groups,
  offset management, late-event handling) is significantly more complex to
  operate than a REST API. The team takes on windowing, replay semantics, and
  consumer lag monitoring as ongoing operational concerns.

## Revisit if

- The feature store gains a sub-5 ms synchronous lookup API, making inline
  enrichment inside a standard online API cheap enough to fit within the 80 ms
  budget without a streaming layer.