---
title: "Build automatic matching"
weight: 9
chapter: false
pre: "<b>5.6.9. </b>"
---

<!-- MEM 3 -->

Automatic matching compares new reports with the opposite LOST/FOUND type, filters and ranks candidates, and triggers notifications when matching rules are satisfied.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** Similarity thresholds, ranking formula/weights, location/time filters, match storage, LOST↔FOUND conditions, notification handling and bidirectional test results are unverified.
{{< /lostlink-warning >}}

### Lab procedure

1. Receive a new LOST or FOUND report.
2. Check AI-processing status.
3. Search reports of the opposite type.
4. Calculate similarity scores.
5. Apply matching conditions.
6. Rank candidates using location, time and context.
7. Save match results.
8. Trigger notifications when a match qualifies.
9. Test LOST → FOUND matching.
10. Test FOUND → LOST matching.

### Recorded deployment context

Filtering rules, weights, similarity thresholds, ranking formulas and storage states are unverified; do not invent them.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Similarity threshold | **🟨 VERIFY** |
| Filter / ranking / context weights | **🟨 VERIFY** |
| Match result storage | **🟨 VERIFY** |
| Notification mechanism / API type | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Build automatic matching — evidence 1**

<!-- ![Build automatic matching — evidence 1](/images/5-workshop/5.6.9/evidence-01.png) -->

> **Insert screenshot: Build automatic matching — evidence 2**

<!-- ![Build automatic matching — evidence 2](/images/5-workshop/5.6.9/evidence-02.png) -->
