---
title: "Configure DynamoDB Streams"
weight: 5
chapter: false
pre: "<b>5.6.5. </b>"
---

<!-- MEM 3 -->

DynamoDB Streams is planned to provide data-change events for new or updated reports.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** Verify which table has streams enabled, view type, ARN, region and status. Do not enable streams on a shared table without reviewing impact.
{{< /lostlink-warning >}}

### Lab procedure

1. Open Amazon DynamoDB.
2. Select the table that needs streams.
3. Open stream settings.
4. Enable DynamoDB Streams.
5. Select the view type required by the processing code.
6. Save the settings.
7. Verify the stream ARN.

### Recorded deployment context

Table name, stream view type and ARN are not recovered; verify them before enabling streams on an existing table.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| DynamoDB table | **🟨 VERIFY** |
| Stream view type | **🟨 VERIFY** |
| Stream ARN / status | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Configure DynamoDB Streams — evidence 1**

<!-- ![Configure DynamoDB Streams — evidence 1](/images/5-workshop/5.6.5/evidence-01.png) -->
