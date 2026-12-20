---
title: "Inspect existing resources"
weight: 3
chapter: false
pre: "<b>5.2.3. </b>"
---

<!-- MEM 1 -->

Inventory the environment before creating resources to avoid duplicates or interference.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Initial inventory only recorded precheck-reports; do not treat it as a LostLink table. Capture current resources, including WebSocket/vector index if present. CloudFormation use is unconfirmed.
{{< /lostlink-warning >}}

### Lab procedure

1. Check Amazon S3 buckets.
2. Check DynamoDB tables.
3. Check Lambda functions.
4. Check Cognito user pools.
5. Check API Gateway APIs.
6. Check Amplify applications.
7. Check CloudWatch log groups and alarms.
8. Check CloudFormation stacks.
9. Identify resources that already exist and those that need creation.

### Recorded deployment context

The initial inventory reported DynamoDB table `precheck-reports`, with no relevant S3, Lambda, Cognito, API Gateway, Amplify or CloudWatch resources. This is historical, not a live inspection. CloudFormation usage was not confirmed.

### Evidence screenshots to add

> **Insert screenshot: Inspect existing resources — evidence 1**

<!-- ![Inspect existing resources — evidence 1](/images/5-workshop/5.2.3/evidence-01.png) -->
