---
title: "Integrate DynamoDB Streams with Processing Lambda"
weight: 5
chapter: false
pre: "<b>5.6.5. </b>"
---

<!-- MEM 3 -->

An event source mapping links streams to processing Lambda for event-driven execution. Review filters and idempotency to avoid loops.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** Processing function name, event source mapping, starting position, batch size, filter JSON, stream permissions and trigger results are missing.
{{< /lostlink-warning >}}

### Lab procedure

1. Open the processing Lambda.
2. Select Add trigger.
3. Select DynamoDB.
4. Select the relevant table and stream.
5. Configure starting position.
6. Configure batch size.
7. Configure event filtering.
8. Review execution-role permissions.
9. Create the event source mapping.
10. Test by creating or updating a report.
11. Inspect CloudWatch logs and processing results.

### Recorded deployment context

The design discussed stream filtering and idempotency; actual mapping settings and test results are not confirmed.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Processing Lambda name | **🟨 VERIFY** |
| Event source ARN | **🟨 VERIFY** |
| Starting position, batch size | **🟨 VERIFY** |
| Filter criteria JSON / role permissions | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Integrate DynamoDB Streams with Processing Lambda — evidence 1**

<!-- ![Integrate DynamoDB Streams with Processing Lambda — evidence 1](/images/5-workshop/5.6.5/evidence-01.png) -->

> **Insert screenshot: Integrate DynamoDB Streams with Processing Lambda — evidence 2**

<!-- ![Integrate DynamoDB Streams with Processing Lambda — evidence 2](/images/5-workshop/5.6.5/evidence-02.png) -->
