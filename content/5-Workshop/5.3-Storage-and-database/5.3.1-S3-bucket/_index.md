---
title: "Create an Amazon S3 bucket"
weight: 1
chapter: false
pre: "<b>5.3.1. </b>"
---

1. Go to **Amazon S3 → Buckets → Create bucket**.
2. Select Asia Pacific (Sydney).
3. Enter a unique bucket name consistent with the actual LostLink configuration.
4. Keep **Block all public access** enabled.
5. Review and create the bucket.
6. Record its name/ARN and region for IAM policies and Lambda.

| Setting | Value |
| --- | --- |
| Region | ap-southeast-2 |
| Block Public Access | Enabled |
| Bucket name | Retrieve from the actual console |

The old draft proposed a lostlink-images prefix; it is not a confirmed deployed resource name.

### Evidence screenshots to add

> **Insert screenshot: Create an Amazon S3 bucket — evidence 1**

<!-- ![Create an Amazon S3 bucket — evidence 1](/images/5-workshop/5.3.1/evidence-01.png) -->

> **Insert screenshot: Create an Amazon S3 bucket — evidence 2**

<!-- ![Create an Amazon S3 bucket — evidence 2](/images/5-workshop/5.3.1/evidence-02.png) -->
