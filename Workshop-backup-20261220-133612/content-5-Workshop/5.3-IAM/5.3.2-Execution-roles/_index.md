---
title: "Create IAM execution roles"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

<!-- MEM 1 -->

Lambda assumes an execution role for required S3, DynamoDB, Bedrock and logging operations rather than storing AWS credentials in code.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** lostlink-api-lambda-role was recorded. Verify attached policies, trust policy and roles for processing/search/WebSocket. The prior AI role names were proposals.
{{< /lostlink-warning >}}

### Lab procedure

1. Open IAM → Roles.
2. Select Create role.
3. Set the trusted entity type to AWS service.
4. Select Lambda as the use case.
5. Attach permission policies. **🟨 Verify against deployment.**
6. Enter the role name. **🟨 Verify against deployment.**
7. Create the role.
8. Check trust relationships. **🟨 Verify against deployment.**
9. Review attached permission policies. **🟨 Verify against deployment.**
10. Repeat for the remaining execution roles. **🟨 Verify against deployment.**

### Recorded deployment context

The earlier guide listed `AWSLambdaBasicExecutionRole` for logging; verify actually attached policies.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| API Lambda role | `lostlink-api-lambda-role` (recorded) |
| Policies / trust relationships | **🟨 VERIFY** |
| Processing, search, WebSocket roles | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Create IAM execution roles — evidence 1**

<!-- ![Create IAM execution roles — evidence 1](/images/5-workshop/5.3.2/evidence-01.png) -->

> **Insert screenshot: Create IAM execution roles — evidence 2**

<!-- ![Create IAM execution roles — evidence 2](/images/5-workshop/5.3.2/evidence-02.png) -->
