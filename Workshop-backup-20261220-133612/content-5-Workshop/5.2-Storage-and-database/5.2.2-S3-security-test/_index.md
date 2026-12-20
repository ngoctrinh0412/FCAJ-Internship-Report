---
title: "Test S3 bucket security"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---

<!-- MEM 1 -->

Test both public and authorized Lambda access. The expected behavior is that private images are not publicly accessible.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** AccessDenied and Lambda access through IAM were previously tested. Add actual screenshots, test-object name and a new run if recreating the lab.
{{< /lostlink-warning >}}

### Lab procedure

1. Open the newly created S3 bucket.
2. Upload a test image. **🟨 Verify against deployment.**
3. Inspect the object details.
4. Copy the object URL.
5. Open the object URL in a browser without authorization.
6. Verify the `AccessDenied` response.
7. After creating Lambda in section 5.4, test authorized S3 access via its execution role. **🟨 Verify against deployment.**

### Recorded deployment context

**Recorded historical result:** public access returned `AccessDenied`; Lambda access via an execution role was tested. Do not disable Block Public Access to fix an expected public-access denial.

### Evidence screenshots to add

> **Insert screenshot: Test S3 bucket security — evidence 1**

<!-- ![Test S3 bucket security — evidence 1](/images/5-workshop/5.2.2/evidence-01.png) -->

> **Insert screenshot: Test S3 bucket security — evidence 2**

<!-- ![Test S3 bucket security — evidence 2](/images/5-workshop/5.2.2/evidence-02.png) -->
