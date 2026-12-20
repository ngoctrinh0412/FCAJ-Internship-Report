---
title: "Inspect CloudWatch Logs"
weight: 1
chapter: false
pre: "<b>5.9.1. </b>"
---

<!-- MEM 1 -->

CloudWatch Logs records execution output for monitoring and troubleshooting Lambda.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Execution logs for lostlink-api were recorded. Retrieve exact log group/stream, timestamp, actual logs and logs for other functions; avoid exposing tokens.
{{< /lostlink-warning >}}

### Lab procedure

1. Open Amazon CloudWatch.
2. Select Logs → Log groups.
3. Select the Lambda log group. **🟨 Verify against deployment.**
4. Open a log stream. **🟨 Verify against deployment.**
5. Review execution logs. **🟨 Verify against deployment.**
6. Review error messages. **🟨 Verify against deployment.**
7. Repeat for remaining Lambda functions. **🟨 Verify against deployment.**

### Recorded deployment context

Execution logs for lostlink-api were recorded. Exact log group names and logs for other functions must be retrieved. Do not present illustrative JSON logs as actual results.

### Evidence screenshots to add

> **Insert screenshot: Inspect CloudWatch Logs — evidence 1**

<!-- ![Inspect CloudWatch Logs — evidence 1](/images/5-workshop/5.9.1/evidence-01.png) -->

> **Insert screenshot: Inspect CloudWatch Logs — evidence 2**

<!-- ![Inspect CloudWatch Logs — evidence 2](/images/5-workshop/5.9.1/evidence-02.png) -->
