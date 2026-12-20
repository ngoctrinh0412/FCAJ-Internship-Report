---
title: "AWS services"
weight: 4
chapter: false
pre: "<b>5.1.4. </b>"
---

<!-- MEM 3 -->

| Service | Role | Recorded status |
| --- | --- | --- |
| IAM | Access | API Lambda execution role created |
| S3 | Images | Block Public Access tested |
| DynamoDB, Streams | Data and events | Verify LostLink tables and streams |
| Cognito | Identity | Pool, client and domain created |
| Lambda | Backend and processing | lostlink-api tested |
| API Gateway | APIs | HTTP API created; verify routes/JWT/CORS |
| Bedrock | AI | Models checked in Sydney |
| S3 Vectors | Vector storage | Availability/deployment unconfirmed |
| WebSocket API | Proposed notifications | Unconfirmed |
| Amplify | Hosting | Sample ZIP deployment completed |
| CloudWatch | Logs, metrics | Lambda execution logs recorded |
| Budgets | Cost control | Creation unconfirmed |

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 3:** MEM 3 must verify model, actual region and vector storage; MEM 2 must verify DynamoDB, streams and WebSocket. Budget creation is unconfirmed.
{{< /lostlink-warning >}}

### Access configuration

1. Open AWS IAM.
2. Check the current account identity and permissions.
3. Check access to relevant AWS services.
4. Review SCP restrictions.
5. Identify the required permissions for each team member.

### Recorded deployment context

A previous inventory listed `AccountFullAccessRole`. Do not assume all members or Lambda functions use it. Section [5.3.3](../../5.3-iam/5.3.3-user-group/) covers IAM user groups if applicable.

### Evidence screenshots to add

> **Insert screenshot: Check AWS access — evidence 1**

<!-- ![Check AWS access — evidence 1](/images/5-workshop/5.1.4/evidence-01.png) -->
