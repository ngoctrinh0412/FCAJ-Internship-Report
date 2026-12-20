---
title: "Evaluate deployment results"
weight: 5
chapter: false
pre: "<b>5.9.5. </b>"
---

<!-- MEM 3 -->

Evaluate LostLink using ground truth, retrieval/matching quality, latency and cost; never invent measurements.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** Ground truth, measured Hit@K/MRR, accuracy, latency, cost, load and security outcomes are missing. Do not fabricate metrics.
{{< /lostlink-warning >}}

### Lab procedure

1. Summarize functional test results.
2. Evaluate search accuracy.
3. Evaluate matching effectiveness.
4. Evaluate Hit@K and MRR.
5. Evaluate processing latency.
6. Evaluate AWS usage cost.
7. Evaluate scalability.
8. Evaluate security.
9. Discuss limitations and future improvements.

### Recorded deployment context

### Discussed evaluation criteria

- Correct-item retrieval: Hit@K and MRR on ground truth.
- Actual processing/query latency and AI usage cost.
- Reliability: stream processing, retries, idempotency and duplicate notifications.
- Operations: authentication, data security, logs/metrics and end-to-end flow.

Prepare a result table from actual runs, identifying test data and measurement scope. Recorded evidence presently covers S3, Lambda, CloudWatch and sample Amplify deployment; do not invent scores, latency or cost.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Ground truth / sample size | **🟨 VERIFY** |
| Hit@K / MRR | **🟨 VERIFY** |
| Latency / cost | **🟨 VERIFY** |
| End-to-end result | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Evaluate deployment results — evidence 1**

<!-- ![Evaluate deployment results — evidence 1](/images/5-workshop/5.9.5/evidence-01.png) -->
