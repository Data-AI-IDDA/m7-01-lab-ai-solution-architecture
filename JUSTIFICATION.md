## AI Solution Architecture — Scenario C (Image Moderation)

### Serving Pattern Choice

I chose an **online serving pattern** because image moderation must happen immediately when a user uploads content. Each image must be classified before being published or blocked. This is explicitly required by the scenario, which states a p95 latency budget of 600 ms and peak traffic of up to 20 uploads per second.

Batch processing is not suitable because delayed moderation would allow unsafe content to appear on the platform.

---

### Inference Location

Inference runs in the **cloud** using an ONNX Runtime service.

This choice is made because:
- YOLO-based models are computationally heavy
- centralized deployment ensures consistent behavior
- model updates can be rolled out without client changes
- monitoring and logging are easier in a single environment

Edge inference was rejected due to device variability and limited compute.

---

### Latency, Throughput, Cost Targets

- **Latency (primary constraint):** p95 < 600 ms
- **Throughput:** up to 20 requests/sec peak
- **Cost (secondary constraint):** optimized via CPU-based ONNX inference instead of GPU where possible

Latency is the most critical metric because users are actively waiting during upload.

---

### Fallback Strategy

If the model or inference service is unavailable:
- all content is sent to **human review queue**
- no automatic approval is allowed

This ensures platform safety and avoids accidental publication of harmful content.

---

### Feedback Loop

All inference results (safe/unsafe/uncertain) are logged. These logs are combined with human reviewer decisions to:
- detect model drift
- improve training dataset
- retrain model periodically

This creates a continuous improvement loop.