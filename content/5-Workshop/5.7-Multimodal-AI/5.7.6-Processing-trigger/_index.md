---
title: "Integrate DynamoDB Streams with Processing Lambda"
weight: 6
chapter: false
pre: "<b>5.7.6. </b>"
---

1. Open the actual processing Lambda and Add trigger.
2. Select DynamoDB and the prepared table/stream.
3. Configure batching, starting position and event filter according to handler requirements.
4. Check the role can read the stream and required resources.
5. Create the event source mapping; test a valid report write and inspect logs.
6. Verify filters avoid re-triggering on state updates.

The design discussed stream filtering and idempotency; actual mapping settings and test results are not confirmed.

### Evidence screenshots to add

> **Insert screenshot: Integrate DynamoDB Streams with Processing Lambda — evidence 1**

<!-- ![Integrate DynamoDB Streams with Processing Lambda — evidence 1](/images/5-workshop/5.7.6/evidence-01.png) -->

> **Insert screenshot: Integrate DynamoDB Streams with Processing Lambda — evidence 2**

<!-- ![Integrate DynamoDB Streams with Processing Lambda — evidence 2](/images/5-workshop/5.7.6/evidence-02.png) -->
