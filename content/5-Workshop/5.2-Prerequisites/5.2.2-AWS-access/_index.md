---
title: "Check AWS access"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---

1. Open IAM Dashboard and verify the active identity.
2. Confirm member access to S3, DynamoDB, Lambda, Cognito, API Gateway, Bedrock, Amplify and CloudWatch.
3. Review existing resources and SCP restrictions.
4. For AccessDenied errors, inspect the message and contact the account administrator; grant only required permissions.

A previous inventory listed `AccountFullAccessRole`. Do not assume all members or Lambda functions use it. Section 5.4.3 covers IAM user groups if applicable.

### Evidence screenshots to add

> **Insert screenshot: Check AWS access — evidence 1**

<!-- ![Check AWS access — evidence 1](/images/5-workshop/5.2.2/evidence-01.png) -->
