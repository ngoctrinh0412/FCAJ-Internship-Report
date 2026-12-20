---
title: "Create an Amazon S3 bucket"
weight: 1
chapter: false
pre: "<b>5.2.1. </b>"
---

<!-- MEM 1 -->

Amazon S3 stores uploaded item images. LostLink images should be protected from public access, with permissions scoped to required components.

{{< lostlink-warning >}}
🟨 **VERIFY – MEM 1:** Block Public Access and Sydney were recorded. Verify actual bucket name/ARN, ownership, versioning, encryption and the bucket inventory; lostlink-images was only an example.
{{< /lostlink-warning >}}

### Lab procedure

1. Open Amazon S3.
2. Select Create bucket.
3. Enter the bucket name. **🟨 Verify against deployment.**
4. Select the AWS Region.
5. Configure object ownership. **🟨 Verify against deployment.**
6. Configure Block Public Access.
7. Review bucket versioning and encryption. **🟨 Verify against deployment.**
8. Create the bucket.
9. Verify the new bucket settings.

### Recorded deployment context

The old draft proposed a lostlink-images prefix; it is not a confirmed deployed resource name.

### Deployment configuration to verify

| Setting | Recorded value / missing information |
| --- | --- |
| Region | `ap-southeast-2` |
| Block Public Access | Enabled (recorded) |
| Bucket name and ARN | **🟨 VERIFY** |
| Object Ownership, Versioning, Encryption | **🟨 VERIFY** |

### Evidence screenshots to add

> **Insert screenshot: Create an Amazon S3 bucket — evidence 1**

<!-- ![Create an Amazon S3 bucket — evidence 1](/images/5-workshop/5.2.1/evidence-01.png) -->

> **Insert screenshot: Create an Amazon S3 bucket — evidence 2**

<!-- ![Create an Amazon S3 bucket — evidence 2](/images/5-workshop/5.2.1/evidence-02.png) -->
