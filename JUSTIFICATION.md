# JUSTIFICATION — Image Moderation System (Scenario C)

## Which serving pattern and why

This system uses a **hybrid online + async pattern**, not a single pattern. The choice is forced by the scenario itself:

- The scenario states a **p95 latency budget of 600 ms**. This means every upload must receive a preliminary decision within 600 ms. That rules out batch processing entirely — batch jobs run on schedules and cannot return a result to a waiting user in under a second.
- However, 600 ms is too tight to also run a human reviewer in the same synchronous call. So the online path handles the clear-cut cases automatically (safe → allow, obvious violation → block), and **ambiguous cases are handed off asynchronously to a human reviewer queue**. The user gets an "under review" response immediately, within the latency budget.
- A pure online (synchronous, model-only) pattern would fail the legal requirement: the scenario says "mistakes have legal weight." A human-in-the-loop escalation path is not optional here — it is the mechanism that keeps legal risk manageable.

The pre-filter is also part of the online path. Known-bad content (perceptual hash blocklists) is caught in under 5 ms with no model inference cost, reducing both latency and GPU spend for a category of content that does not need ML at all.

## Where does inference run and why

Inference runs **in the cloud**, not at the edge.

- The primary ML model is a CNN or Vision Transformer. These models are hundreds of megabytes to several gigabytes. Deploying them to client devices or edge nodes would require maintaining firmware updates across every device and would still leave a gap for devices that cannot run the model (old hardware, low memory). Cloud deployment means one canonical model version is always current.
- The scenario peaks at **20 uploads per second**. A cloud GPU inference service can autoscale to handle this. Edge inference cannot be elastically scaled.
- Legal defensibility requires a **central audit log** of every decision. Cloud inference makes it straightforward to log every request and response in one place. Edge inference creates a distributed logging problem.

The rule-based pre-filter runs as a lightweight service in the same cloud region as the upload API, so it adds negligible latency.

## Latency, throughput, and cost targets

| Target | Value | Priority |
|---|---|---|
| **Latency (optimize)** | p95 online path ≤ 600 ms end-to-end | Primary |
| **Throughput (optimize)** | Sustain 20 uploads/second peak without queue backup | Secondary |
| **Cost (budget/constraint)** | GPU inference cost per image must stay within budget | Constraint |

The two targets we optimize are **latency** and **throughput**. Cost is the budget — we will not exceed it, but we do not sacrifice latency to save money.

Concretely: the pre-filter is the first line of defense specifically to save GPU cost. If 30% of uploads are hash-blocklist hits, those images never touch the ML model. The remaining images hit the model. Ambiguous cases (a smaller fraction) move off the synchronous path to the cheaper async queue. This three-tier approach keeps GPU utilization efficient.

## Fallback when the model is unavailable or wrong

**Model unavailable:** If the primary ML model returns an error or times out (target: timeout at 400 ms to leave headroom for the 600 ms budget), the Decision Router falls back to routing the image to the **human review queue** rather than auto-blocking or auto-allowing. This is the safe default — when the model cannot be trusted, a human decides. No image is auto-allowed without at least a pre-filter check.

**Model wrong (false negatives and false positives):** The scenario says mistakes have legal weight in both directions — wrongly blocking lawful content and wrongly allowing prohibited content both carry risk. The human review queue handles the ambiguous middle band where the model is least confident. For cases the model got confidently wrong (discovered later), the **Audit Logger** provides an immutable record that can be used to reconstruct decisions, respond to legal requests, and build corrective training data. The **Retraining Pipeline** consumes reviewer verdicts to reduce the model's error rate over time.
