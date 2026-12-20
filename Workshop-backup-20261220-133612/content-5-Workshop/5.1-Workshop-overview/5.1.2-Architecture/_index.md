---
title: "Solution architecture"
weight: 2
chapter: false
pre: "<b>5.1.2. </b>"
---

<!-- MEM 1 -->

![LostLink target architecture on AWS](/images/5-workshop/5.1.2/LostLink_AWS_Architecture.png)

[Download editable Draw.io diagram](/images/5-workshop/5.1.2/LostLink_AWS_Architecture.drawio)

### Target architecture

| Component | Role |
| --- | --- |
| AWS Amplify | React hosting |
| Amazon Cognito | Sign-up, sign-in and tokens |
| Amazon API Gateway | HTTP API; proposed WebSocket notification channel |
| AWS Lambda | Backend, AI and search processing |
| Amazon S3 | Image storage |
| Amazon DynamoDB | LOST/FOUND reports |
| DynamoDB Streams | Change-triggered processing |
| Amazon Bedrock | Image analysis and AI |
| Vector storage | Similarity search; S3 Vectors was the original design choice |
| AWS IAM, CloudWatch, Budgets | Access, monitoring and cost control |

The frontend calls the HTTP API, which invokes Lambda. Lambda accesses storage via an execution role. The intended AI pipeline consumes data-change events, analyzes reports and ranks potential matches. WebSocket configuration requires verification before finalizing the diagram.

The target architecture is not proof of a fully operational deployment.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** The diagram is the target architecture. Verify DynamoDB tables/streams, Bedrock model/region, vector index, processing/search Lambda and WebSocket. Sydney is the recorded main region; Virginia was only checked for model access.
{{< /lostlink-warning >}}

### AWS Region deployment

<!-- MEM 1 -->

Before starting, agree on the deployment region so resources are created and reviewed consistently.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Sydney is the recorded infrastructure region. Confirm embedding and vector-storage regions with MEM 3; do not move to Virginia/Singapore to bypass SCP.
{{< /lostlink-warning >}}


1. Sign in to AWS Management Console.
2. Open the Region selector.
3. Select Asia Pacific (Sydney).
4. Confirm Region code `ap-southeast-2`.


| Setting | Value |
| --- | --- |
| Region | Asia Pacific (Sydney) |
| Region code | `ap-southeast-2` |



### Evidence screenshots to add

> **Insert screenshot: Select the AWS Region — evidence 1**

<!-- ![Select the AWS Region — evidence 1](/images/5-workshop/5.1.2/evidence-01.png) -->
