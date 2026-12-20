---
title: "Test Lambda functions"
weight: 4
chapter: false
pre: "<b>5.5.4. </b>"
---

<!-- MEM 2 -->

Test each function independently before wiring triggers or APIs. Inspect both responses and data-side effects.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 2:** lostlink-api previously executed a test event and produced logs. Retrieve actual event JSON, response/log, resulting data and tests for processing/search/WebSocket if created.
{{< /lostlink-warning >}}

### Lab procedure

1. Open the Lambda function.
2. Select Test.
3. Create a test event. **🟨 Verify against deployment.**
4. Enter the corresponding JSON event. **🟨 Verify against deployment.**
5. Run the test.
6. Inspect execution results.
7. Review execution logs.
8. Verify read or written data. **🟨 Verify against deployment.**
9. Repeat for other functions. **🟨 Verify against deployment.**

### Recorded deployment context

Historical result: `lostlink-api` executed a test event, produced logs and accessed S3 using its execution role. Exact event JSON, status and results for other functions remain unavailable.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Recorded tested function | `lostlink-api` |
| Test event JSON / output | **🟨 VERIFY** |
| AI and WebSocket tests | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Test Lambda functions — evidence 1**

<!-- ![Test Lambda functions — evidence 1](/images/5-workshop/5.5.4/evidence-01.png) -->

> **Insert screenshot: Test Lambda functions — evidence 2**

<!-- ![Test Lambda functions — evidence 2](/images/5-workshop/5.5.4/evidence-02.png) -->
