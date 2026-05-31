# JUSTIFICATION

## Serving Pattern Choice

I selected the **batch serving pattern** for this system because the business scenario does not require real-time predictions. The scenario says that the sales team needs a ranked churn list every Monday morning and that the scores only refresh weekly. This means users are not waiting for instant predictions, so an online API or streaming pipeline would add unnecessary complexity and infrastructure cost.

Batch inference is the best choice because the system can process all 120,000 customer accounts together on a schedule and save the results directly into the CRM database. The sales team can then use these predictions throughout the week without recalculating scores continuously.

This design is also simpler and cheaper to operate compared to online or streaming systems. Since predictions are generated once per week, the company can avoid maintaining expensive always-running inference services.

---

## Inference Location

Inference runs in the **cloud** because the system processes a large number of customer accounts at once. Cloud infrastructure makes it easier to scale storage, compute resources, and scheduled jobs.

The sales dashboard and CRM are also cloud-based systems in most SaaS companies, so keeping inference in the cloud simplifies integration and deployment. Edge deployment is unnecessary because predictions are not generated on user devices and there is no low-latency requirement.

---

## Latency, Throughput, and Cost Targets

For this architecture, the main priorities are:

- **Throughput**
- **Cost**

Latency is less important because predictions are generated offline once per week.

The system must process approximately 120,000 accounts every Monday morning within a reasonable batch window. A prediction job that finishes within a few minutes is acceptable for the business use case.

Batch processing also reduces infrastructure costs because predictions can be computed together instead of keeping online inference servers active all the time.

---

## Fallback Strategy

If the model becomes unavailable or produces poor predictions, the system can fall back to the most recent successful churn scores stored in the CRM database.

The company can also use simple business rules as a backup strategy, such as:
- low login activity,
- expired subscriptions,
- or reduced product usage.

Monitoring and feedback data are stored and used for retraining future versions of the model. If monitoring detects model drift or decreasing accuracy, a new model can be trained and registered for the next batch scoring cycle.