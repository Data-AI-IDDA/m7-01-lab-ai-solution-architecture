# Justification: Real-Time Fraud Scoring

## Pattern Choice: Online Inference
I have selected an **Online Inference** pattern. This is required because the fraud score must be calculated "before the user sees confirmation" for a payments application. Given the ~300 transactions/second peak, synchronous online serving is the only way to meet the strict p95 latency budget of 80 ms end-to-end. Batch processing would introduce unacceptable delays, and a pure streaming architecture might be overkill for the required decision latency if the feature lookups can be optimized via a low-latency cache.

## Inference Location: Cloud
Inference will run in the **Cloud**. Fraud detection requires access to comprehensive account history and device fingerprints across all user sessions. Cloud-based inference allows us to maintain a centralized, highly-available Feature Store (Redis) to perform necessary joins on global data that would be too heavy to sync to edge devices.

## Performance Targets
- **Latency Budget:** 80 ms (p95) end-to-end.
- **Throughput:** Support 300 transactions/second at peak.
- **Optimization Strategy:** We are prioritizing **Latency** and **Availability**. Cost is a secondary concern, as fraud losses represent a more significant business risk than infrastructure spend.

## Fallback Strategy
If the model service is unavailable or latency exceeds the 80 ms budget, the system will fall back to a **Rule-Based Engine (Static Rules)**. These rules will implement basic "safe" heuristics (e.g., block transactions over a certain threshold from blacklisted regions) to ensure that the payment flow does not break entirely while the primary ML system is offline. The system will log these as "Model-Degraded" events for later auditing.
