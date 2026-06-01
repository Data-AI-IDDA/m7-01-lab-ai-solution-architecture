## Serving Pattern Justification: 
I chose the Batch Serving (Offline) pattern. The scenario explicitly states that the sales team needs the ranked list "delivered every Monday morning" and that the underlying score "only needs to refresh weekly." Because there is no real-time end-user waiting for an instant response on a live screen, calculating predictions on a weekly schedule is the most optimal approach. Running an online API would waste infrastructure budget on idle servers throughout the week.

## Deployment Location
I chose **Cloud Deployment**. The model's outputs are delivered directly to a centralized data warehouse and a CRM dashboard used by an internal sales team. There are no remote client devices (like mobile phones or edge sensors) involved in this business process. Running the weekly job in the cloud allows us to easily scale our compute resources up to process all 120,000 accounts at once and scale them back down when finished.

## The Three Knobs (Latency, Throughput, Cost)
* **Optimize (Throughput & Cost):** Our main goals are maximizing throughput (processing all 120,000 accounts in a single window) and minimizing cost. Because the job runs offline on a schedule, we can use cheaper, non-dedicated cloud compute instances.
* **Budget (Latency):** Latency is our budget knob. It does not matter if a single account prediction takes 10 milliseconds or 500 milliseconds, as long as the entire batch job finishes before the sales team logs in on Monday morning.

## Fallback Path
If the batch inference pipeline fails on Sunday night or the model is unavailable, the system will execute a fallback path by displaying the **previous week's churn scores** on the CRM dashboard. A critical alert will immediately be sent to the engineering team. Since sales reviews accounts throughout the week, using data that is one week stale is a safe temporary fallback that avoids breaking the sales workflow while engineers fix the pipeline.