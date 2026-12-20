---
title: "Handle retries, idempotency and duplicate events"
weight: 10
chapter: false
pre: "<b>5.6.10. </b>"
---

<!-- MEM 3 -->

An asynchronous pipeline must handle transient failures and event replay without duplicating records, vectors or notifications.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** PENDING/PROCESSING/READY/FAILED was discussed, not verified in code. Check retries/limits, idempotency key, filters, deduplication, vector update/delete and duplicate notifications.
{{< /lostlink-warning >}}

### Lab procedure

1. Check the report processing state.
2. Configure retries according to the source code.
3. Implement idempotency.
4. Handle duplicate DynamoDB stream events.
5. Prevent recursive Lambda invocation.
6. Handle AI invocation errors.
7. Handle vector updates and deletion.
8. Check duplicate notifications.
9. Test error and retry scenarios.

### Recorded deployment context

These were discussed reliability requirements, not proof of completed implementation.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Processing states | PENDING / PROCESSING / READY / FAILED (discussed design; verify code) |
| Retry / dedup / idempotency key | **🟨 VERIFY** |
| Vector versioning, cleanup, notification dedup | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Handle retries, idempotency and duplicate events — evidence 1**

<!-- ![Handle retries, idempotency and duplicate events — evidence 1](/images/5-workshop/5.6.10/evidence-01.png) -->
