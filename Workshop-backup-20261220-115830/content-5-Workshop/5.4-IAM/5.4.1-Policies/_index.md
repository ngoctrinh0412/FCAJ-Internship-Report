---
title: "Create IAM policies"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

<!-- MEM 1 -->

IAM policies define permitted actions and resources. Use ARNs from deployed resources and scope permissions to the relevant task.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Actual JSON policies, actions, resource ARNs and policy names are missing. lostlink-api-access-policy was only proposed. Do not insert secrets, fabricated ARNs or unnecessarily broad access.
{{< /lostlink-warning >}}

### Lab procedure

1. Open IAM → Policies.
2. Select Create policy.
3. Open the JSON policy editor.
4. Enter the policy JSON. **🟨 Verify against deployment.**
5. Review actions and resource ARNs. **🟨 Verify against deployment.**
6. Enter policy name and description. **🟨 Verify against deployment.**
7. Create the policy. **🟨 Verify against deployment.**
8. Repeat for other policies. **🟨 Verify against deployment.**

### Recorded deployment context

The old draft proposed `lostlink-api-access-policy` and JSON containing ACCOUNT_ID, TABLE_NAME and BUCKET_NAME placeholders. Do not deploy that JSON before replacing and checking the values. Retrieve actual attached policies from IAM Console.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Policy name | **🟨 VERIFY** |
| Policy JSON — actions and resource ARNs | **🟨 VERIFY** |
| Attached role | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Create IAM policies — evidence 1**

<!-- ![Create IAM policies — evidence 1](/images/5-workshop/5.3.1/evidence-01.png) -->
