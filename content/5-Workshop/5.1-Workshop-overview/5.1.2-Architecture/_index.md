---
title: "Solution architecture"
weight: 2
chapter: false
pre: "<b>5.1.2. </b>"
---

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

### Evidence screenshots to add

> **Insert screenshot: Solution architecture — evidence 1**

<!-- ![Solution architecture — evidence 1](/images/5-workshop/5.1.2/evidence-01.png) -->
