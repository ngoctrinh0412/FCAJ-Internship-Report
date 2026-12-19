---
title: "Test S3 bucket security"
weight: 2
chapter: false
pre: "<b>5.3.2. </b>"
---

1. Open the bucket and select **Upload**.
2. Upload a test object.
3. Open the object and copy its Object URL.
4. Visit the URL without authorized access.
5. Capture the response as evidence.
6. After configuring the role and Lambda in sections 5.4 and 5.6, test authorized Lambda access.

**Recorded historical result:** public access returned `AccessDenied`; Lambda access via an execution role was tested. Do not disable Block Public Access to fix an expected public-access denial.

### Evidence screenshots to add

> **Insert screenshot: Test S3 bucket security — evidence 1**

<!-- ![Test S3 bucket security — evidence 1](/images/5-workshop/5.3.2/evidence-01.png) -->

> **Insert screenshot: Test S3 bucket security — evidence 2**

<!-- ![Test S3 bucket security — evidence 2](/images/5-workshop/5.3.2/evidence-02.png) -->
