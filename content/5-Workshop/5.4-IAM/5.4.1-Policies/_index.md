---
title: "Create IAM policies"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---

1. Open **IAM → Policies → Create policy**.
2. Select the JSON editor.
3. Use the policy verified against source code and real S3/DynamoDB/Bedrock ARNs.
4. Review actions and resources for least privilege; do not treat example ARNs as actual resources.
5. Enter the policy name, review and create it.
6. Repeat for API, processing and search policies where required by the design.

The old draft proposed `lostlink-api-access-policy` and JSON containing ACCOUNT_ID, TABLE_NAME and BUCKET_NAME placeholders. Do not deploy that JSON before replacing and checking the values. Retrieve actual attached policies from IAM Console.

### Evidence screenshots to add

> **Insert screenshot: Create IAM policies — evidence 1**

<!-- ![Create IAM policies — evidence 1](/images/5-workshop/5.4.1/evidence-01.png) -->
