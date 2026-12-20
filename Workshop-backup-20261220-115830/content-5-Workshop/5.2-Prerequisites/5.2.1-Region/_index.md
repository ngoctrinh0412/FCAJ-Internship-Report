---
title: "Select the AWS Region"
weight: 1
chapter: false
pre: "<b>5.2.1. </b>"
---

<!-- MEM 1 -->

Before starting, agree on the deployment region so resources are created and reviewed consistently.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Sydney is the recorded infrastructure region. Confirm embedding and vector-storage regions with MEM 3; do not move to Virginia/Singapore to bypass SCP.
{{< /lostlink-warning >}}

### Lab procedure

1. Sign in to AWS Management Console.
2. Open the Region selector.
3. Select Asia Pacific (Sydney).
4. Confirm Region code `ap-southeast-2`.

### Recorded deployment context

| Setting | Value |
| --- | --- |
| Region | Asia Pacific (Sydney) |
| Region code | `ap-southeast-2` |

Deploy regional LostLink resources in Sydney. IAM and Budgets are managed globally or at account scope. Previous checks showed SCP restrictions in Virginia and Singapore; do not change regions to bypass permissions.

### Evidence screenshots to add

> **Insert screenshot: Select the AWS Region — evidence 1**

<!-- ![Select the AWS Region — evidence 1](/images/5-workshop/5.2.1/evidence-01.png) -->
