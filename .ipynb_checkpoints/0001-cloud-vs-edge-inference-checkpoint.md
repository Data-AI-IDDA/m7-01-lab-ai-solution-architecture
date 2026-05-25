# ADR 0001: Cloud-based inference for image moderation system

## Context

The system must moderate user-uploaded images in real time with a p95 latency requirement of 600 ms. Decisions must be safe and reliable because incorrect approvals may lead to legal and platform safety risks.

## Decision

We will deploy the inference model in the **cloud using ONNX Runtime** instead of running it on edge devices. This allows centralized control, consistent inference behavior, and easier monitoring and model updates.

## Alternatives rejected

- Edge inference: rejected due to inconsistent device capabilities and model size constraints.
- Hybrid inference: rejected due to increased system complexity and synchronization overhead.
- Batch processing: rejected because it violates real-time moderation requirements.

## Consequences

- Centralized control over model updates and monitoring
- Consistent predictions across all users
- Higher cloud infrastructure cost and dependency on network latency

## Revisit if

Edge devices become powerful enough to run the model under 100 ms latency and privacy requirements make on-device inference mandatory.