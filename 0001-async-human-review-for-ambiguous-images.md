# ADR 0001: Route Ambiguous Images to Async Human Review Instead of Raising the Auto-Block Threshold

## Context

The image moderation system must make a legal-weight decision on every upload within 600 ms. A single ML model will produce a confidence score, but some fraction of images will land in a middle band where the model is not confident enough to auto-allow or auto-block. We must decide what to do with these ambiguous cases.

## Decision

We route ambiguous images — those where the model's prohibited-content score falls between a low threshold (e.g., 0.10) and a high threshold (e.g., 0.95) — to an **asynchronous human review queue**. The user receives an "under review" status immediately, within the 600 ms latency budget. A human reviewer then inspects the image and issues a final verdict. Every decision, automated or human, is written to an immutable audit log. The thresholds are tunable operational parameters, not constants baked into the model.

## Alternatives rejected

- **Raise the auto-block threshold to eliminate ambiguity.** Setting the block threshold lower (e.g., block anything above 0.60) would reduce the human review queue but would auto-block more legitimate content. The scenario says mistakes have legal weight; wrongly blocking lawful content is a legal risk in the same category as wrongly allowing prohibited content. This trade is not acceptable.
- **Auto-allow everything the model does not confidently block.** This minimizes review queue size and keeps the online path clean, but it means prohibited content that scores in the ambiguous band would pass through unreviewed. Given the legal consequences stated in the scenario, this is not an acceptable default.
- **Run a second, larger ML model on ambiguous cases within the same synchronous call.** A cascade of two models would shrink the human queue, but the second model must also complete within the remaining latency budget after the first model runs. For a larger model this is not reliably achievable at p95, and it still does not eliminate the need for human review for the hardest cases — it just pushes the problem down one level.

## Consequences

- **Positive:** Human review creates a continuously growing set of ground-truth labels on the hardest cases — exactly the distribution the model is weakest on. The retraining pipeline consumes these labels, so the model improves specifically where it was uncertain. Legal defensibility is high: every decision has an auditable human or automated author.
- **Positive:** The ambiguous-rate metric (fraction of uploads going to the human queue) becomes a live signal for model quality. A rising ambiguous rate triggers an out-of-schedule retrain before accuracy degrades further.
- **Negative:** Human reviewer capacity becomes a constraint. If the ambiguous rate is high or reviewers are slow, queue depth grows and users wait longer for a final verdict on their upload. This requires staffing planning and queue-depth alerting.
- **Negative:** The system now has two latency SLAs to manage: the 600 ms online SLA and a separate human-review turnaround SLA (e.g., 4 hours). These must both be monitored and contracted with stakeholders.

## Revisit if

Reopen this decision if the model's ambiguous-rate drops below a threshold (e.g., under 2% of uploads) consistently for several weeks — at that point, the cost and complexity of maintaining the human review queue may outweigh its benefit, and a tighter auto-decision threshold with periodic auditing may be sufficient.
