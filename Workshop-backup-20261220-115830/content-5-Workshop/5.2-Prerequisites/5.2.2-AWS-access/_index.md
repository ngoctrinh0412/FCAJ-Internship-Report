---
title: "Check AWS access"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---

<!-- MEM 1 -->

Verify the active AWS identity and its effective access before creating resources.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Confirm current identity/role, each member’s access, SCPs and group mechanism. Do not assume every member has AccountFullAccessRole.
{{< /lostlink-warning >}}

### Lab procedure

1. Open AWS IAM.
2. Check the current account identity and permissions.
3. Check access to relevant AWS services.
4. Review SCP restrictions.
5. Identify the required permissions for each team member.

### Recorded deployment context

A previous inventory listed `AccountFullAccessRole`. Do not assume all members or Lambda functions use it. Section 5.3.3 covers IAM user groups if applicable.

### Evidence screenshots to add

> **Insert screenshot: Check AWS access — evidence 1**

<!-- ![Check AWS access — evidence 1](/images/5-workshop/5.2.2/evidence-01.png) -->
