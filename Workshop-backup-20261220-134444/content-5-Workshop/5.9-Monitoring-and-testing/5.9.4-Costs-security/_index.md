---
title: "Monitor costs and review security"
weight: 4
chapter: false
pre: "<b>5.9.4. </b>"
---

<!-- MEM 1 -->

Review costs and security before handoff. Record only actual outcomes from the deployment account.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Current costs/credits, budget, IAM/JWT/CORS, WebSocket security and review outcomes are unverified. Do not use the historical balance as the current one.
{{< /lostlink-warning >}}

### Lab procedure

1. Open AWS Billing.
2. Inspect charges by service.
3. Review AWS credits.
4. Review AWS Budgets.
5. Review IAM permissions.
6. Review [S3 Block Public Access](#s3-security).
7. Review Cognito authentication.
8. Review API Gateway authorization.
9. Review WebSocket connection security if deployed.
10. Inspect source code for exposed sensitive information.

### Recorded deployment context

Historical credits of USD 196.83 are not a current balance. Budgets and the overall security review require verification.

### Evidence screenshots to add

> **Insert screenshot: Monitor costs and review security — evidence 1**

<!-- ![Monitor costs and review security — evidence 1](/images/5-workshop/5.9.4/evidence-01.png) -->

> **Insert screenshot: Monitor costs and review security — evidence 2**

<!-- ![Monitor costs and review security — evidence 2](/images/5-workshop/5.9.4/evidence-02.png) -->

### Check costs and configure AWS Budgets

<!-- MEM 1 -->

AWS Budgets tracks usage against a budget and sends alerts. Set up cost controls before running billable workloads.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Confirm whether the budget exists, its name, period, amount, thresholds and recipients. USD 10 and earlier thresholds were proposals; USD 196.83 was a historical credit balance.
{{< /lostlink-warning >}}

### Lab procedure

1. Open Billing and Cost Management.
2. Review AWS credits and usage charges. **🟨 Verify against deployment.**
3. Open AWS Budgets.
4. Select Create budget. **🟨 Verify against deployment.**
5. Configure budget name, period and amount. **🟨 Verify against deployment.**
6. Set alert thresholds. **🟨 Verify against deployment.**
7. Configure notification recipients. **🟨 Verify against deployment.**
8. Review and create the budget. **🟨 Verify against deployment.**

### Recorded deployment context

The previous workshop proposed a USD 10 monthly budget with actual alerts at 50%, 80% and 100%, and forecasted at 100%. This is a proposal, not a deployed budget. Historical credits were USD 196.83; check current credits. Budget creation remains unconfirmed.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Budget name, period, amount | **🟨 VERIFY** |
| Alert thresholds, recipient | **🟨 VERIFY** |
| Historical credits | USD 196.83 (not current) |

### Evidence screenshots to add

> **Insert screenshot: Check costs and configure AWS Budgets — evidence 1**

<!-- ![Check costs and configure AWS Budgets — evidence 1](/images/5-workshop/5.9.4/evidence-01.png) -->

> **Insert screenshot: Check costs and configure AWS Budgets — evidence 2**

<!-- ![Check costs and configure AWS Budgets — evidence 2](/images/5-workshop/5.9.4/evidence-02.png) -->

### Test S3 bucket security {#s3-security}

<!-- MEM 1 -->

Test both public and authorized Lambda access. The expected behavior is that private images are not publicly accessible. Access requires appropriate IAM permissions or a valid presigned URL issued by the system.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** AccessDenied and Lambda access through IAM were previously tested. Add actual screenshots, test-object name and a new run if recreating the lab.
{{< /lostlink-warning >}}

#### Lab procedure

1. Open the S3 bucket created in section [5.2.1](../../5.2-storage-and-database/5.2.1-s3-bucket/).
2. Upload a test image. **🟨 Verify against deployment.**
3. Inspect the object details.
4. Copy the object URL.
5. Open the object URL in a browser without authorization.
6. Verify the `AccessDenied` response.
7. After creating Lambda in section [5.5.1](../../5.5-lambda/5.5.1-create-functions/), test authorized S3 access via its execution role. **🟨 Verify against deployment.**

#### Recorded deployment context

**Recorded historical result:** public access returned `AccessDenied`; Lambda access via an execution role was tested. Do not disable Block Public Access to fix an expected public-access denial.

#### Evidence screenshots to add

> **Insert screenshot: Test S3 bucket security — evidence 1**

<!-- ![Test S3 bucket security — evidence 1](/images/5-workshop/5.9.4/s3-evidence-01.png) -->

> **Insert screenshot: Test S3 bucket security — evidence 2**

<!-- ![Test S3 bucket security — evidence 2](/images/5-workshop/5.9.4/s3-evidence-02.png) -->
