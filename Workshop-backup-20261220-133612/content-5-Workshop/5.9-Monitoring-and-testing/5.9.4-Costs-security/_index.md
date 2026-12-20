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
6. Review S3 Block Public Access.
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
